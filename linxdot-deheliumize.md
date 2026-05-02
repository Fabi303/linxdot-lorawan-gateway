# Linxdot Miner — Deheliumize & OpenWrt Basic Configuration

## Overview

The Linxdot Miner ships with OpenWrt and a Helium mining stack. This guide describes how to disable the Helium stack and operate the device as a standard OpenWrt system — in preparation for use as a LoRaWAN gateway.

## Serial Access

The Linxdot exposes a serial console via a **3.5mm TRS stereo jack** on the mainboard, labeled **UART** in the PCB silkscreen. Accessible after opening the case — see [linxdot-hardware.md § Opening the Case](linxdot-hardware.md#opening-the-case) for the disassembly procedure (6 screws + 3 plastic clips). Connect a USB serial adapter before powering on.

![UART jack on PCB](img/uart_connector.jpg)

> **Warning:** Use a **3.3V** USB serial adapter. 5V will damage the RK3328. Many CH340/CH341 adapters have a 3.3V/5V jumper — verify it is set to 3.3V.

```
  3.5mm TRS plug (side view):

  ┌──────┬──────┬──────────────────────┐
  │ TIP  │ RING │       SLEEVE         │──► insert into PCB jack
  └──┬───┴──┬───┴──────────┬───────────┘
     │      │              │
    TX      RX            GND   ← Linxdot signals
     │      │              │
   RXD     TXD            GND   ← USB serial adapter
                                  ⚠ 3.3V logic level — NOT 5V!
```

![Adapter wired to 3.5mm plug](img/uart_jack_adapter.jpg)

- **Baudrate:** 1,500,000 (1.5 Mbit)
- **Format:** 8N1
- **User:** root (no password)

See [linxdot-hardware.md](linxdot-hardware.md) for the full GPIO and connector reference.

---

## Step 1 — Disable Helium Docker Container

```bash
# Show running containers
docker ps

# Stop all containers
docker stop $(docker ps -a -q)

# Disable autostart (don't delete — there is plenty of space on eMMC)
docker update --restart=no $(docker ps -a -q)

# Verify
docker ps
# Expected output: empty
```

---

## Step 2 — Disable Linxdot Services

```bash
# Linxdot Manager (main management service)
/etc/init.d/linxdot-mgr.procd stop
/etc/init.d/linxdot-mgr.procd disable

# Gateway Init
/etc/init.d/linxdot_gateway_init stop
/etc/init.d/linxdot_gateway_init disable

# Custom WiFi Management (disable for standard OpenWrt WiFi)
/etc/init.d/linxdot_wifi stop
/etc/init.d/linxdot_wifi disable

# Phone-home and setup services
/etc/init.d/linxdot_check disable
/etc/init.d/linxdot_setup disable
/etc/init.d/device-observatory disable

# Port 80 management
/etc/init.d/linxdot_odd stop
/etc/init.d/linxdot_odd disable

# Logging services
/etc/init.d/linxdot_log_set stop
/etc/init.d/linxdot_log_set disable

# Watchdog reboot service
/etc/init.d/watchcat stop
/etc/init.d/watchcat disable

# Optional: clear watchdog config
uci set watchcat.@watchcat[0].disabled='1'
uci commit watchcat
```

---

## Step 3 — Set Root Password

```bash
passwd
```

---

## Step 4 — Configure WiFi

### Create Broadcom Firmware Symlink

The Linxdot Broadcom WiFi driver expects a device-specific firmware name that is not present in standard OpenWrt:

```bash
cd /lib/firmware/brcm/
ln -s brcmfmac43430-sdio.bin brcmfmac43430-sdio.linxdot,r01.bin

# Verify
ls -la /lib/firmware/brcm/
# lrwxrwxrwx brcmfmac43430-sdio.linxdot,r01.bin -> brcmfmac43430-sdio.bin
```

### Configure WiFi Client (Station Mode)

```bash
# Set regulatory domain (adjust for your country)
uci set wireless.radio0.country='DE'

# Enable radio
uci set wireless.radio0.disabled='0'

# Define WiFi interface as client
uci set wireless.sta=wifi-iface
uci set wireless.sta.device='radio0'
uci set wireless.sta.mode='sta'
uci set wireless.sta.network='wwan'
uci set wireless.sta.ssid='SSID'           # adjust SSID
uci set wireless.sta.encryption='psk2'
uci set wireless.sta.key='PASSWORD'        # adjust password

# Create logical network 'wwan'
uci set network.wwan=interface
uci set network.wwan.proto='dhcp'

# Save changes
uci commit wireless
uci commit network

# Restart network
/etc/init.d/network restart wifi reload
```

> **Note:** If the interface already exists, use `wireless.@wifi-iface[0]` instead of `wireless.sta`.

---

## Step 5 — Set Hostname

```bash
uci set system.@system[0].hostname='MyLinxdot'   # adjust name
uci commit system
/etc/init.d/system reload
```

---

## Result

After these steps the Linxdot is a standard OpenWrt system without Helium dependencies:

- Helium container no longer running but remains on eMMC
- All Linxdot-specific services disabled
- WiFi client works with standard OpenWrt
- Root password set
- Hostname configured

The device is now ready for installation of the LoRaWAN gateway stack — either Basic Station or concentratord.

---

## Next Steps

- [Basic Station Stack](linxdot-basicstation.md) — recommended for TTN Community
- [concentratord Stack](linxdot-concentratord.md) — recommended for own infrastructure
