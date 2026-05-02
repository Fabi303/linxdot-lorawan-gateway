# Linxdot Miner — Hardware Reference

## Opening the Case

**Tools needed:** Phillips screwdriver, guitar pick (or similar pry tool), adhesive tape (optional, protects finish).

1. Remove the **6 Phillips screws** from the bottom of the device
2. Place the device upside down — the lid is now on top
3. Start prying at the **antenna/connector side** (the short edge with the SMA and RJ45 cutouts) — the gap is slightly easier to get into there
4. Wrap the tip of the guitar pick in adhesive tape to avoid scratching the case
5. Slide the pick along each long side to release the **3 plastic clips** (one per side, evenly spaced)
6. **Before fully lifting the lid** — a ribbon cable connects the LED board in the lid to the mainboard. Lift the lid only a few centimetres, then detach the cable first.

> **Cable management options:**
> - Unplug the ribbon cable on the **lid side** (easiest)
> - Or unclip the small LED PCB from the lid entirely — useful if you want the LEDs visible while working with the case open

The clips hook inward — sliding the pick along the seam pushes them inward to release. Do not lever upward forcefully before the clips are free.

| | |
|---|---|
| ![Side clips along the case edge](img/case_hook1.jpg) | ![Clip mechanism seen from the bottom edge](img/case_hook2.jpg) |

---

## Board Revisions

There are at least two hardware revisions of the Linxdot Miner. This documentation covers **Version 2** — if your opened device looks like the photo below, the instructions apply to your board.

![Mainboard with PCIe concentrator module](img/mainboard.jpg)

The PCIe concentrator module is clearly identifiable by its label: **"SX1302 Inside — Model: M-GW1302S — HF: 868MHz"**. The large heatsink sits on top of it.

| | Version 1 | Version 2 (this doc) |
|---|---|---|
| Concentrator | Integrated on mainboard | PCIe card (M-GW1302S) |
| LoRa LEDs in lid | Presumably wired | Not wired |
| GNSS | Possibly populated | Not populated |

---

## GPIO Reference

Rockchip RK3328 — 5 GPIO banks, 32 pins each.

**Formula:** `Absolute = Bank × 32 + Offset` (Bank A=0, B=1, C=2, D=3)

| Function | GPIO absolute | gpiochip | Offset | Access |
|---|---|---|---|---|
| SX1302 Reset | 15 | gpiochip0 | 15 | sysfs / libgpiod |
| SX1261 Reset | 17 | gpiochip0 | 17 | libgpiod (Basic Station) |
| Power Enable | 23 | gpiochip0 | 23 | sysfs |
| WORKING_LED1 | 18 | gpiochip0 | 18 | `/sys/class/leds/work-led1` |
| WORKING_LED2 | 19 | gpiochip0 | 19 | `/sys/class/leds/work-led2` |
| vcc3v3-hd8020 | 105 | gpiochip3 | 9 | Kernel (in use) |
| PHY Reset | 114 | gpiochip3 | 18 | Kernel (in use) |
| USB 5V Host | 149 | gpiochip4 | 21 | Kernel (in use) |

> **Warning:** GPIO74 (gpiochip2 offset 10) is WiFi Enable — do not touch!

---

## Status LEDs

### LED Board (in lid)

```
POWER_LED  WORKING_LED1  WORKING_LED2  PHY_LED0  PHY_LED1  PHY_LED2  LORA_TX  LORA_CONFIG  LORA_RX
```

| LED | Control | Software Access |
|---|---|---|
| POWER_LED | Hardwired 3.3V | none |
| WORKING_LED1 | GPIO18 | `/sys/class/leds/work-led1` |
| WORKING_LED2 | GPIO19 | `/sys/class/leds/work-led2` |
| PHY_LED0/1/2 | Ethernet PHY chip directly | none (automatic on LAN link/activity) |
| LORA_TX_ON_LED | SX1302 hardware directly | none |
| LORA_CONFIG_LED | SX1302 hardware directly | none |
| LORA_RX_ON_LED | SX1302 hardware directly | none |

