# Home Assistant on a Raspberry Pi 5

**Version 0.1** — initial working setup.

Home Assistant Core running in Docker on a Raspberry Pi 5, subscribing over MQTT to a
[Zigbee2MQTT coordinator](https://github.com/gyuszix/esp32c6-zigbee-coordinator-pi)
running on a separate Pi Zero 2 W. Reachable over Tailscale only, no LAN or internet
exposure.

**Status:** working. HA Core in Docker, MQTT integration connected to the coordinator's
Mosquitto broker, devices auto-discovered, control confirmed end to end.

---

## Why a separate Pi, and why a separate repo

This build assumes the [ESP32-C6 Zigbee coordinator](https://github.com/gyuszix/esp32c6-zigbee-coordinator-pi)
is already running. That repo covers the C6 radio, Zigbee2MQTT, and Mosquitto — this one
only covers the layer on top: automations, dashboards, and the app.

Two reasons this isn't just bolted onto the coordinator's Pi Zero 2 W:

- **Resources.** The Zero 2 W's 512 MB RAM is enough for Zigbee2MQTT and Mosquitto, and
  not much else. Home Assistant Core wants considerably more — running both on the same
  512 MB board means swap thrashing, not headroom.
- **Failure isolation.** The coordinator's whole job is owning the Zigbee network —
  pairing, radio link, translation. If Home Assistant hangs, crashes, or is mid-upgrade,
  the Zigbee network and every paired device keep working regardless, because Zigbee2MQTT
  doesn't care whether anything is subscribed to its MQTT topics.

This mirrors how commercial setups are usually built — a small, purpose-built
radio/protocol bridge, separate from the "brain" box running the platform. The two boxes
talk over MQTT and don't share a filesystem or a failure mode.

Also runs on the [PiNAS](https://github.com/gyuszix/pinas) box — a Pi 5 already doing NFS
duty, with 15 GB of headroom to spare.

---

## Hardware

| Part | Notes |
|---|---|
| Raspberry Pi 5 | 16 GB used here; also running NFS. 4 GB+ recommended if dedicated |
| Storage | Config and database live on the same SSD as everything else on this Pi, not the SD card |

No GPIO, no wiring, no radio hardware — everything Zigbee-specific lives on the
coordinator's Pi. This box only needs to run Docker and reach the coordinator's Tailscale
IP.

---

## Software

- **Docker + Docker Compose** — official `get.docker.com` install, not the distro's
  `apt` package (see [note below](#docker-install-method))
- **Home Assistant Core** — `ghcr.io/home-assistant/home-assistant:stable`
- **Tailscale** — already running on this Pi for other purposes; HA reuses it

### Docker install method

`apt install docker.io` pulls from the distro's own repo, which lags upstream and can
land on an older Compose plugin than Docker's own docs assume. The official install
script adds Docker's own APT repository instead:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

Log out and back in (or `newgrp docker`) before `docker` works without `sudo`.

---

## Build

### 1. Config directory

Config and the SQLite database live on the SSD, not the SD card — Home Assistant writes
to its database frequently (recorder history, logbook), which is exactly the kind of
sustained small-write load that shortens an SD card's life.

```bash
mkdir -p /mnt/nas/docker/homeassistant
```

Compose files stay on the SD card, under version control here, separate from the data
they produce. If the SSD ever needs replacing, the setup isn't lost with it; if the SD
card ever needs re-flashing, the accumulated HA data isn't lost with it either.

### 2. Docker Compose

Copy [`docker-compose.yml`](docker-compose.yml) into place:

```bash
mkdir -p ~/HA-pi-zigbee
cd ~/HA-pi-zigbee
# copy docker-compose.yml here, then:
docker compose up -d
docker compose logs -f homeassistant
```

First boot takes a minute or two — it's creating the SQLite database and loading default
integrations. The container reaching `(healthy)` in `docker compose ps` is a better signal
than the log output, which can go quiet for a while during a normal first boot.

### 3. Onboarding

From a device on the same Tailscale network:

```
http://<pi-5-tailscale-ip>:8123
```

Create the admin account, name the install, set location and time zone.

### 4. MQTT integration

**Settings → Devices & Services → Add Integration → MQTT.**

- **Broker:** the coordinator Pi's Tailscale IP
- **Port:** `1883`
- **Username / password:** blank, unless Mosquitto has auth configured

On submit, this should connect immediately if the coordinator is reachable. If devices
don't appear afterward, see [Troubleshooting](#no-devices-appear-after-mqtt-connects).

---

## Remote access

Home Assistant's port is bound to this Pi's own Tailscale IP, not `0.0.0.0`:

```yaml
ports:
  - "<pi-5-tailscale-ip>:8123:8123"
```

Confirm with `docker compose ps` — the PORTS column should show the Tailscale address.
A LAN client gets connection refused.

This costs mDNS/SSDP auto-discovery (Chromecasts, some smart TVs) — `network_mode: host`
would fix that but exposes the container to the whole LAN, not just Tailscale, since
per-port Tailscale binding isn't possible with host networking. Not a trade worth making
without a concrete need for it.

### On the phone app

The iOS/Android app is just a client — it needs the same Tailscale reachability as a
browser does. Install Tailscale on the phone, log into the same tailnet, then enter
`http://<pi-5-tailscale-ip>:8123` when the app asks for a server. Works identically on
home Wi-Fi or on mobile data anywhere, since Tailscale builds the tunnel regardless of
which network the phone is actually on.

Sharing access with another person is a Tailscale-account decision, not a Home Assistant
one — invite them to the tailnet (or share the specific node) rather than sharing your own
login. Home Assistant has its own user accounts on top of that, so tailnet membership and
application login stay as two separate layers.

---

## Reliability

`restart: unless-stopped` and a healthcheck are both in the compose file:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8123"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 60s
```

The restart policy alone isn't sufficient — a container can come back "running" after a
reboot without its port actually bound, which looks fine in `docker ps` and is not fine in
a browser. The healthcheck actually calls the port rather than trusting the process is
alive, and `docker compose ps` reports `(healthy)` or `(unhealthy)` rather than just `Up`.

Confirmed by testing an actual reboot rather than trusting the policy: `docker compose
up -d` was not needed afterward, and the container reached `(healthy)` on its own within
about 15 seconds.

Software-side resilience ends at recovery, not prevention — a hard power cut can still
land the SQLite database in an unclean state (`home-assistant.log` will note it "could not
validate shutdown cleanly," and end an unfinished recorder session; both are recoverable,
not corruption). A UPS is the actual fix for that, and is future work, not yet in place.

---

## Troubleshooting

**No devices appear after MQTT connects** — check the coordinator's Zigbee2MQTT config
for `homeassistant: enabled: false`. If so, Zigbee2MQTT never publishes the discovery
messages Home Assistant listens for. Set it to `true` and `docker compose restart
zigbee2mqtt` (on the coordinator, not here).

**Container shows `Up` but the port doesn't respond** — seen once after a Pi reboot, when
`docker compose up -d` restarted an already-exited container rather than recreating it.
`docker compose down` then `up -d` forces a full recreate.

---

## Moving house

Nothing here is tied to location except the Pi's own network setup, which this repo
doesn't manage. The Tailscale identity, the MQTT broker address (a Tailscale IP, not a LAN
one), and the Home Assistant config on the SSD all travel with the hardware unchanged.

---

## Credits

- [Home Assistant](https://www.home-assistant.io/)
- [Eclipse Mosquitto](https://mosquitto.org/)
- Coordinator: [esp32c6-zigbee-coordinator-pi](https://github.com/gyuszix/esp32c6-zigbee-coordinator-pi)
- NAS host: [pinas](https://github.com/gyuszix/pinas)
