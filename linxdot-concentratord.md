# Linxdot Miner as TTN Gateway — ChirpStack Concentratord

## Hardware

| Component | Details |
|---|---|
| Board | Linxdot Miner (Rockchip RK3328) |
| Concentrator | SX1302 via SPI |
| SPI Device | `/dev/spidev0.0` |
| GPIO Chip | `gpiochip0` |

## GPIO Mapping

| Function | GPIO | Notes |
|---|---|---|
| Power Enable | 23 | GPIO0_RK_PC7 — must be HIGH before SPI |
| SX1302 Reset | 15 | GPIO0_RK_PB7 |
| SX1261 Reset | 17 | GPIO0_RK_PC1 — handled by concentratord container |

## Architecture Overview

The concentratord stack uses a modular architecture — concentratord reads the hardware and publishes frames via ZeroMQ. Multiple forwarders can listen on the ZMQ socket simultaneously and forward frames to different network servers.

```
SX1302 Hardware (SPI)
  ↓
concentratord (ZMQ ipc:///tmp/concentratord_*)
  ├── udp-forwarder  → TTN UDP Port 1700       (legacy, no auth)
  └── gateway-bridge → TTN MQTT Port 1882  (API Key)
```

> **Warning:** Always keep the LoRaWAN antenna connected when powering the device. Transmitting without an antenna can damage the SX1302 concentrator.

## Prerequisites

- Docker and docker-compose installed
- Linxdot original container and init scripts disabled
- `/dev/spidev0.0` and `/dev/gpiochip0` available
- `lora_init` disabled (concentratord takes over GPIO17, avoid sysfs conflicts)
- Internet connection available — Docker pulls the images from Docker Hub on first run

## GPIO Specifics on the Linxdot

The concentratord image (`xoseperez/chirpstack-concentratord:4`) takes over GPIO17 (SX1261 Reset) itself via libgpiod. GPIO15 (SX1302 Reset) and GPIO23 (Power Enable) are set via the lora_init script using sysfs.

Since sysfs and libgpiod cannot access the same pin simultaneously, GPIO17 must remain **free** at boot:

```bash
# lora_init script — intentionally do NOT export GPIO17
# Only set GPIO15 (SX1302 Reset) and GPIO23 (Power Enable)
```

The sysfs-based lora_init script is needed because the container starts as `nobody` and libgpiod has no access to gpiochip0 without root — unless the container runs as root with `user: "0:0"`.

## lora_init Script

Since concentratord cannot set GPIO23 (Power Enable) itself (sysfs holds the pin), lora_init is needed for Power Enable and SX1302 Reset. GPIO17 remains free for the container.

```bash
vi /etc/init.d/lora_init
```

```sh
#!/bin/sh /etc/rc.common

START=99
STOP=10

SX1302_RESET_PIN=15
SX1261_POWER_EN_PIN=23
# GPIO17 (SX1261 Reset) intentionally NOT here — handled by concentratord container

GPIO_BASE="/sys/class/gpio"

gpio_export() {
    if [ ! -d "${GPIO_BASE}/gpio$1" ]; then
        echo $1 > ${GPIO_BASE}/export
    fi
    echo out > ${GPIO_BASE}/gpio$1/direction
}

gpio_unexport() {
    if [ -d "${GPIO_BASE}/gpio$1" ]; then
        echo $1 > ${GPIO_BASE}/unexport
    fi
}

gpio_set() {
    echo $2 > ${GPIO_BASE}/gpio$1/value
}

gpio_get() {
    cat ${GPIO_BASE}/gpio$1/value
}

start() {
    echo "LoRa: Initializing GPIOs"

    # Permissions for Docker container
    chmod 666 /dev/gpiochip0
    chmod 666 /dev/spidev0.0

    gpio_export $SX1261_POWER_EN_PIN
    gpio_export $SX1302_RESET_PIN

    gpio_set $SX1261_POWER_EN_PIN 0
    gpio_set $SX1302_RESET_PIN    0
    sleep 1

    # Power Enable HIGH (held by sysfs)
    gpio_set $SX1261_POWER_EN_PIN 1
    sleep 1

    # SX1302 Reset pulse
    gpio_set $SX1302_RESET_PIN 1
    sleep 1
    gpio_set $SX1302_RESET_PIN 0
    sleep 1

    echo "LoRa: Init complete"
    echo "  Power EN (GPIO${SX1261_POWER_EN_PIN}) = $(gpio_get $SX1261_POWER_EN_PIN)"
    echo "  SX1302   (GPIO${SX1302_RESET_PIN})    = $(gpio_get $SX1302_RESET_PIN)"
}

stop() {
    gpio_set $SX1302_RESET_PIN 1
    sleep 1
    gpio_set $SX1261_POWER_EN_PIN 0
    gpio_unexport $SX1261_POWER_EN_PIN
    gpio_unexport $SX1302_RESET_PIN
    echo "LoRa: Powered down"
}

restart() {
    stop
    sleep 1
    start
}
```