The LoRa status LEDs are controlled directly by the SX1302 chip — not by the Rockchip. According to Linxdot Discord FAQ: *"This LED is not controlled by our software. If the 8th LED blinks/lights up, it means your LoRa concentrator is performing configurations."*

On the PCIe version (Version 2) the LoRa LED traces in the ribbon cable are not connected to the mainboard — the LEDs never light up. (assumption, because there are no references to those leds visible in the device tree and they also don't seem to be connected to the SX1302, since they do not light up, when the RX/TX leds on the concentrator board do.)

### Usable LEDs for Gateway Status

```
work-led1 → heartbeat (system running)
work-led2 → wlan0 link/activity (WiFi connected and active)
```

> **Note:** The OpenWrt UCI `led` init script does not correctly set `link`, `tx`, `rx` for the netdev trigger — a custom init script is needed.

### LED Init Script

```bash
vi /etc/init.d/leds
```

```sh
#!/bin/sh /etc/rc.common

START=97
STOP=10

start() {
    echo "LEDs: Configuring"

    # work-led1 → heartbeat (system running)
    echo heartbeat > /sys/class/leds/work-led1/trigger

    # work-led2 → WiFi link/activity
    echo netdev > /sys/class/leds/work-led2/trigger
    echo wlan0  > /sys/class/leds/work-led2/device_name
    echo 1      > /sys/class/leds/work-led2/link
    echo 1      > /sys/class/leds/work-led2/tx
    echo 1      > /sys/class/leds/work-led2/rx

    echo "LEDs: Done"
}

stop() {
    echo none > /sys/class/leds/work-led1/trigger
    echo none > /sys/class/leds/work-led2/trigger
}
```

```bash
chmod +x /etc/init.d/leds
/etc/init.d/leds enable
/etc/init.d/leds start
```

Boot order: `S97leds` starts after `S96led` (OpenWrt standard LED init) and overrides its settings.

### Blue LEDs on the Concentrator Module

Directly on the SX1302 PCIe module there are two blue LEDs controlled hardware-side by the concentrator — not controllable via software. They light up when the SX1302 is active.

---

## GNSS / GPS

### Population

The board has a **GNSS area** on the mainboard, covered by an EMC shield. Also the unpopulated footprints for the GNSS antenna are visible:

![Unpopulated GNSS connector and EMC shield](img/unpopulated_gnss_connector_and_shield.jpg)

- **GNSS SMA Connector:** 5-pin header — footprint present, **not populated** (no pins soldered)
- **Antenna matching network:** Tiny BGA component — **not populated**
- **Propably under EMC shield GNSS module:** HD8020 or similar — on PCIe version presumably **not populated**

The kernel has the GNSS VCC Enable pin (`gnss-vcc-en-h`) defined on GPIO105 and `vcc3v3-hd8020` is present as a label in the device tree — which clearly shows that the industrial version of the Linxdot is populated with an HD8020 GNSS module. The PCB was designed for GNSS from the start.

### PPS Traces Likely Already Connected

Since Linxdot designed the board professionally for an industrial GNSS version, the PPS traces are in all likelihood already connected on the PCB:

```
HD8020 GNSS Module Footprint
  ├── UART TX/RX → Rockchip UART (NMEA data)
  ├── VCC       → vcc3v3-hd8020 (GPIO105, already in kernel)
  ├── PPS       → Rockchip GPIO (kernel PPS driver)
  └── PPS       → SX1302 PPS input (direct hardware trace)
```

This would mean: **solder the module, connect the antenna, done** — no bodge wires needed.

### Retrofitting a GNSS Module (experimental)

Retrofitting would require removal of the EMC shield and soldering of small SMD components.

![Unpopulated GNSS connector and EMC shield](img/unpopulated_gnss_connector_and_shield.jpg)

**Procedure:**
1. Remove EMC shield using a hot air rework station
2. Photograph footprint and compare with known GNSS modules (HD8020, u-blox M8/M10, Quectel L76)
3. Solder matching module
4. Solder antenna matching network (BGA — reflow oven or hot air required)
5. Connect antenna
6. Check NMEA on the corresponding UART
7. Enable PPS in the kernel

**If PPS works:**
- Clock drift completely eliminated
- TTN beaconing enabled
- Precise frame timestamps for TDOA geolocation

> **Note:** BGA soldering requires experience and proper equipment. At your own risk.

### Clock Drift Without GPS

Without GPS, very good values are already achievable with `CLKSRC=1`:

| Setting | Clock Drift |
|---|---|
| `CLKSRC=0` (default) | ~1100 ppm — unacceptable |
| `CLKSRC=1` | typically ±5–15 ppm (oscillating), occasional spikes to ±30–50 ppm |

Set `CLKSRC=1` in the Basic Station configuration — see [linxdot-basicstation.md](linxdot-basicstation.md).

The drift with `CLKSRC=1` is not a fixed value — it oscillates slowly around zero as the SX1302's crystal and the RK3328 system clock drift relative to each other. Basic Station's `[SYN:WARN] Repeated excessive clock drifts` messages appear occasionally when the drift momentarily exceeds the adaptive threshold (~12–20 ppm). This is **normal behavior** and does not affect gateway operation. The system continuously recalibrates.

### USB GPS

A USB GPS module is easy to connect and provides location and time — but **no PPS** as USB latency is too variable.

```bash
# Connect USB GPS, then:
ls /dev/ttyUSB*   # GPS device
cat /dev/ttyUSB0  # check NMEA output
```

Useful only for automatic location in TTN Console — no benefit for timing accuracy.

**USB serial drivers available out of the box:**
- `cdc_acm` — ACM devices (many modern GPS modules)
- `ch341` — CH340/CH341 (common cheap USB-serial chips)
- `cp210x` — Silicon Labs CP2102/CP2104 (very common)
- `ftdi_sio` — FTDI FT232 (classic)

No driver installation needed — plug in and `/dev/ttyUSB0` appears automatically.

---

## Network

| Interface | Configuration | DHCP Client |
|---|---|---|
| eth0 | Bridge member (br-lan) | automatic on link |
| wlan0 | Client (wwan) | runs permanently |
| docker0 | Docker bridge | none |

Both interfaces are usable simultaneously — no additional configuration needed. The DHCP client for Ethernet starts automatically as soon as a cable with link is plugged in.

```bash
# Check active DHCP clients
ps | grep udhcpc

# Show IP addresses
ip addr show eth0
ip addr show wlan0
```

---

## I2C Devices

| Bus | Address | Device |
|---|---|---|
| i2c-0 | 0x12 | Thermal sensor |
| i2c-0 | 0x20 | PMIC (RK808) |
| i2c-5 | 0x60 | ECC608 Crypto Chip (Helium key) |

---

## Serial Console

- **Baudrate:** 1,500,000 (1.5 Mbit)
- **Format:** 8N1
- **Connector:** 3.5mm TRS stereo jack on mainboard (accessible after opening the case)
- **User:** root (no password by default)
- **Device:** `/dev/ttyS0` (used by kernel — not available for GNSS)

### Wiring

The jack is labeled **UART** in the PCB silkscreen and is accessible after opening the case.

![UART jack on PCB](img/uart_connector.jpg)

> **Warning:** Use a **3.3V** USB serial adapter — 5V will damage the RK3328. Many CH340/CH341 adapters have a 3.3V/5V selection jumper — make sure it is set to 3.3V.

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

| Jack contact | Linxdot signal | USB adapter pin |
|---|---|---|
| Tip | TX (out) | RXD |
| Ring | RX (in) | TXD |
| Sleeve | GND | GND |

![Adapter wired to 3.5mm plug](img/uart_jack_adapter.jpg)

---

## SPI

| Device | Function |
|---|---|
| `/dev/spidev0.0` | SX1302 Concentrator |
| `/dev/spidev0.1` | unknown / unused |
