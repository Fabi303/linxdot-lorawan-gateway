# Linxdot Miner as TTN Gateway — Basic Station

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
| SX1261 Reset | 17 | GPIO0_RK_PC1 — LBT/Spectral Scan |

> **Warning:** Always keep the LoRaWAN antenna connected when powering the device. Transmitting without an antenna can damage the SX1302 concentrator.

## Prerequisites

- Docker and docker-compose installed (both available in the stock openWRT image)
- Linxdot original container and init scripts disabled
- `/dev/spidev0.0` available
- Gateway registered in TTN Console
- Internet connection available — Docker pulls the image from Docker Hub on first run

## Determine Gateway EUI

**Do this before registering in TTN Console.** You have two options — either works, but you must use the same EUI in both docker-compose.yml and TTN Console.

### Option 1 — SX1302 Chip EUI (recommended)

The SX1302 has a unique hardware EUI that concentratord can read directly:

```bash
docker run --rm --privileged \
  --device /dev/spidev0.0 \
  --device /dev/gpiochip0 \
  -e MODEL=rak_2287 \
  xoseperez/chirpstack-concentratord:4 \
  gateway_eui
```

Set the result as `GATEWAY_EUI` in docker-compose.yml.

### Option 2 — MAC-based EUI (no extra docker command needed)

Without `GATEWAY_EUI` set, Basic Station computes an EUI-64 from the eth0 MAC address using standard FF:FE padding. You can calculate this yourself from the MAC address printed on the Linxdot label:

```
MAC address on label:  0C:86:29:E0:2E:9C
                           ↓
Insert FF:FE after byte 3: 0C:86:29:FF:FE:E0:2E:9C
                           ↓
EUI-64 (no separators):  0C8629FFFEE02E9C
```

Either start Basic Station once without `GATEWAY_EUI` and read the EUI from the log, or compute it from the label MAC as shown above. Then set `GATEWAY_EUI=0C8629FFFEE02E9C` (your value) explicitly so it stays stable.

> **Important:** Whichever EUI you choose, register that exact EUI in TTN Console and set it in docker-compose.yml. Mixing them causes a mismatch and the gateway will not appear as connected.

**Why not `GATEWAY_EUI_SOURCE=chip`?** The xoseperez/basicstation image supports this variable to let Basic Station read the chip EUI directly from the SX1302. On the Linxdot this did not work reliably. Hardcoding `GATEWAY_EUI` is the safe approach.

## Register Gateway in TTN Console

