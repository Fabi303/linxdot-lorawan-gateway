# Linxdot Miner as LoRaWAN Gateway

> **Disclaimer:** Linxdot Ltd. is apparently out of business. This documentation has no affiliation with Linxdot Ltd. and is intended solely for the community to repurpose already purchased hardware. The name "Linxdot" is used only to aid discoverability.

This repository documents converting a **Linxdot Helium Miner** (approx. €25 used) into a fully functional LoRaWAN gateway.

## Hardware

| Component | Details |
|---|---|
| Board | Rockchip RK3328 |
| Concentrator | Semtech SX1302 (SPI) |
| RAM | 2 GB |
| Storage | eMMC |
| OS | OpenWrt |
| Connectivity | Ethernet, WiFi (Broadcom BCM43430) |

The Linxdot is one of the cheapest ways to run a full 8-channel SX1302 LoRaWAN gateway.

> **Warning:** Always keep the LoRaWAN antenna connected when powering the device. Transmitting without an antenna can damage the SX1302 concentrator.

---

## Step-by-Step Overview

### 1. Preparation — Disable Helium
→ [linxdot-deheliumize.md](linxdot-deheliumize.md)

The Linxdot ships with a Helium mining stack. This must be disabled before installing the LoRaWAN gateway stack.

- Disable Helium Docker container
- Disable all Linxdot-specific services
- Set root password
- Configure WiFi
- Set hostname

### 2. Choose and Install Gateway Stack

Depending on your use case there are two options:

---

## Option A — Basic Station (recommended for TTN)
→ [linxdot-basicstation.md](linxdot-basicstation.md)

```
SX1302 → xoseperez/basicstation → WebSocket TLS → TTN:8887
```

**Advantages:**
- Officially recommended by TTN
- Authenticated connection (LNS Key)
- Single container — no lora_init needed
- Basic Station manages all GPIOs itself

**Linxdot specifics:**
- Patched `start_custom.sh` required since the Linxdot has three GPIO pins (Power Enable GPIO23, SX1302 Reset GPIO15, SX1261 Reset GPIO17) but Basic Station only knows one reset pin by default
- Set `CLKSRC=1` — reduces clock drift from ~1100ppm to typically ±5–15ppm (oscillating without GPS)

---

## Option B — ChirpStack concentratord (proof of concept for TTN)
→ [linxdot-concentratord.md](linxdot-concentratord.md)

```
SX1302 → concentratord (ZMQ) → Forwarder → TTN
```

**Advantages:**
- Modern modular architecture written in Rust
- Multiple forwarders in parallel (UDP + MQTT simultaneously)

**Documented forwarder variants:**

| Variant | Stack | Target | Auth | Status |
|---|---|---|---|---|
| UDP | concentratord + udp-forwarder | TTN UDP:1700 | none | ✅ confirmed working |
| MQTT | concentratord + udp-forwarder + gateway-bridge v4 | TTN MQTT:1882 | API Key | ⚠️ gateway connects, packet events not confirmed |

**Linxdot specifics:**
- `lora_init` script required for Power Enable (GPIO23) and SX1302 Reset (GPIO15)
- GPIO17 (SX1261 Reset) must remain free for the concentratord container
- `user: "0:0"` in container required for gpiochip0 access
- `/tmp:/tmp` volume mount for ZMQ socket sharing between containers

---

## Option Comparison

| | Basic Station | concentratord |
|---|---|---|
| TTN Community | ✅ recommended | ⚠️ UDP only (confirmed) |
| Own NS | ❌ | not yet documented |
| Complexity | low | medium |
| Containers | 1 | 2–3 |
| lora_init needed | ❌ | ✅ |
| Container restart reset | ✅ handled | ⚠️ requires reboot |
| TTN auth | LNS Key (WebSocket) | API Key (MQTT) or none (UDP) |
| Clock drift fix | `CLKSRC=1` | not relevant |

---

## GPIO Reference