```bash
chmod +x /etc/init.d/lora_init
/etc/init.d/lora_init enable
/etc/init.d/lora_init start   # run immediately without rebooting
```

> **Note:** OpenWrt supports a maximum of START=99. Both `lora_init` and `dockerd` have START=99 — alphabetically `dockerd` starts before `lora_init`, which is correct.

> **Known limitation — reset on container restart:**
> `lora_init` runs once at boot. When the concentratord container is restarted (e.g. `docker-compose restart`, crash recovery, or manual stop/start), the GPIO23 Power Enable and GPIO15 SX1302 Reset sequence is **not repeated**. The SX1302 may not respond correctly after a restart without a full system reboot.
>
> Basic Station does not have this problem — its patched `start_custom.sh` runs the full GPIO sequence every time the container starts.
>
> A proper fix would be to move the GPIO23 and GPIO15 handling inside the container as well (as Basic Station does), eliminating the dependency on `lora_init` for reset. This has not yet been implemented and needs further investigation.

## Directory Structure

```
/opt/concentratord/
├── docker-compose.yml
└── config/
    └── chirpstack-gateway-bridge.toml   # only for MQTT variant
```

```bash
mkdir -p /opt/concentratord/config
```

---

## Determine Gateway EUI

**Do this before registering in TTN Console.** The EUI comes directly from the SX1302 chip — every board has a unique one. `0016C001FF14049A` used throughout this guide is an example; yours will differ.

concentratord reads the EUI automatically from the hardware at startup — no `GATEWAY_EUI` env var is needed in docker-compose. But you need to know it to register the gateway in TTN Console first.

Read it from the chip without starting the full stack:

```bash
docker run --rm --privileged \
  --device /dev/spidev0.0 \
  --device /dev/gpiochip0 \
  -e MODEL=rak_2287 \
  xoseperez/chirpstack-concentratord:4 \
  gateway_eui
```

Or from the concentratord log after first start:
```
Gateway ID retrieved, gateway_id: "0016c001ff14049a"
```

> **Note:** Run `lora_init` before the docker command if it hasn't run yet, otherwise Power Enable (GPIO23) is LOW and the SX1302 won't respond.

---

## Variant A — UDP Forwarder to TTN

The simplest variant. UDP is the oldest gateway protocol — no authentication, but TTN still supports it.

> **Note:** TTN has marked UDP as deprecated. Basic Station is the recommended path. UDP continues to work however.

### docker-compose.yml (UDP)

```yaml
version: "3"

services:
  concentratord:
    image: xoseperez/chirpstack-concentratord:4
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /tmp:/tmp
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=rak_2287
      - REGION=eu868
      - INTERFACE=SPI
      - RESET_GPIO=17         # SX1261 Reset — handled by concentratord
      - POWER_EN_GPIO=0       # Power Enable set by lora_init
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
    user: "0:0"               # root required for gpiochip0 access

  udp-forwarder:
    image: xoseperez/chirpstack-udp-forwarder
    restart: unless-stopped
    network_mode: host
    user: "0:0"
    volumes:
      - /tmp:/tmp             # share ZMQ sockets
    environment:
      - SERVER_HOST=eu1.cloud.thethings.network
      - SERVER_PORT=1700
      - SOCKET_NAME=concentratord
      - KEEPALIVE_INTERVAL=10
      - LOGGING_LEVEL=INFO
    depends_on:
      - concentratord
```