1. [eu1.cloud.thethings.network](https://eu1.cloud.thethings.network) → **Gateways → Register gateway**
2. Gateway ID: choose freely (e.g. `my-gateway`)
3. Gateway EUI: `0016C001FF14049A` (from SX1302 chip)
4. Frequency plan: `Europe 863-870 MHz (SF9 for RX2 - recommended)`
5. Enable **Require authenticated connection**
6. Click **Register Gateway**
7. Copy the generated keys immediately and store them safely — they are only shown once!

```
TC Key:   NNSXS.xxxx...  (for LNS Basic Station connection)
CUPS Key: NNSXS.xxxx...  (for CUPS, optional)
```

> **Important:** The keys are only shown when the gateway is initially created. New LNS/CUPS keys cannot be generated afterwards.

## Directory Structure

```
/opt/basicstation/
├── docker-compose.yml
└── start_custom.sh        # patched start script
```

## Create start_custom.sh

Fetch the original start script from the image and patch the `create_reset_file` function:

```bash
mkdir -p /opt/basicstation
docker run --rm xoseperez/basicstation cat /app/start > /opt/basicstation/start_custom.sh
chmod +x /opt/basicstation/start_custom.sh
```

Then replace the `create_reset_file` function in `start_custom.sh`:

```bash
function create_reset_file {

    local RESET_FILE=/app/config/reset.sh

    cat > ${RESET_FILE} << 'RESETEOF'
#!/bin/bash
# Linxdot custom reset — all three GPIOs
POWER_EN=23
SX1302_RESET=15
SX1261_RESET=17

echo "Linxdot: Power Enable GPIO${POWER_EN} HIGH"
gpioset gpiochip0 ${POWER_EN}=1
sleep 1

echo "Linxdot: SX1302 Reset GPIO${SX1302_RESET}"
gpioset gpiochip0 ${SX1302_RESET}=1
sleep 1
gpioset gpiochip0 ${SX1302_RESET}=0
sleep 1

echo "Linxdot: SX1261 Reset GPIO${SX1261_RESET}"
gpioset gpiochip0 ${SX1261_RESET}=1
sleep 1
gpioset gpiochip0 ${SX1261_RESET}=0
sleep 1
RESETEOF

    chmod +x "${RESET_FILE}"
    ln -s "${RESET_FILE}" /app/config/reset_lgw.sh 2>/dev/null

}
```

> **Background:** The original script only knows one reset pin. The Linxdot has three relevant GPIOs. The patched script sets all three in the correct sequence.

## docker-compose.yml

```yaml
version: "3"

services:
  basicstation:
    image: xoseperez/basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /opt/basicstation/start_custom.sh:/app/start
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=SX1302
      - INTERFACE=SPI
      - DEVICE=/dev/spidev0.0
      - RESET_GPIO=0          # handled by start_custom.sh
      - POWER_EN_GPIO=0       # handled by start_custom.sh
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
      - CLKSRC=1              # important! reduces clock drift from ~1100ppm to ±5–15ppm (oscillating)
      - GATEWAY_EUI=0016C001FF14049A  # replace with your SX1302 chip EUI — required, otherwise image uses eth0 MAC
      - TC_KEY=NNSXS.xxxx...  # enter TTN LNS Key here
      - TTS_REGION=eu1          # eu1 / us1 / au1 — match your TTN cluster
      - TTS_TENANT=ttn
```

## Autostart

Basic Station runs as root with `privileged: true` — no separate init script for GPIO or permissions needed. The container manages everything itself.

Basic Station starts automatically with Docker via `restart: unless-stopped`. Docker itself must start at boot — `dockerd` is already activated as `S99dockerd` on OpenWrt.

Boot sequence:
1. `S99dockerd` — Docker Daemon
2. Basic Station container — automatically via Docker

## Start and Stop

```bash
cd /opt/basicstation

# Start
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

## Expected Log Output on Successful Start

```
Protocol: LNS
LNS Server: wss://eu1.cloud.thethings.network:8887
Gateway EUI: 0016C001FF14049A

Linxdot: Power Enable GPIO23 HIGH
Linxdot: SX1302 Reset GPIO15
Linxdot: SX1261 Reset GPIO17

chip version is 0x10 (v1.0)
Concentrator started (2s350ms)
Connected to MUXS.
```

## Verify in TTN Console

Open **TTN Console → Gateways → your gateway → Live Data**. Within a minute the gateway should show as connected. Once a LoRaWAN device is in range you will see uplink frames appearing in the Live Data tab.

## Troubleshooting

### chip version is 0x00
SX1302 not responding — Power Enable not set. Check:
```bash
gpioinfo gpiochip0 | grep -E "15|17|23"
# Pins must be input/unused, not held by another process
```

### Unauthorized when connecting to TTN
- Check Gateway ID and EUI in TTN Console
- Is TC_KEY correct? Must start with `NNSXS.`
- Is `Require authenticated connection` enabled in TTN Console?

### High clock drift (>100ppm)
Set `CLKSRC=1` in docker-compose.yml. Reduces drift on the Linxdot from ~1100ppm to typically ±5–15ppm.

### `[SYN:WARN] Repeated excessive clock drifts` in the logs
This is **normal** on the Linxdot without GPS. Without a PPS signal, the SX1302 crystal and the RK3328 system clock drift relative to each other in a slow oscillation. Basic Station uses an adaptive threshold (typically ~12–20ppm) and logs a warning when it is exceeded momentarily. The gateway continues operating normally — the sync algorithm recalibrates automatically. Occasional spikes to ±30–50ppm in the q90 statistics are expected and harmless.

### Permission denied on /dev/gpiochip0 or /dev/spidev0.0
The container runs as root with `privileged: true` — this should not normally occur. If it does, set permissions manually:
```bash
chmod 666 /dev/gpiochip0
chmod 666 /dev/spidev0.0
```
These are not persistent across reboots. For a permanent fix, add the two `chmod` lines to a boot init script (e.g. `/etc/init.d/leds` or a dedicated script).

### Wrong Gateway EUI (MAC-based instead of chip EUI)
Without `GATEWAY_EUI` set, the image computes an EUI-64 from the eth0 MAC address (e.g. `0C8629FFFEE02E9C`) instead of reading the SX1302 chip EUI. The gateway connects to TTN but under the wrong EUI — it will not match the registered gateway.

Set `GATEWAY_EUI` explicitly in docker-compose.yml:
```yaml
- GATEWAY_EUI=0016C001FF14049A  # your SX1302 chip EUI
```

`GATEWAY_EUI_SOURCE=chip` is an alternative that tells Basic Station to read the EUI from the SX1302 itself, but this did not work reliably on the Linxdot. Use the hardcoded value.

## Architecture

```
SX1302 Hardware (SPI)
  ↓
xoseperez/basicstation container
  ├── start_custom.sh (patched start)
  │     └── reset.sh (Power EN + SX1302 Reset + SX1261 Reset)
  └── Basic Station v2.0.6
        └── WebSocket TLS (wss://)
              ↓
        TTN eu1.cloud.thethings.network:8887
```