```
gpiochip0 (Rockchip RK3328 GPIO Bank 0)

Pin 15 — GPIO0_RK_PB7 — SX1302 Reset
Pin 17 — GPIO0_RK_PC1 — SX1261 Reset (LBT/Spectral Scan)
Pin 23 — GPIO0_RK_PC7 — Power Enable (SX1261 + SX1302)

Formula: Offset = Bank×32 + Port×8 + Pin  (A=0, B=1, C=2, D=3)
```

**Reset sequence:**
1. Power Enable (GPIO23) → HIGH
2. SX1302 Reset (GPIO15) → HIGH → LOW
3. SX1261 Reset (GPIO17) → HIGH → LOW

---

## Known Limitations

**concentratord + Basic Station protocol:**
There is currently no forwarder that translates ZMQ (concentratord output) into Basic Station WebSocket (TTN input). Anyone wanting to use concentratord with TTN via Basic Station would need to implement this middleware themselves.

**TTN Gateway MQTT:**
TTN Gateway MQTT runs on port 1882 (not 8883). gateway-bridge v4 no longer supports `concentratord` as a backend — hence udp-forwarder is needed as a local bridge.

**concentratord reset on container restart:**
The `lora_init` init script handles Power Enable (GPIO23) and SX1302 Reset (GPIO15) at boot only. If the concentratord container is restarted without a full system reboot, the reset sequence does not re-run and the SX1302 may not respond. Basic Station does not have this problem — its patched reset script runs on every container start. A proper fix would move all GPIO handling into the container itself. Needs further investigation.

**Clock drift without GPS:**
The SX1302 has its own oscillator that is not synchronized with the Rockchip. Without GPS, `CLKSRC=1` is the most important fix (Basic Station). The concentratord stack is not affected by this.

---

## Serial Console

```
Baudrate: 1,500,000 (1.5 Mbit)
Format:   8N1
User:     root (no password by default)
```

---

## Hardware Reference
→ [linxdot-hardware.md](linxdot-hardware.md)

- GPIO mapping (SX1302 Reset, Power Enable, LEDs)
- Status LEDs — work-led1/2 configurable, PHY LEDs automatic on LAN, LoRa LEDs hardware-controlled
- GNSS — footprint present, PPS traces likely connected, module can be retrofitted
- I2C devices, serial console, SPI

---

## Resources

- [ChirpStack Concentratord](https://www.chirpstack.io/docs/chirpstack-concentratord/)
- [xoseperez Docker Images](https://hub.docker.com/u/xoseperez)
- [TTN Console](https://eu1.cloud.thethings.network)
- [Basic Station Documentation](https://doc.sm.tc/station/)

---

## Acknowledgements

Without the outstanding work of **[Xose Pérez (@xoseperez)](https://github.com/xoseperez)** this project would not have been possible. His Docker images make operation on ARM hardware like the Linxdot feasible in the first place:

- [xoseperez/chirpstack-concentratord](https://hub.docker.com/r/xoseperez/chirpstack-concentratord) — Concentratord for ARM64
- [xoseperez/basicstation](https://hub.docker.com/r/xoseperez/basicstation) — Basic Station for ARM64
- [xoseperez/chirpstack-udp-forwarder](https://hub.docker.com/r/xoseperez/chirpstack-udp-forwarder) — UDP Forwarder for ARM64
- [xoseperez/chirpstack-mqtt-forwarder](https://hub.docker.com/r/xoseperez/chirpstack-mqtt-forwarder) — MQTT Forwarder for ARM64

---

## Contributing

Improvements, corrections and additions are welcome — especially for:

- **Board revisions** — differences between integrated and PCIe concentrator
- **GNSS retrofit** — anyone who removes the shield and analyses the footprint
- **USB GPS test** — NMEA and gpsd integration
- **LED mapping** — GPIO pins of the LoRa status LEDs in the lid (Version 1)
- **Own ChirpStack stack** — complete NS + AS documentation

This documentation was created through practical reverse engineering of a Linxdot PCIe miner. Other hardware revisions may differ.

---

## License

MIT License — Copyright (c) 2026 Fabian Tietz. See [LICENSE](LICENSE) for details.

---

## German Documentation

Deutsche Dokumentation: [README.de.md](README.de.md)