### Start

```bash
cd /opt/concentratord
docker-compose up -d
docker-compose logs -f
```

### Expected Log Output

```
concentratord: Gateway ID retrieved, gateway_id: "0016c001ff14049a"
concentratord: Starting ZeroMQ event socket
udp-forwarder: Received gateway ID from Concentratord, gateway_id: 0016c001ff14049a
udp-forwarder: Starting forwarder, server: eu1.cloud.thethings.network:1700
udp-forwarder: PULL_DATA acknowledged
udp-forwarder: Sending PUSH_DATA with rxpk to server
```

### Verify in TTN Console

Open **TTN Console → Gateways → your gateway → Live Data**. The gateway should appear as connected. Uplink frames from nearby LoRaWAN devices will show up in the Live Data tab.

---

## Variant B — MQTT Forwarder to TTN

> **Status: unconfirmed.** The gateway connection to TTN via MQTT was established successfully, but packet events (uplinks) were not delivered. The root cause has not been identified yet. This variant is documented for reference and future investigation — **use Variant A (UDP) for a working setup.**

Authenticated MQTT connection to TTN. Requires an API Key and uses gateway-bridge v4 in `semtech_udp` mode as an intermediate layer.

### Architecture

```
concentratord → ZMQ → udp-forwarder (local UDP:1700) → gateway-bridge v4 → MQTT → TTN:1882
```

> **Background:** gateway-bridge v4 no longer supports `concentratord` as a backend (only `semtech_udp` and `basic_station`). gateway-bridge v3 does support `concentratord` as a backend but is ZMQ-incompatible with concentratord v4. The solution: udp-forwarder as a local bridge between concentratord ZMQ and gateway-bridge UDP.

> **TTN MQTT Port:** TTN Gateway MQTT runs on port **1882** (unencrypted), not 8883. The standard MQTT port 8883 is used for Application MQTT, not Gateway MQTT.

### Create API Key in TTN Console

1. Gateway → **API Keys** → **Add API Key**
2. Name: `gateway-bridge-mqtt`
3. Rights: **Link as Gateway to a Gateway Server** ✅
4. Copy key (starts with `NNSXS.`)

### config/chirpstack-gateway-bridge.toml

```toml
[backend]
  type = "semtech_udp"

  [backend.semtech_udp]
    udp_bind = "0.0.0.0:1700"

[integration]
  marshaler = "protobuf"

  [integration.mqtt]
    event_topic_template   = "v3/your-gateway-id@ttn/up"
    state_topic_template   = "v3/your-gateway-id@ttn/state/{{ .StateType }}"
    command_topic_template = "v3/your-gateway-id@ttn/down"

    [integration.mqtt.auth]
      type = "generic"

      [integration.mqtt.auth.generic]
        servers       = ["tcp://eu1.cloud.thethings.network:1882"]
        username      = "your-gateway-id@ttn"
        password      = "NNSXS.xxxx..."   # enter API Key here
        clean_session = true
```

> **Important:** `event_topic_template` must use the **Gateway ID** (not the EUI). The Gateway ID is the name assigned in TTN Console (e.g. `my-gateway`), not the hardware EUI.

### docker-compose.yml (MQTT)

```yaml
version: "3"

services:
  concentratord:
    image: xoseperez/chirpstack-concentratord:4
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /tmp:/tmp
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=rak_2287
      - REGION=eu868
      - INTERFACE=SPI
      - RESET_GPIO=17
      - POWER_EN_GPIO=0
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
    user: "0:0"

  udp-forwarder:
    image: xoseperez/chirpstack-udp-forwarder
    restart: unless-stopped
    network_mode: host
    user: "0:0"
    volumes:
      - /tmp:/tmp
    environment:
      - SERVER_HOST=127.0.0.1      # local to gateway-bridge
      - SERVER_PORT=1700
      - SOCKET_NAME=concentratord
      - KEEPALIVE_INTERVAL=10
      - LOGGING_LEVEL=INFO
    depends_on:
      - concentratord

  gateway-bridge:
    image: chirpstack/chirpstack-gateway-bridge:4
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./config/chirpstack-gateway-bridge.toml:/etc/chirpstack-gateway-bridge/chirpstack-gateway-bridge.toml
      - /tmp:/tmp
    depends_on:
      - udp-forwarder
```

