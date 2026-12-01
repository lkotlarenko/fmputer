# Hardware Reference: Cardputer-Adv + M-VAVE FM-1

> Everything you need to start coding, in one place. Researched 2026-12-01.
>
> **Verification legend** used throughout:
> - ✅ **Official**: M5Stack docs, or M-VAVE's own V16 release notes / "FM-1 MIDI EN" control sheet
> - 🟡 **Derived / community**: consistent across community sources, or inferred from official data. Test it once on your units.
> - ❓ **Unverified**: no source found. Treat it as a design risk and add a bench test.
>
> Navigation: [README](../README.md) · [Connection Topologies](connection-topologies.md) · [Project Index](../ideas/README.md)

---

## Contents

1. [Cardputer-Adv: specs](#1-cardputer-adv-specs)
2. [Cardputer-Adv: complete GPIO map](#2-cardputer-adv-complete-gpio-map)
3. [Cardputer-Adv: software stack](#3-cardputer-adv-software-stack)
4. [MIDI OUT from a 3.3 V ESP32-S3 (TRS Type-A)](#4-midi-out-from-a-33-v-esp32-s3-trs-type-a)
5. [BLE MIDI reference](#5-ble-midi-reference)
6. [USB Host MIDI on the ESP32-S3](#6-usb-host-midi-on-the-esp32-s3)
7. [M-VAVE FM-1: device specs](#7-m-vave-fm-1-device-specs)
8. [FM-1 MIDI implementation (stock V16)](#8-fm-1-midi-implementation-stock-v16)
9. [FM-1 SysEx & DX7 data formats](#9-fm-1-sysex--dx7-data-formats)
10. [FM-1 transport quirks: BLE vs USB vs TRS](#10-fm-1-transport-quirks-ble-vs-usb-vs-trs)
11. [FM-1 open-source firmware ecosystem](#11-fm-1-open-source-firmware-ecosystem)
12. [Master gotcha list](#12-master-gotcha-list)
13. [Sources](#13-sources)

---

## 1. Cardputer-Adv: specs

✅ from docs.m5stack.com (K132-Adv)

| Item | Value |
|---|---|
| Core module | **Stamp-S3A**: ESP32-S3FN8, dual-core Xtensa LX7 @ 240 MHz |
| Flash / PSRAM | 8 MB flash / **no PSRAM listed**. Budget RAM accordingly (~320 KB usable SRAM heap). |
| Display | ST7789V2, 1.14", **240 × 135** px, SPI |
| Keyboard | 56 keys (4 × 14), scanned by a **TCA8418** I²C keypad controller (new on Adv, replacing the original Cardputer's 74HC138 GPIO matrix) |
| Audio | **ES8311** codec → **NS4150B** amp → 8 Ω / 1 W speaker; MEMS mic (SNR 65 dB) into the ES8311 ADC; 3.5 mm headphone jack (inserting a plug disables the speaker amp) |
| IMU | **BMI270** 6-axis (accel + gyro) |
| IR | 1 × IR emitter (TX only) |
| Storage | microSD (SPI) |
| Expansion | HY2.0-4P Grove (PORT.CUSTOM) + **EXT 2.54-14P** header |
| Wireless | Wi-Fi 2.4 GHz, Bluetooth 5 LE (no Classic BT on ESP32-S3) |
| USB | USB-C to the S3's native USB-OTG peripheral (GPIO19 D-, GPIO20 D+) |
| Battery | **1500 mAh** on units built after 2026-07-13 (earlier units: 1750 mAh) |
| Current @ 4.2 V | Idle 120.2 mA · Wi-Fi 132.3 mA · BLE 154.6 mA · off 0.23 µA |
| Size / weight | 84.0 × 54.0 × 19.6 mm / 81 g |
| Buttons | G0 = BOOT/user button (`BtnA`), side power switch |

**Download mode**: power switch OFF, hold G0, plug in USB-C, release G0.
**Charging**: the power switch must be **ON** for the battery to charge.

---

## 2. Cardputer-Adv: complete GPIO map

✅ pin tables from docs.m5stack.com/en/core/Cardputer-Adv (EN and JA pages agree).
🟡 I²C addresses come from the chip datasheets' defaults. Confirm them with an I²C scan on first boot.

### 2.1 Internal peripherals

| Function | Signal | GPIO | Notes |
|---|---|---|---|
| **ST7789V2 display** | SCK | G36 | SPI clock |
| | DAT (MOSI) | G35 | Labelled "DAT" by M5Stack |
| | CS | G37 | |
| | RS (D/C) | G34 | Labelled "RS" by M5Stack |
| | RST | G33 | |
| | Backlight | G38 | **Shared with the RGB-LED power enable (PWR_EN)**. Must be HIGH before the RGB LED works. |
| **microSD** | CS | G12 | |
| | MOSI | G14 | **Shared with EXT pin 9** |
| | MISO | G39 | **Shared with EXT pin 11** |
| | CLK | G40 | **Shared with EXT pin 7** |
| **Internal I²C bus** | SDA | G8 | Shared by TCA8418, ES8311, BMI270 **and EXT pin 8** |
| | SCL | G9 | Shared by TCA8418, ES8311, BMI270 **and EXT pin 10** |
| **TCA8418 keyboard** | I²C addr | 0x34 🟡 | Fixed address per TI datasheet |
| | INT | G11 | Active-low key-event interrupt |
| **ES8311 codec** | I²C addr | 0x18 🟡 | 0x18 with CE low (0x19 if high) |
| | I²S SCLK (BCLK) | G41 | |
| | I²S LRCK (WS) | G43 | ⚠ G43 is also UART0's default TX. Never start UART0 on its default pins. |
| | ASDOUT (codec → ESP, mic/ADC) | G46 | G46 is a strapping pin (input-only role here, fine) |
| | DSDIN (ESP → codec, DAC) | G42 | |
| | MCLK | (none) | No MCLK in the pin table. Run the ES8311 clocked from SCLK (its internal PLL supports BCLK-as-MCLK). |
| **BMI270 IMU** | I²C addr | 0x68 🟡 | 0x69 on some M5 boards. Scan both. |
| **IR emitter** | TX | G44 | ⚠ G44 is also UART0's default RX. Use the RMT peripheral for IR. |
| **Battery sense** | ADC | G10 | Through a divider. M5Unified's `M5.Power.getBatteryLevel()` handles it. |
| **BOOT button** | BtnA | G0 | Strapping pin |
| **USB** | D- / D+ | G19 / G20 | Native USB-OTG (CDC device by default; host mode possible, see §6) |

### 2.2 HY2.0-4P Grove port (PORT.CUSTOM)

```
   ┌─────────────────────────┐
   │  GND   5V   G2    G1    │   wire colour: Black  Red  Yellow  White
   └─────────────────────────┘
```

| Wire | Signal | Typical use in this lab |
|---|---|---|
| Black | GND | |
| Red | 5 V | Powers Grove units |
| Yellow | **G2** | I²C SDA (`Wire1`) for M5 knob units, **or** an ADC1_CH1 analog pot, **or** a 3rd UART TX |
| White | **G1** | I²C SCL (`Wire1`), **or** ADC1_CH0, **or** UART RX (MIDI IN through an optocoupler) |

> Knob expansion (the Cardputer has no knobs). M5Stack **Unit 8Angle** (8 pots + switch, I²C 🟡 0x43) or **Unit 8Encoder** (8 encoders with RGB, I²C 🟡 0x41) on `Wire1` (SDA=G2, SCL=G1). Check the unit's doc page for the address before coding.

### 2.3 EXT 2.54-14P header

```
                 EXT 2.54-14P (pin numbers as M5Stack labels them)
        FUNC     GPIO   PIN          PIN   GPIO    FUNC
       ┌───────────────────────────────────────────────────┐
       │ RESET    G3     1   ● ●   2    5VIN               │
       │ INT      G4     3   ● ●   4    GND                │
       │ BUSY     G6     5   ● ●   6    5VOUT              │
       │ SCK      G40    7   ● ●   8    G8     I2C_SDA     │
       │ MOSI     G14    9   ● ●   10   G9     I2C_SCL     │
       │ MISO     G39    11  ● ●   12   G13    UART_TX     │
       │ CS       G5     13  ● ●   14   G15    UART_RX     │
       └───────────────────────────────────────────────────┘
```

| Pin | GPIO / rail | Label | What to know |
|---|---|---|---|
| 1 | G3 | RESET | Just a GPIO. Labels come from the LoRa Cap. ⚠ **Strapping pin** (JTAG source). Don't drive it during boot. |
| 2 | 5VIN | | Feed 5 V **into** the Cardputer |
| 3 | G4 | INT | Free GPIO |
| 4 | GND | | |
| 5 | G6 | BUSY | Free GPIO |
| 6 | 5VOUT | | 5 V **out**. Powers the MIDI-out buffer board. 🟡 Confirm it is live on battery with the power switch ON. |
| 7 | G40 | SCK | Shared with the microSD clock |
| 8 | G8 | I2C_SDA | Shared with the internal I²C bus (keyboard/codec/IMU) |
| 9 | G14 | MOSI | Shared with microSD MOSI |
| 10 | G9 | I2C_SCL | Shared with the internal I²C bus |
| 11 | G39 | MISO | Shared with microSD MISO |
| 12 | **G13** | UART_TX | **MIDI OUT A** in this lab |
| 13 | G5 | CS | Free GPIO unless you add an EXT SPI device |
| 14 | **G15** | UART_RX | **MIDI OUT B** in this lab. Any S3 UART can be routed to any GPIO through the GPIO matrix, so the label is only a convention. |

> ⚠ **There is no 3V3 pin on the EXT header**, only 5VIN / 5VOUT / GND. That is why §4 recommends a **5 V-powered buffer** for MIDI OUT.
>
> ⚠ **Label direction discrepancy**: the current EN and JA M5Stack pages both say G13 = TX and G15 = RX. Some older/cached copies swap them. It doesn't matter for MIDI. You assign the pins in software.
>
> ⚠ **Cap LoRa-1262 conflict**: the LoRa/GPS cap uses G13/G15 for GPS. You can't run the MIDI board and the LoRa cap at the same time.

### 2.4 Free-pin budget for MIDI projects

| Need | Pins | Conflicts |
|---|---|---|
| 2 × MIDI OUT | G13, G15 (EXT) | None (LoRa cap only) |
| 3rd MIDI OUT or MIDI IN | G1 or G2 (Grove) | Gives up `Wire1` knob units |
| Extra GPIO | G3*, G4, G5, G6 | *G3 is a strapping pin |
| Knob unit | G1/G2 as `Wire1` | Excludes Grove MIDI |

---

## 3. Cardputer-Adv: software stack

### 3.1 PlatformIO baseline (✅ M5Stack's own snippet, annotated)

```ini
[env:cardputer-adv]
platform      = espressif32@6.7.0        ; Arduino-ESP32 2.0.x
board         = esp32-s3-devkitc-1
framework     = arduino
upload_speed  = 1500000
monitor_speed = 115200
build_flags =
    -DESP32S3
    -DCORE_DEBUG_LEVEL=3
    -DARDUINO_USB_CDC_ON_BOOT=1          ; Serial = native USB CDC
    -DARDUINO_USB_MODE=1                 ; HW CDC/JTAG (set 0 for TinyUSB / USB host work)
    -DCONFIG_BT_NIMBLE_MAX_CONNECTIONS=4 ; ≥2 for dual-FM-1 BLE central
lib_deps =
    https://github.com/m5stack/M5Cardputer   ; pulls in M5Unified + M5GFX
    h2zero/NimBLE-Arduino@^2.1
    fortyseveneffects/MIDI Library@^5.0
    bblanchon/ArduinoJson@^7
```

- **Arduino-ESP32 3.x** (needed for some newer USB-host examples): use the community `pioarduino` platform fork, since upstream PlatformIO `espressif32` still ships core 2.0.x. Pin your versions.
- **Make sure your M5Cardputer library release supports the Adv keyboard (TCA8418).** Older releases only scan the original Cardputer's GPIO matrix and return no keys on an Adv. If keys don't register, update the library or read the TCA8418 FIFO directly (I²C 0x34, INT on G11).
- **ESP-IDF path**: the Adv factory firmware source is at `m5stack/M5Cardputer-UserDemo` (branch `CardputerADV`). Espressif's component registry also has an `espp/m5stack-cardputer` BSP.

### 3.2 Library roles

| Library | Use |
|---|---|
| `M5Cardputer` / `M5Unified` / `M5GFX` | Display (with sprite/back-buffer), keyboard, speaker/mic via ES8311, power/battery, IMU (`M5.Imu`) |
| `NimBLE-Arduino` 2.x | BLE MIDI **central** to 1–2 FM-1s, or peripheral to a phone/DAW |
| `MIDI Library` (FortySevenEffects) | Message encode/decode on the hardware UART (TRS) ports |
| `Arduino-BLE-MIDI` (lathoub) | Optional transport for MIDI Library over BLE. For **dual central**, a hand-rolled NimBLE client (§5) is simpler and more controllable. |
| `Control-Surface` (tttapa) | Optional. Good for controller-style mapping and USB device MIDI. Its BLE support is peripheral-oriented. |
| `ArduinoJson` 7 | Profiles, projects, settings on microSD |
| `SD` / `SdFat` | microSD on its own SPI host (pins don't overlap the display) |
| ESP-IDF `usb_host` / `ESP32_Host_MIDI` | USB Host MIDI (§6) |

### 3.3 Display & keyboard conventions

- 240 × 135 landscape. Draw into an `M5Canvas` sprite and push once per frame (≈ 30 fps). Full-screen push at 40 MHz SPI takes ~3–4 ms.
- The arrow keys are printed on the **`;` (up) `.` (down) `,` (left) `/` (right)** keys and are usually accessed with **Fn**.
- Modifier keys: `Fn`, `Shift` (Aa), `Ctrl`, `Opt`, `Alt`. `G0` (top button) is a good "panic / all-notes-off".
- The TCA8418 holds a 10-event FIFO, so key presses aren't lost even if the UI task is late. Read it from **one** task only, since the I²C bus is shared with codec and IMU.

### 3.4 Bus and task ownership rules

| Resource | Owner task | Why |
|---|---|---|
| I²C0 (G8/G9) | `input_task` only | Keyboard, IMU and codec config share it. One owner means no mutex contention in the timing path. |
| SPI display | `ui_task` | |
| SPI microSD | `storage_task` (core 0, low prio) | SD writes can block 10–200 ms. Never in the clock path. |
| UART1/UART2 (MIDI) | `midi_out_task` + clock ISR | §4.5 |
| NimBLE host | NimBLE's own task (core 0) | |

---

## 4. MIDI OUT from a 3.3 V ESP32-S3 (TRS Type-A)

### 4.1 Electrical facts

| Parameter | Value |
|---|---|
| Baud | **31 250** bps, 8N1 (one 3-byte message = 0.96 ms) |
| Loop | Current loop. Logic **0** (UART low) = current flows (~5 mA). Idle/1 = no current. UART TX idles HIGH, so **no inversion** is needed with a non-inverting buffer. |
| DIN pins | Pin 4 = current **source** (+V via resistor), Pin 5 = current **sink** (driven by TX), Pin 2 = shield/GND (grounded at the **sender** only) |
| TRS Type-A (MIDI Association RP-054) | **Tip = DIN 5 (sink)** · **Ring = DIN 4 (source)** · **Sleeve = DIN 2 (shield)** |
| TRS Type-B (old Arturia/Novation) | Tip and Ring swapped. **The FM-1 is Type-A** 🟡. Type-B adapters give no signal. |
| Resistor values, 5 V system | 220 Ω on pin 4 (to +5 V), 220 Ω on pin 5 (to driver output) |
| Resistor values, 3.3 V system | **33 Ω** on pin 4 (to +3.3 V), **10 Ω** on pin 5 (to driver output), per MIDI CA-033 |

### 4.2 Recommended circuit: 5 V buffered (no 3V3 rail on EXT)

A **74AHCT1G125** (single) or **74HCT125** (quad) powered from **5VOUT** accepts 3.3 V logic (TTL thresholds: V_IH = 2.0 V) and drives the 5 V loop. It also protects the ESP32 GPIO from a shorted cable.

```
 Cardputer-Adv EXT                     74AHCT1G125  (VCC = 5VOUT, 100 nF to GND)
 ──────────────────                    ┌──────────┐
 pin 12  G13 (UART1 TX) ──────────────►│A        Y├──[220 Ω]──────► TRS TIP     (DIN 5, sink)
 pin 4   GND ──────────┬──────────────►│/OE       │
                       │               └──────────┘
 pin 6   5VOUT ────────┼──────────────────[220 Ω]──────────────────► TRS RING    (DIN 4, source)
                       └───────────────────────────────────────────► TRS SLEEVE  (DIN 2, shield)
```

### 4.3 Dual independent outputs (recommended for the trio)

Two UARTs = two independent streams. Each FM-1 gets its own port, so channel plans can be identical on both synths and a SysEx burst to one never delays notes to the other.

```
 G13 (UART1 TX) ──► 74HCT125 ch1 ──[220 Ω]──► JACK A TIP     5VOUT ──[220 Ω]──► JACK A RING
 G15 (UART2 TX) ──► 74HCT125 ch2 ──[220 Ω]──► JACK B TIP     5VOUT ──[220 Ω]──► JACK B RING
 GND ─────────────► all /OE, both SLEEVEs, 100 nF decoupling
```

### 4.4 One stream to two FM-1s ("thru" options)

The FM-1 has **no MIDI OUT/THRU on TRS** (stock TRS is IN-only), so you can't daisy-chain. Options:

| Option | How | Verdict |
|---|---|---|
| **Active split** | One UART TX → two buffer channels (inputs tied) → two jacks, each with its own 220 Ω pair | ✅ Best "one stream" option. Each receiver gets full loop current. |
| **Dual UART** (§4.3) | Two TX pins, two streams | ✅ Best overall. Same parts count, more flexibility. |
| Passive Y-split of one TRS output | Two optocoupler LEDs in parallel on one loop | ❌ Splits current (~2.5 mA each), so reception is marginal and cable-length dependent. Avoid. |
| Passive TRS splitter product | Community "fm1-midi-voice-tuner"-style splitters | 🟡 Works over short cables per community reports, but same physics as above |

### 4.5 Firmware setup

```cpp
// Arduino-ESP32: rx = -1 (unused), tx = 13 / 15
Serial1.begin(31250, SERIAL_8N1, -1, 13);   // MIDI OUT A → FM-1 #1
Serial2.begin(31250, SERIAL_8N1, -1, 15);   // MIDI OUT B → FM-1 #2
// ESP-IDF: uart_driver_install(UART_NUM_1, 256, 1024, 0, NULL, 0);
//          uart_set_pin(UART_NUM_1, 13, UART_PIN_NO_CHANGE, UART_PIN_NO_CHANGE, UART_PIN_NO_CHANGE);
```

- **Never use UART0's default pins** (G43/G44 are the codec's LRCK and the IR LED).
- **Clock priority**: 0xF8 is a single real-time byte that may legally be inserted *between* the bytes of other messages. Keep a per-port software queue and inject real-time bytes at the head, so clock never waits behind a SysEx burst.
- **Running status** saves ~33 % of bandwidth on dense CC lanes. The FM-1 should accept it (standard parser) 🟡. Make it a per-port option.
- **Pace TRS SysEx** (see §10). Insert a gap after every SysEx message.

### 4.6 Bill of materials (dual out board)

| Qty | Part |
|---|---|
| 1 | 74HCT125 (DIP-14) or 2 × 74AHCT1G125 (SOT-23-5) |
| 4 | 220 Ω ¼ W |
| 1 | 100 nF ceramic |
| 2 | 3.5 mm stereo (TRS) panel jacks, e.g. PJ-320/PJ-307 |
| 1 | 2 × 7 2.54 mm female header (mates to EXT), or M5 EXT proto board |
| 2 | 3.5 mm **TRS-to-TRS** (stereo) cables. Type-A sender to Type-A receiver is a straight cable. |
| opt. | 6N138 or H11L1 + 220 Ω + 1N4148 for a MIDI **IN** on G1 |

---

## 5. BLE MIDI reference

### 5.1 GATT (✅ MIDI Association BLE-MIDI spec)

| Item | UUID |
|---|---|
| MIDI Service | `03B80E5A-EDE8-4B33-A751-6CE34EC4C700` |
| MIDI I/O Characteristic | `7772E5DB-3868-4112-A1A9-F2669D106BF3` (properties: read, write-without-response, notify) |

### 5.2 Packet format

```
 [Header 1ttttttt] [TS 1ttttttt] [status] [data...] ( [TS] [status] [data...] )*
   header: bit7=1, bit6=0, bits5..0 = timestamp[12:7]
   TS:     bit7=1, bits6..0 = timestamp[6:0]       (13-bit ms timestamp, wraps 8192 ms)
```

- Several messages per packet. Running status is allowed after a TS byte.
- **SysEx** across packets: the first packet has `hdr ts F0 ...`, continuation packets start with **header only** (no TS) then data, and the final `F7` is preceded by a TS byte.
- Default ATT_MTU 23 gives a **20-byte payload**. Request MTU 247 (`NimBLEDevice::setMTU(247)`) for SysEx.

### 5.3 Dual-central topology on ESP32-S3 (Cardputer → FM-1 #1 + FM-1 #2)

- The ESP32-S3 controller supports multiple simultaneous LE connections. NimBLE-Arduino's default limit is 3 (`CONFIG_BT_NIMBLE_MAX_CONNECTIONS`). Set ≥ 2 explicitly.
- Scan filtering: filter advertisements by the **MIDI Service UUID**, then identify each FM-1 by **BLE address**. Save the addresses as `fm1_a` / `fm1_b` in `/lab/config.json` during a one-time "pair" screen. ❓ The FM-1's advertised name isn't documented, so don't rely on it.
- Per connection: `connect()` → `getService(MIDI_SVC)` → `getCharacteristic(MIDI_CHR)` → `subscribe(true, onNotify)` (FM-1 key notes come back on **ch 1**) → `writeValue(buf, len, /*response=*/false)`.
- **Connection interval**: ask for 7.5–15 ms (`setConnectionParams(6, 12, 0, 200)`). With two links the controller interleaves events, so expect **~7.5–20 ms latency with several ms of jitter** per link. That's fine for notes and CCs, **not ideal for MIDI clock**. Prefer TRS for clock-critical work.
- **Coalesce writes**: one write per connection event, carrying all pending messages (up to MTU-3 bytes). Don't write one packet per note.
- **Disable Wi-Fi** during BLE performance. Coexistence time-slicing adds jitter.
- ❓ Security: if the FM-1 demands encryption, handle NimBLE "just works" pairing in the client security callbacks. Store bonds (NimBLE persists them in NVS).
- Stock FM-1 is a BLE MIDI **peripheral only** (it can't connect to other BLE controllers itself). A peripheral normally accepts **one central at a time**, so disconnect the phone/DAW before the Cardputer connects.

---

## 6. USB Host MIDI on the ESP32-S3

| Topic | Detail |
|---|---|
| Capability | ESP32-S3 USB-OTG supports **host mode** (ESP-IDF `usb_host` library. Arduino-ESP32 exposes a USB Host API on S2/S3/P4). |
| Libraries | ESP-IDF `usb_host` + a small USB-MIDI class driver (bulk IN/OUT endpoints of the MIDI Streaming interface) · `sauloverissimo/ESP32_Host_MIDI` (Arduino/PlatformIO, USB host + BLE + more) · `esp32beans/esp32usbmidi` examples |
| USB-MIDI packet | 4 bytes: `[cable<<4 | CIN] [status] [d1] [d2]`. CIN 0x8 note-off, 0x9 note-on, 0xB CC, 0xC PC, 0xE PB, 0x4 SysEx start/continue, 0x5/0x6/0x7 SysEx end (1/2/3 bytes), 0xF single real-time byte |
| FM-1 side | USB-C, **class-compliant** MIDI (+ audio in V16, with USB Loopback setting). It's a **device only** and can't host. |
| ⚠ VBUS | ❓ The Cardputer-Adv docs don't say the USB-C port **sources 5 V** in host mode. Assume it doesn't. Use an **OTG Y-cable with power injection**, or power the FM-1 from its own battery **and** check it enumerates without host VBUS. Read the schematic (`Sch_M5CardputerAdv_v1.0`) before relying on this. |
| ⚠ One device | Plan for **one** USB device. Hub support in ESP-IDF's host stack is recent and limited. |
| ⚠ Debugging | In host mode you lose USB-CDC `Serial`. Log to the screen or to a UART on G1/G2. Reflash with the G0 download-mode procedure. |
| Why bother | USB is the **reliable SysEx path** (full DX7 banks, 4104 bytes) and has the lowest latency. It's the best transport for the [patch librarian](../ideas/02-syxlab-patch-librarian.md). |

---

## 7. M-VAVE FM-1: device specs

| Item | Value | Status |
|---|---|---|
| Engine | 6-operator, 32-algorithm FM, DX7-voice compatible | ✅ |
| Polyphony | **20 voices** shared dynamically across **8 parts** (V16). V15 and earlier: 12 voices, 1 part. | ✅ V16 notes |
| Presets | 128 voice slots (PC 0–127 → Voice 001–128). DX7 32-voice banks import/export. | ✅ |
| FX | One shared **stereo** FX chain: Filter, Reverb, Delay, Distortion, Chorus, Phaser (re-orderable). V16 stores FX separately in **128 FX groups** (FX001–FX128). | ✅ |
| Sequencer | 64 steps/pattern (V16), 16-pattern pool, 8-track × 8-column arrangement, per-step ratchet | ✅ |
| Arpeggiator | Yes. V16: triggered by **external MIDI notes** | ✅ |
| Keyboard | 27-key silicone keyboard (27 key LEDs) | 🟡 manual |
| Display | 1.54" colour TFT | 🟡 manual |
| Battery | Built-in 2000 mAh Li-ion, USB-C charging | 🟡 manual |
| Audio out | 3.5 mm TRS stereo out (engine is mono, FX are stereo) | 🟡 review |
| USB-C | Class-compliant MIDI + USB audio (V16 adds "USB Loopback") | ✅ / 🟡 |
| Bluetooth | BLE MIDI peripheral | ✅ |
| MIDI IN | 3.5 mm TRS, **Type-A, input only** | 🟡 |
| MCU | JieLi AC791N ("WL82"), single-bank flash, no debug header | 🟡 awesome-fm-1 |
| Firmware | Stock V16 (2026-10-20/21). Official open branch **FM1 Open V14**. Large custom-firmware ecosystem (§11). | ✅ |

---

## 8. FM-1 MIDI implementation (stock V16)

### 8.1 Channels

| Setting | Default | What it receives |
|---|---|---|
| **Per-Voice (part) receive channel** ×8 (V16) | ❓ defaults not documented. Set them by hand. | Notes, PC, PB, aftertouch, CC1/2/4/11/64 for parts on that channel. Several parts may share a channel (layering). |
| `midich` / "Midi Chn" (pre-V16 global) | **All / Omni** | Same as above, single part |
| **Effect Ch** ("effectch") | **ch 2** | FX CCs (V16: CC70–93). Notes 0–26 on this channel **light key LEDs** without sounding. |
| System real-time | (no channel) | Clock / Start / Continue / Stop |

> **Rule:** never put a playing part on the Effect channel. In V16, set each FM-1's Effect Ch to **16** and keep parts on 1–15. (V16 "corrected" overlap routing, but keeping them separate removes ambiguity.)

#### Recommended channel plans for two FM-1s

| Plan | FM-1 #1 parts | FM-1 #1 FX ch | FM-1 #2 parts | FM-1 #2 FX ch | Use with |
|---|---|---|---|---|---|
| **A: mirrored** (dual ports) | Voice 1–8 → ch 1–8 | 16 | Voice 1–8 → ch 1–8 | 16 | Dual TRS (§4.3), dual BLE. Cardputer addresses by **port**. |
| **B: split** (shared bus) | Voice 1–7 → ch 1–7 | 8 | Voice 1–7 → ch 9–15 | 16 | One stream, active split (§4.4). 14 parts total. |

### 8.2 Channel voice messages (✅ "FM-1 MIDI EN" sheet + V16 notes)

| Message | Bytes | Range | Response |
|---|---|---|---|
| Note On | `9n kk vv` | vel 1–127 | Sound. **vel 0 = Note Off** (fixed in V15). Velocity-sensitive since V15. |
| Note Off | `8n kk vv` | | Release |
| Program Change | `Cn pp` | 0–127 | Voice **001–128** (zero-based) |
| Pitch Bend | `En ll mm` | 14-bit | Range per Voice: up/down **1–24 semitones** (default 12) |
| Channel Aftertouch | `Dn vv` | 0–127 | Aftertouch (DX7 controller) |
| CC 1 | `Bn 01 vv` | 0–127 | Mod wheel |
| CC 2 | `Bn 02 vv` | 0–127 | Breath controller |
| CC 4 | `Bn 04 vv` | 0–127 | Foot controller |
| CC 7 | `Bn 07 vv` | 0–127 | **Master volume** (V16) |
| CC 11 | `Bn 0B vv` | 0–127 | **Expression**, per Voice on matching channel (V16) |
| CC 64 | `Bn 40 vv` | <64 off / ≥64 on | Sustain |
| CC 121 | `Bn 79 00` | | V16: **resets Expression to 127 only** (not a full controller reset) |
| CC 123 | `Bn 7B 00` | | All notes off 🟡. Use V16 **Panic** (hold PLAY/STOP) as fallback. |

- CC1/2/4/aftertouch act as **DX7 performance controllers**. What they modulate depends on the FM-1's controller routing and the patch's mod sensitivities (AMS, pitch-mod sens) ❓. Test per patch.
- **No operator/envelope/algorithm CCs exist** on stock firmware. Deep sound editing goes through **SysEx parameter change** (§9.2), which is 7 bytes per parameter and works on any transport.
- NRPN: **none**.

### 8.3 FX CC map, stock V16 (Effect Ch)

V16 moved the FX block from CC0–23 to **CC70–93**, with the same six groups of four (✅ group boundaries from the official release notes). Within each group, the order **[Switch, P1, P2, P3]** carries over from the official V15 sheet 🟡 (M-VAVE hasn't published the V16 per-CC order. Verify with the test in §8.5).

| CC (V16) | CC (V15) | Effect | Parameter | Range | Notes |
|---|---|---|---|---|---|
| **70** | 0 | Filter | Switch | 0 = off, ≥1 = on | |
| **71** | 1 | Filter | Type | 0 LPF · 1 BPF · 2 HPF | |
| **72** | 2 | Filter | Cutoff | **0–107** (≈100 Hz–20 kHz) | values >107 clamp |
| **73** | 3 | Filter | Q | **0–10** | values >10 clamp |
| **74** | 4 | Reverb | Switch | 0 / ≥1 | |
| **75** | 5 | Reverb | Type | 0 Room · 1 Hall · 2 Plate | |
| **76** | 6 | Reverb | Decay | 0–100 | |
| **77** | 7 | Reverb | Mix | 0–100 | |
| **78** | 8 | Delay | Switch | 0 / ≥1 | |
| **79** | 9 | Delay | Decay (feedback) | 0–100 | |
| **80** | 10 | Delay | Rate (time) | 0–100 | not tempo-synced via CC ❓ |
| **81** | 11 | Delay | Mix | 0–100 | |
| **82** | 12 | Distortion | Switch | 0 / ≥1 | |
| **83** | 13 | Distortion | Gain | 0–100 | |
| **84** | 14 | Distortion | Tone | 0–100 | |
| **85** | 15 | Distortion | Level | 0–100 | |
| **86** | 16 | Chorus | Switch | 0 / ≥1 | |
| **87** | 17 | Chorus | Freq (rate) | 0–100 | |
| **88** | 18 | Chorus | Depth | 0–100 | |
| **89** | 19 | Chorus | Mix | 0–100 | |
| **90** | 20 | Phaser | Switch | 0 / ≥1 | |
| **91** | 21 | Phaser | Freq (rate) | 0–100 | |
| **92** | 22 | Phaser | Depth | 0–100 | |
| **93** | 23 | Phaser | Mix | 0–100 | |

- **CC assignments are fixed**. Re-ordering effects on the FX page doesn't move them.
- The FX chain is **global** (one stereo chain for all 8 parts). Per-part FX isn't possible. Use per-part CC11 / level for mix moves.
- **V15 and the YouTube walkthrough** ("Using MIDI CCs with the FM-1") describe the **CC0–23** layout. On V16 those CCs no longer address FX. CC1/2/4/7/11 have their performance meanings.

### 8.4 Value-scaling quirk ("dead zone")

Ranges are **0–100, 0–107, 0–10 or 0–2, not 0–127**, and values above the max are **clamped**. A raw 0–127 knob therefore does nothing for the top ~21 % of its travel (cutoff: 16 %, Q: 92 %!). **Always rescale in the Cardputer:**

```cpp
uint8_t scaleToFx(uint8_t v127, uint8_t maxVal) { return (uint16_t(v127) * maxVal + 63) / 127; }
// cutoff: scaleToFx(v, 107); Q: scaleToFx(v, 10); type: scaleToFx(v, 2)
```

Low-resolution params (Q = 11 steps, types = 3) step audibly. Smooth them with **hysteresis** (only send when the scaled value changes) to avoid flooding the bus with duplicates.

### 8.5 Two-minute verification script (run once per firmware)

1. Set Effect Ch = 16. Send `BF 46 7F` (CC70 = 127). The filter should switch **on** on screen.
2. Sweep CC72 0→107 on ch 16. Cutoff should sweep. If the reverb moves instead, the per-group order differs: note it in the profile.
3. Send `B0 07 40` (CC7 = 64 on ch 1). Master volume should halve.
4. Send `C0 05`. Voice 006 should load on the part receiving ch 1.
5. Send clock at 120 BPM with `FA`. With SEQ Sync on, the sequencer should follow.
6. Save findings to `/lab/profiles/fm1-stock-v16.json` (format in [Connection Topologies §7](connection-topologies.md#7-device-profile-files-on-microsd)).

### 8.6 System real-time (✅)

| Byte | Message | FM-1 response |
|---|---|---|
| `F8` | Clock (24 PPQN) | Follows external BPM when **Sync** is on (ARP and SEQ pages). Tempo knob is then ignored. |
| `FA` | Start | Start from step 0 |
| `FB` | Continue | **Same as Start. No resume.** |
| `FC` | Stop | Stop |
| SPP / MTC | | Ignored. Design for bar-aligned restarts, not mid-song positioning. |

The FM-1 **does not transmit** clock, CC, PC or PB. It sends **notes only** (keys/arp/seq) over USB and BLE, on **ch 1**. Notes received over MIDI **are not echoed** (no soft thru).

---

## 9. FM-1 SysEx & DX7 data formats

### 9.1 Messages the FM-1 understands

| Purpose | Format | Size | Status |
|---|---|---|---|
| **Single parameter write** | `F0 43 10 gg pp vv F7`. Param `= gg×128 + pp` (0–155), value `vv`. | 7 B | ✅ official sheet |
| DX7 single voice (VCED) | `F0 43 0n 00 01 1B <155 data> <chk> F7` | 163 B | ✅ (accepted on import) |
| DX7 32-voice bank (VMEM) | `F0 43 0n 09 20 00 <4096 packed> <chk> F7` | 4104 B | ✅. After receipt, the FM-1 **waits for you to choose a destination bank** on the device. |
| Bank export | Device sends the selected bank's 32 presets as DX7 VMEM | 4104 B | ✅. **DX7 voice data only**: no ENV extras, FX library, Voice/part config, patterns or globals. |
| Identity request | `F0 00 32 45 00 00 00 40 7F F7` → reply contains `FM-1_016` | | 🟡 SyntHub |
| Key LED | via SysEx (key 0–26, brightness 0–127). Simpler: notes 0–26 on Effect Ch. | | 🟡 / ✅ |

- **Checksum** (VCED/VMEM): `chk = (-sum(data_bytes)) & 0x7F`, computed over the data payload only (not the header).
- `n` = device/channel nibble (0 = ch 1). ❓ Whether the FM-1 checks `n`: send `n = 0` to be safe.
- The `10` in the param-change header is the DX7 "parameter change, ch 1" byte (`1n`). The `gg` byte holds the parameter group in DX7 terms (0 = voice) plus the two high bits of the parameter number, which is why it reads as `gg×128`.

### 9.2 DX7 VCED parameter numbers (for param-change and the librarian)

Operators are stored **OP6 first**. Base offset per operator: OP6 = 0, OP5 = 21, OP4 = 42, OP3 = 63, OP2 = 84, OP1 = 105.

| Offset in op block | Parameter | Range |
|---|---|---|
| 0–3 | EG Rate 1–4 | 0–99 |
| 4–7 | EG Level 1–4 | 0–99 |
| 8 | Keyboard level scaling break point | 0–99 (39 = C3) |
| 9 / 10 | KLS left / right depth | 0–99 |
| 11 / 12 | KLS left / right curve | 0–3 (−LIN, −EXP, +EXP, +LIN) |
| 13 | Keyboard rate scaling | 0–7 |
| 14 | Amp mod sensitivity | 0–3 |
| 15 | Key velocity sensitivity | 0–7 |
| 16 | **Output level** | 0–99 |
| 17 | Osc mode | 0 ratio / 1 fixed |
| 18 | Freq coarse | 0–31 |
| 19 | Freq fine | 0–99 |
| 20 | Detune | 0–14 (7 = centre) |

| Param # | Global parameter | Range |
|---|---|---|
| 126–129 | Pitch EG Rate 1–4 | 0–99 |
| 130–133 | Pitch EG Level 1–4 | 0–99 (50 = centre) |
| **134** | **Algorithm** | 0–31 (= algorithms 1–32) |
| 135 | Feedback | 0–7 |
| 136 | Osc key sync | 0–1 |
| 137 | LFO speed | 0–99 |
| 138 | LFO delay | 0–99 |
| 139 | LFO pitch mod depth | 0–99 |
| 140 | LFO amp mod depth | 0–99 |
| 141 | LFO key sync | 0–1 |
| 142 | LFO wave | 0–5 (tri, saw↓, saw↑, square, sine, S&H) |
| 143 | Pitch mod sensitivity | 0–7 |
| 144 | Transpose | 0–48 (24 = C3) |
| 145–154 | Voice name (10 ASCII chars) | 32–127 |
| 155 | Operator on/off mask (bit5 = OP1 … bit0 = OP6) | 0–63 |

> Example: set the algorithm to 5 on the FM-1 → `F0 43 10 01 06 04 F7` (param 134 = 1×128 + 6, value 4).
>
> Bank (VMEM) packing differs from VCED: 128 bytes per voice with bit-packed fields. Port the pack/unpack from **Dexed** (`PluginData.cpp`, GPL-3.0 like this repo) or the `msfa` code (Apache-2.0) rather than re-deriving it. Dexed's algorithm table also tells you which operators are **carriers** per algorithm (needed by the randomizer).

---

## 10. FM-1 transport quirks: BLE vs USB vs TRS

| | **USB-C MIDI** | **BLE MIDI** | **3.5 mm TRS (Type-A)** |
|---|---|---|---|
| Direction | In + out (out = notes only, ch 1) | In + out (out = notes only, ch 1) | **IN only** (stock) |
| Cardputer role needed | USB **host** (§6), experimental | BLE **central** (§5) | UART TX + buffer (§4) |
| Latency / jitter | Lowest (~1 ms) | ~7.5–20 ms, several ms of jitter | ~1 ms per 3-byte message, deterministic |
| Clock quality | Excellent | Usable but jittery. Avoid for tight sync. | **Excellent**. Preferred for clock. |
| SysEx | ✅ Full banks (4104 B). Recommended path. | 🟡 Works in principle (MTU-split). Large dumps are slow. Test. | ⚠ **Input buffer overflows after ~60 bytes** (community report). Param-change (7 B) is fine **with ~2–5 ms pacing**. **No bank dumps over TRS.** |
| Firmware updates | ✅ (M-UPGRADE / web installers) | | |
| Multi-host | One host | One central at a time | One sender per jack |
| Power | Can power the FM-1 | | |
| Cables | USB-C (+ OTG power-inject) | none | TRS-TRS stereo cable |

Other quirks:

- **CC1 on the Effect channel**: on V15 it was *Filter Type*, not mod wheel. On V16 the FX block is at 70–93, but keep performance CCs off the Effect channel anyway.
- **Notes on the Effect channel** light LEDs instead of sounding. That's a "my drum part is silent" trap, and also a free **visual feedback channel** (step-cursor display on the FM-1's keys!).
- **Continue = Start**. The FM-1 can't resume mid-pattern.
- **Pitch-bend range is per Voice** (V16). Set it on the device. There's no RPN 0 support documented ❓.
- **Velocity 0 = note-off** works since V15. Prefer explicit `8n` note-offs anyway.
- **USB Loopback (V16)**: when on, computer/BT audio is mixed into the USB recording stream. Turn it off to record the synth only.

---

## 11. FM-1 open-source firmware ecosystem

Install path for almost all of these: a **browser web installer (Chrome/Edge) over USB-MIDI SysEx**, or the official **M-UPGRADE** app (Windows/macOS) to go **back to stock**. Curated index: `github.com/cicloid/awesome-fm-1` (~300 entries).

> ⚠ **Brick risk on newer units.** Units sold since autumn 2026 use a **UC25HQ80** flash chip instead of the older Puya part. Some custom firmwares check only for the Puya ID: they keep saves in RAM and their updater then **refuses later installs**. Recovery needs the AC791N's download mode (see Felucca issue #320 / the rescue tools linked from awesome-fm-1). **Before flashing anything, read the target firmware's README for UC25HQ80 support.**

### 11.1 The firmwares you named

| Firmware | Repo | What it is | Lab relevance | Status |
|---|---|---|---|---|
| **FM1 Open (V14)** | `m-vave/fm1_open` | M-VAVE's **official** open branch (GPL-3.0 + SDK linking exception). **8 tracks**, 6 engines (FM, 303, PSG, Pluck, 808, Sampler), 8 sample slots, browser **Workbench** at open.m-vave.com/fm1-workbench | Best documented MIDI map of any open firmware (table below). Ideal **drum/bass** brain for FM-1 #1. | ✅ found |
| **FM1-RDX** | (none found) | **Not found** in awesome-fm-1, GitHub search, or news coverage | Can't be planned around. Possibly a mis-remembered name. | ❌ not found |
| **Loom FM-1** | `Co-oscillator/Loom-FM-1` | 5-track synth/sampler/groovebox, **14 engines**, Felucca-based, GPL-3.0. (Also **LOOM-8**, `charlesvestal/fm1-loom`, an OP-XY-style groovebox, MPL-2.0.) | Self-contained groovebox. Cardputer as clock + macro surface. | ✅ found |
| **TRIBE** | `apiel/fm1-tribe` | **10-track groovebox**, any engine on any track. Web installer, browser emulator, manual. **Beta**. GPL-3.0. | Strong "drum machine" side of an asymmetric rig | ✅ found |
| **AMB-1** | `charlesvestal/fm1-amb` | Generative ambient machine that plays itself from power-on. GPL-3.0. Many forks (HYP-1, LOF-1, ECO-1, GRAV-1, DUB-1, genAMB…). | [Idea 07](../ideas/07-twin-firmware-generative-pair.md) | ✅ found |
| **CTL-1** | `charlesvestal/fm1-ctl` | Turns the FM-1 into a **MIDI controller** with its own General MIDI sounds. Web installer. GPL-3.0. | Makes an FM-1 a better **input device** for the Cardputer (BLE/USB out) | ✅ found |

Others worth knowing: **Felucca** (`hugelton/Felucca`, the base most forks build on, with web installer and editor), **SLOOP** (4-track groovebox), **Melodee** (10 engines), **Tuna** (generative), **S1Vave** (8-voice VA), **ECHOFIELD** (granular), **BaudGirl firmware** (adds **BLE MIDI host mode** to the FM-1).

### 11.2 FM1 Open V14 MIDI map (🟡 midi.guide, Oct 2026)

| Channel | Default target |
|---|---|
| 1–7 | Tracks 1–7 (changeable per track on SEQ page 8/8) |
| 10 | Track 8 (drums: 36 kick, 38 snare, …) |

| CC | All engines | FM | 303 | PSG | Pluck |
|---|---|---|---|---|---|
| 1 | | vibrato depth | env mod | LFO depth | LFO depth |
| 2 / 4 | | breath / foot | | | |
| 5 | | | slide time | | |
| 7 | track volume | | | | |
| 10 | pan (64 = centre) | | | | |
| 11 | expression (0 silent, 127 = full) | | | | |
| 64 | | sustain | sustain | sustain | sustain |
| 71 | | | resonance | | |
| 72 | | | | release | release |
| 74 | | | cutoff | noise | brightness |
| 75 | | | decay | | decay |
| 91 | reverb send | | | | |
| 120 / 121 / 123 | all sound off / reset ctrls / all notes off | | | | |

> ⚠ **CC 70–93 mean different things per firmware.** On stock V16, CC 91 = Phaser Freq. On FM1 Open, CC 91 = reverb send and CC 74 = 303 cutoff. This is why every project uses **per-device profile files** ([Connection Topologies §7](connection-topologies.md#7-device-profile-files-on-microsd)) instead of hard-coded CC numbers.

### 11.3 Asymmetric firmware strategy (FM-1 #1 ≠ FM-1 #2)

| FM-1 #1 | FM-1 #2 | What you gain |
|---|---|---|
| **FM1 Open** (808 + 303 + sampler on ch 10/1–7) | **Stock V16** (20-voice, 8-part poly FM + DX7 SysEx) | Drums/bass + poly FM pads. Both MIDI maps documented. **Recommended.** [Idea 05](../ideas/05-split-brain-live-rig.md) |
| **TRIBE** or **Loom** | Stock V16 | Self-sequencing groovebox + external-sequenced FM. The Cardputer mainly drives FM-1 #2 and clocks both. |
| **CTL-1** | Stock V16 | FM-1 #1 becomes a keyboard/controller feeding the Cardputer over BLE. The Cardputer re-maps and forwards to FM-1 #2. [Idea 06](../ideas/06-chord-arp-companion.md) |
| **AMB-1** | **AMB-1 fork** or Tuna | Self-playing generative pair. The Cardputer conducts and records. [Idea 07](../ideas/07-twin-firmware-generative-pair.md) |
| Stock V16 | Stock V16 | Simplest, fully documented, 40 voices / 16 parts total. [Idea 01](../ideas/01-twin-fm-groovebox.md) |

---

## 12. Master gotcha list

| # | Gotcha | Workaround |
|---|---|---|
| 1 | No 3V3 on EXT | 5 V buffered MIDI out (§4.2) |
| 2 | UART0 default pins = codec LRCK + IR LED | Use UART1/UART2 on G13/G15 |
| 3 | SD SPI shares pins with EXT SPI | Don't add EXT SPI devices, or give them CS = G5 and share the bus carefully |
| 4 | I²C shared by keyboard, IMU, codec, EXT | One owner task for I²C0. Put knob units on `Wire1` (Grove). |
| 5 | M5Cardputer lib version vs Adv keyboard | Use a release with TCA8418 support |
| 6 | No PSRAM | Fixed-size pattern pools, no big heap allocations at runtime |
| 7 | FM-1 FX ranges 0–100/107/10/2, clamped | Rescale (§8.4) |
| 8 | V15 tutorials show CC0–23 | Stock V16 uses CC70–93. Profile-driven CC maps. |
| 9 | FM-1 TRS is IN-only, Type-A | Type-A wiring. No daisy-chain. Dual outputs. |
| 10 | TRS SysEx overflow ~60 B | Param-change only, paced. Banks over USB/BLE. |
| 11 | FM-1 sends no clock, no CC | The Cardputer is always the **clock master** |
| 12 | Continue = Start, no SPP | Bar-aligned starts. Re-send Start on loop. |
| 13 | BLE jitter with two links | TRS for clock and drums. BLE for CC/FX/patches. Wi-Fi off. |
| 14 | BLE peripheral accepts one central | Disconnect phone/DAW first |
| 15 | USB host VBUS unknown | OTG power-inject cable, or USB host as experimental |
| 16 | Notes on Effect Ch don't sound | Keep parts off the FX channel (Effect Ch = 16) |
| 17 | Per-Voice channels default undocumented | Configure both units by hand to Plan A/B (§8.1) |
| 18 | Custom FW + UC25HQ80 flash = brick risk | Check README support before flashing |
| 19 | G3 / G0 / G46 strapping pins | Don't hold them at boot |
| 20 | LoRa Cap uses G13/G15 | Not combinable with the MIDI board |

---

## 13. Sources

- M5Stack Cardputer-Adv docs (EN/JA/SKU): https://docs.m5stack.com/en/core/Cardputer-Adv · https://docs.m5stack.com/ja/core/Cardputer-Adv · https://docs.m5stack.com/en/products/sku/K132-Adv
- Cardputer-Adv schematic: `Sch_M5CardputerAdv_v1.0` (linked from the M5Stack doc page)
- espp Cardputer BSP (I²C address notes): https://components.espressif.com/components/espp/m5stack-cardputer
- M-VAVE download centre (V16 firmware, release notes, "FM-1 MIDI EN" control sheet): https://www.m-vave.com/download.html
- SyntHub FM-1 V16 map: https://synthub.roomi-fields.com/devices/m-vave/fm-1/v16/
- FM1 Open V14 CC map: https://midi.guide/d/m-vave/fm1-community/
- The Synth Source FM-1 MIDI guide: https://thesynthsource.com/fm-1-midi-guide/
- Baud Girl FM-1 MIDI guide: https://m-vave-fm1-midi-guide.up.railway.app/
- awesome-fm-1 index: https://github.com/cicloid/awesome-fm-1
- Synth Anatomy FM-1 review: https://synthanatomy.com/2026/07/m-vave-fm-1-review-low-budget-pocket-fm-ynthesizer-with-iconic-sounds.html
- FM-1 user manual (manuals.plus): https://manuals.plus/?p=21387493
- YouTube "Using MIDI CCs with the FM-1": https://www.youtube.com/watch?v=vWRd1A8I3gc (not watched. It covers the pre-V16 CC0–23 table, which matches the official V15 sheet.)
- ESP32_Host_MIDI: https://github.com/sauloverissimo/ESP32_Host_MIDI · Arduino-ESP32 USB Host API: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/usb_host.html
- MIDI Association specs: BLE-MIDI 1.0, RP-054 (TRS), CA-033 (3.3 V signalling)