### Expected Log Output

```
gateway-bridge: integration/mqtt: connected to mqtt broker
gateway-bridge: integration/mqtt: subscribing to topic v3/your-gateway-id@ttn/down
gateway-bridge: integration/mqtt: publishing state ... conn
gateway-bridge: integration/mqtt: publishing event=up → v3/your-gateway-id@ttn/up
```

---

## Running Both Forwarders in Parallel

Since concentratord publishes on ZMQ, UDP forwarder and MQTT forwarder can run simultaneously — every received frame is forwarded to both:

```yaml
# All three services in one docker-compose.yml
# udp-forwarder → TTN UDP (no auth, fallback)
# gateway-bridge → TTN MQTT (authenticated)
```

---

## Forwarder Comparison

| | UDP Forwarder | MQTT via gateway-bridge |
|---|---|---|
| Authentication | none | API Key |
| TTN recommendation | deprecated | accepted |
| Complexity | low | medium |
| Reliability | good | good |
| Protocol | UDP 1700 | TCP MQTT 1882 |
| TTN status display | Connected | Connected (MQTT) |

---

## Why Not Basic Station?

For TTN Community, Basic Station is the recommended path — TTN expects manageable gateways with authenticated connections, and concentratord is designed for fixed/custom ChirpStack installations, not for TTN's management model.

The concentratord stack is documented here as a working proof of concept (UDP confirmed) and as a foundation for future own-infrastructure use.

| Stack | For TTN | For own NS |
|---|---|---|
| Basic Station | ✅ recommended | ❌ |
| concentratord + udp-forwarder | ✅ deprecated, confirmed working | — |
| concentratord + gateway-bridge MQTT | ⚠️ connects, events unconfirmed | — |
| concentratord + mqtt-forwarder | not yet documented | ✅ planned |

---

## Troubleshooting

### lgw_start failed / chip version 0x00
SX1302 not responding. Check lora_init:
```bash
cat /sys/class/gpio/gpio23/value   # must be 1 (Power Enable)
cat /sys/class/gpio/gpio15/value   # must be 0 (Reset inactive)
ls /sys/class/gpio/ | grep gpio17  # must NOT be present
```

### Permission denied on /dev/gpiochip0
`user: "0:0"` is already set in docker-compose.yml, but concentratord appears to drop privileges internally after start. The permanent fix is already in the `lora_init` script — it runs `chmod 666 /dev/gpiochip0` and `chmod 666 /dev/spidev0.0` at boot before the container starts.

If this occurs after a manual container restart without a full reboot, re-run lora_init manually:
```bash
/etc/init.d/lora_init start
```

### udp-forwarder: could not read gateway_id
ZMQ socket not reachable. Check `/tmp` volume in both containers:
```yaml
volumes:
  - /tmp:/tmp
```

### gateway-bridge: unknown backend type: concentratord
gateway-bridge v4 no longer supports `concentratord` as a backend. Solution: use `semtech_udp` as backend + udp-forwarder as local bridge.

### MQTT: Connection Refused: not authorised
- Username must be **Gateway ID**, not EUI: `your-gateway-id@ttn`
- Port must be **1882**, not 8883
- API Key must have right **Link as Gateway to a Gateway Server**

### Frames received but not showing in TTN Live Data
Check MQTT topic format — gateway-bridge must use the **Gateway ID** in the topic, not the EUI:
```toml
event_topic_template = "v3/your-gateway-id@ttn/up"  # Gateway ID ✅
# NOT:
event_topic_template = "v3/0016c001ff14049a@ttn/up"  # EUI does not work ❌
```

