# Hardware & MIDI Specification

> The reference sheet for FMputer firmware work. If you are writing code against the
> Cardputer-Adv or talking to an FM-1, everything you need should be on this page.
> Anything we could not confirm from a primary or well-sourced community document is
> labelled, so nobody ships code built on a guess.

**Confidence legend** (used throughout this doc and the blueprints):

| Tag | Meaning |
|-----|---------|
| ✅ **Verified** | Stated by M-VAVE / M5Stack docs, or consistently documented by community reverse-engineering. |
| 🟡 **Derived** | Inferred from verified facts (e.g. a V16 CC number = old CC + 70). Very likely correct; confirm on hardware. |
| 🔬 **Probe** | Unknown. Must be measured on real hardware with the *MIDI Lab* probe tool ([idea 07](../ideas/07-midi-lab-router-probe.md)) before features depend on it. |

---

## Table of Contents

1. [Golden Rules (Zero-Soldering Contract)](#1-golden-rules-zero-soldering-contract)
2. [M5Stack Cardputer-Adv](#2-m5stack-cardputer-adv)
3. [M-VAVE FM-1](#3-m-vave-fm-1)
4. [FM-1 V16 MIDI Implementation](#4-fm-1-v16-midi-implementation)
5. [FX Control: CC Map & Value Scaling](#5-fx-control-cc-map--value-scaling)
6. [SysEx: DX7 Voice Formats](#6-sysex-dx7-voice-formats)
7. [SysEx: M-VAVE Native Messages (Read-Only Reference)](#7-sysex-m-vave-native-messages-read-only-reference)
8. [BLE MIDI Transport Rules](#8-ble-midi-transport-rules)
9. [USB-C MIDI Host Transport Rules](#9-usb-c-midi-host-transport-rules)
10. [Alternative FM-1 Firmwares & the Flash-Chip Caveat](#10-alternative-fm-1-firmwares--the-flash-chip-caveat)
11. [Open Questions (Probe Checklist)](#11-open-questions-probe-checklist)
12. [Sources](#12-sources)

---

## 1. Golden Rules (Zero-Soldering Contract)

Every FMputer feature must work with **nothing but the two products as they ship** plus, at most, an off-the-shelf cable or hub:

| Allowed link | Hardware needed | Notes |
|---|---|---|
| **Wireless BLE MIDI** (default) | None | Cardputer-Adv is the BLE *Central*; each FM-1 is a BLE MIDI *Peripheral*. One or two FM-1s at once. |
| **Wired USB-C MIDI** (optional) | USB-C OTG cable, or a **powered** USB-C OTG hub | Cardputer-Adv acts as USB Host; FM-1 is a class-compliant USB MIDI device. One FM-1 direct, two via a hub. |
| ~~TRS MIDI~~ | ❌ excluded | The Cardputer-Adv has no MIDI-out circuit; adding one would need soldering. Also, the FM-1's TRS input overflows on SysEx above ~60 bytes. |
| ~~Custom FM-1 firmware~~ | ❌ not required | FMputer targets **stock official V16**. Nothing we build asks you to reflash the synth. |

---

## 2. M5Stack Cardputer-Adv

### 2.1 Core specs ✅

| Item | Value |
|---|---|
| Module | M5Stamp **Stamp-S3A** |
| SoC | **ESP32-S3FN8**, dual-core Xtensa LX7 @ 240 MHz, 512 KB SRAM |
| Flash | 8 MB (quad SPI) |
| PSRAM | **None** (the `FN8` part has no PSRAM. Budget RAM accordingly, see [§2.6](#26-ram-budget-no-psram)) |
| Display | **ST7789V2**, 1.14", **240 × 135** px, RGB565, SPI |
| Keyboard | **56 keys** (4 rows × 14 columns), scanned by a **TCA8418** I²C keypad controller (interrupt-driven) |
| Storage | microSD (SPI) |
| IMU | **BMI270** 6-axis (accel + gyro) |
| Audio | **ES8311** codec → NS4150B 1 W amp + speaker; MEMS mic; 3.5 mm headphone out (speaker muted when plugged) |
| Radio | Wi-Fi 2.4 GHz + **Bluetooth 5 LE** (no Classic BT on ESP32-S3) |
| USB | USB-C wired to the ESP32-S3 **native USB** pins (GPIO19 D−, GPIO20 D+) |
| IR | 1 × IR transmitter |
| Battery | Li-Po. **1500 mAh** on units after the 2026-07-13 revision (earlier units: 1750 mAh) |
| Expansion | Grove HY2.0-4P, EXT 2.54 mm 14-pin header (unused by FMputer: zero-soldering) |

### 2.2 Pin map ✅

| Function | GPIO |
|---|---|
| LCD MOSI / SCK / CS / DC / RST | 35 / 36 / 37 / 34 / 33 |
| LCD backlight | 38 (docs also list 38 as the RGB-LED power enable; drive HIGH) |
| I²C SDA / SCL (shared: TCA8418, BMI270, ES8311) | 8 / 9 |
| Keyboard interrupt (TCA8418 INT) | 11 |
| microSD CS / MOSI / CLK / MISO | 12 / 14 / 40 / 39 |
| I²S (ES8311) SCLK / LRCK / DSDIN (to codec) / ASDOUT (from codec) | 41 / 43 / 42 / 46 |
| IR TX | 44 |
| Battery ADC | 10 |
| Boot / user button | 0 |
| Grove (yellow / white) | 2 / 1 |
| USB D− / D+ | 19 / 20 |

> I²C addresses are not printed on the product page. Typical defaults: **TCA8418 `0x34`**, **BMI270 `0x68`/`0x69`**, **ES8311 `0x18`**. 🟡 Run an I²C scan at first boot and log the results, or rely on `M5Cardputer`/`M5Unified`, which already know the board.

### 2.3 Keyboard layout ✅

Physical legend (unshifted), row by row. `Fn` combos provide navigation:

```text
Row 0:  `   1   2   3   4   5   6   7   8   9   0   -   =   DEL
Row 1:  TAB Q   W   E   R   T   Y   U   I   O   P   [   ]   \
Row 2:  FN  SFT A   S   D   F   G   H   J   K   L   ;   '   ENTER
Row 3:  CTL OPT ALT Z   X   C   V   B   N   M   ,   .   /   SPACE
```

| Combo | Action (system-wide FMputer convention) |
|---|---|
| `Fn + ;` / `Fn + .` | ▲ Up / ▼ Down |
| `Fn + ,` / `Fn + /` | ◀ Left / ▶ Right |
| `Fn + `` ` | ESC / back |
| `ENTER` | Select / confirm |
| `DEL` | Back / delete |
| `TAB` | Cycle focus / next panel |

Keys are reported by the TCA8418 as press **and** release events. That is what makes the keyboard usable as a (velocity-less) musical keyboard and for chord-hold gestures. **N-key rollover:** the TCA8418 buffers up to 10 events in its FIFO. The Cardputer matrix has no per-key diodes 🔬, so test which 3- and 4-key chords ghost before relying on large chords. FMputer's chord pads use *one key = one chord* to stay safe.

### 2.4 USB-C port roles

* **Device mode** (default): USB-Serial/JTAG for flashing and logs (`ARDUINO_USB_MODE=1`, `ARDUINO_USB_CDC_ON_BOOT=1`).
* **Host mode** (FMputer USB transport): the native USB-OTG controller drives the port. While in host mode the serial console is **not** available over USB. Log to the screen or microSD instead.
* **VBUS 5 V output in host mode: 🔬 unconfirmed.** M5Stack does not document whether the Cardputer-Adv sources 5 V on its USB-C VBUS. The FM-1 has its own battery, but a USB device usually only enumerates when it sees VBUS. **Zero-solder answer:** use a **powered USB-C OTG hub** (with PD pass-through input) so the hub supplies VBUS. This also enables two wired FM-1s. See [§9](#9-usb-c-midi-host-transport-rules).

### 2.5 Recommended toolchain

| Choice | Value |
|---|---|
| Build system | PlatformIO (Arduino framework on `espressif32`; arduino-esp32 **≥ 3.0**, which USB Host MIDI requires) |
| Board | `esp32-s3-devkitc-1` with Cardputer overrides (or M5Stack's `m5stack-stamps3` board when available) |
| Board support | `m5stack/M5Cardputer` (pulls `M5Unified` + `M5GFX`) for display, keyboard, IMU, codec |
| BLE | `h2zero/NimBLE-Arduino` **2.x** |
| USB Host MIDI | `sauloverissimo/ESP32_Host_MIDI` (MIT, ESP-IDF USB Host driver) or a thin custom class driver on ESP-IDF `usb_host` |
| JSON | `bblanchon/ArduinoJson` 7.x |
| SD | Arduino `SD` (SPI) on its own `SPIClass` (FSPI/HSPI) bus |

Baseline `platformio.ini` from M5Stack (to be extended in the firmware phase):

```ini
[env:cardputer-adv]
platform = espressif32        ; pin a version once validated
board = esp32-s3-devkitc-1
framework = arduino
upload_speed = 1500000
build_flags =
    -DESP32S3
    -DARDUINO_USB_CDC_ON_BOOT=1
    -DARDUINO_USB_MODE=1
lib_deps =
    https://github.com/m5stack/M5Cardputer
    h2zero/NimBLE-Arduino@^2.5.1
```

### 2.6 RAM budget (no PSRAM)

512 KB SRAM total. After the Arduino core plus Wi-Fi (off) and NimBLE (2 connections), roughly **~250–300 KB** of heap is realistic 🟡. Rules:

* Never hold a full 32-voice bank **unpacked** for more than one bank at a time (32 × 155 B = 4.9 KB; fine). Hold the **packed** 4,096 B form for browsing.
* No full-screen double framebuffer at 16-bit (240×135×2 = 64.8 KB). Use M5GFX **sprites for sub-regions** (e.g. a 240×100 canvas = 48 KB, or 8-bit palette sprites).
* Patch-library search runs off an on-SD index streamed in pages, never the whole library in RAM.

---

## 3. M-VAVE FM-1

### 3.1 Synth engine ✅

| Item | Value |
|---|---|
| Engine | 6-operator, 32-algorithm FM, DX7-patch compatible |
| Firmware (stock, current) | **V16**, released **2026-10-21** |
| Polyphony | **20 voices**, shared across parts (V16; V14 was 12 voices, single-timbral) |
| Multitimbrality | **8 parts** (V16). Each part has its own MIDI receive channel, level, pan, pitch-bend range, glide and ±100-cent fine tune. Parts can share a channel to layer. |
| FX | 6 blocks: **Filter, Reverb, Delay, Distortion, Chorus, Phaser** (true-stereo chain on V16). Order on the FX page is user-rearrangeable; **CC assignment is fixed regardless of order**. |
| Sequencer / arp | Arpeggiator (V16 accepts external notes as trigger). V16: 64-step patterns (pool of 16), per-step ratchet ×1–4, an 8-track arrangement grid (per unit). |
| Presets | 128 presets, handled in **banks of 32** for DX7 import/export (V16 Bank Export / Import) |
| MIDI ports | USB-C (class-compliant in/out), **BLE MIDI** (peripheral; in/out), 3.5 mm **TRS MIDI IN** (Type A, input only) |
| Bluetooth role | **Peripheral only.** Stock FM-1 cannot connect *out* to another BLE device, so **two FM-1s cannot talk to each other directly**. FMputer becomes the hub. |
| USB role | **Device only.** The FM-1 cannot host a USB keyboard. |

### 3.2 What the FM-1 transmits ✅

* Notes it plays, on **MIDI channel 1**, over USB and BLE.
* **Nothing else**: no CCs, no Program Change, no pitch bend, no clock.
* Exceptions: **V16 Bank Export** (user-triggered on the FM-1) sends a bank's 32 presets as a standard DX7 `.syx` ✅. Which transports carry it (USB/BLE) is 🔬. M-VAVE tool queries also get SysEx replies (see [§7](#7-sysex-m-vave-native-messages-read-only-reference)).

Consequence: apart from user-triggered bank exports, FMputer **cannot read back** the FM-1's current preset, part setup or FX state. The Cardputer must be the **source of truth** and keep a *shadow state* of every parameter it sends (see [SOFTWARE_ARCHITECTURE.md §5](SOFTWARE_ARCHITECTURE.md#5-shadow-state--the-source-of-truth-rule)).

---

## 4. FM-1 V16 MIDI Implementation

### 4.1 Channels

| Setting (GLO menu) | Factory value | Purpose |
|---|---|---|
| **Note channel** (`midich`) | **All / Omni** ✅ (official sheet) | Pre-V16 single part. On V16 each of the 8 Voices (parts) has its own receive channel; **per-Voice defaults are not documented** 🔬, so the setup wizard sets them explicitly (e.g. Voices 1–8 → ch 1–8). Parts may share a channel to layer. |
| **Effect Ch** (`effectch`) | **2** ✅ (no "All" option) | FX CCs (see [§5](#5-fx-control-cc-map--value-scaling)) **and, on V16, key-LED control**: notes **0–26** on this channel light the FM-1's 27 key LEDs (Note On vel > 0 = on, Note Off / vel 0 = clear) **without sounding** ✅. Positions are fixed regardless of octave/transpose. |

> ⚠️ With an Omni note channel and Effect Ch 2, notes on ch 2 may light LEDs instead of (or as well as) playing, and CC 1 on ch 2 is a **Filter Type** change on ≤ V15. FMputer's setup wizard therefore moves **Effect Ch to an unused channel** (e.g. 16; confirm the selectable range 🔬) and never puts a playing part on it.
>
> 💡 **Free visual feedback:** the key LEDs make the FM-1 a status display for FMputer (step cursor, current chord tones, which unit is armed). Ideas 02, 06 and 07 use this.

### 4.2 Channel-voice messages received (per part channel)

| Message | Status | Behaviour | Confidence |
|---|---|---|---|
| Note On / Off | `9n` / `8n` | Velocity-sensitive (since V15); Note On vel 0 = Note Off | ✅ |
| Pitch Bend | `En` | Range per part: **Pitch Up / Pitch Dn = 1–24 semitones**, factory 12 / 12. Unaffected by channel role. | ✅ |
| Channel Aftertouch | `Dn` | Received (official sheet). Routing to DX7 AT matrix 🔬 | ✅ |
| Program Change | `Cn pp` | Selects preset, like the Preset knob. **PC 0 = preset 1**. No bank select documented. | ✅ (V16 per-part behaviour 🔬) |
| CC 1 Mod Wheel | `Bn 01` | DX7-style modulation | ✅ |
| CC 2 Breath | `Bn 02` | Documented as received; whether it is routed to the DX7 breath matrix is 🔬 | 🟡 |
| CC 4 Foot | `Bn 04` | Received | ✅ |
| CC 7 Volume | `Bn 07` | **V16:** master volume; overrides the system output volume (V15 ignored it). Master vs per-part on V16 is 🔬. | ✅ / 🔬 |
| CC 11 Expression | `Bn 0B` | **V16:** expression 0–127 for Voices on matching channels | ✅ |
| CC 121 Reset Controllers | `Bn 79` | **V16:** restores Expression to 127 for matching Voices. Not a full controller reset. | ✅ |
| CC 64 Sustain | `Bn 40` | Received on the MIDI channel | ✅ |
| CC 120 / 123 | `Bn 78` / `Bn 7B` | Not documented. V16 has a **Panic** (hold PLAY/STOP); for remote panic send per-note offs + CC 123 + CC 120. | 🔬 |

### 4.3 System messages

| Message | Behaviour | Confidence |
|---|---|---|
| MIDI Clock `F8` | With **Sync** enabled on the Arp / Sequencer page, follows clock at **24 PPQN**; Tempo knob ignored | ✅ |
| Start `FA` / Stop `FC` | Starts and stops with the clock source | ✅ |
| Continue `FB` | **Same as Start** (restarts from step 0, no resume) | ✅ |
| Song Position `F2` / MTC `F1` | **Discarded** | ✅ |
| SysEx `F0…F7` | DX7 single-parameter write (official), voice / bank dumps; channel settings do not apply. **V16 bank import waits for you to choose a destination Bank on the FM-1** before writing. USB is the community-recommended path for banks. | ✅ (USB) / 🔬 (BLE) |

### 4.4 Known firmware quirks

| Quirk | Mitigation in FMputer |
|---|---|
| TRS SysEx overflows above ~60 bytes | We never use TRS. |
| SysEx dumps reported unanswered over "standard MIDI" while working over USB (V16 forum report) | Prefer USB for bank loads; BLE SysEx must pass the probe ([§11](#11-open-questions-probe-checklist)) before the Librarian enables it by default. |
| Sending a burst of simultaneous notes can momentarily pause synthesis (V16 forum report) | MIDI engine staggers chord note-ons by ≈1 ms per note (configurable *strum floor*). |
| Stuck notes on early firmwares | Engine tracks every sounding note per device and part; `Panic` sends explicit note-offs + CC 123 + CC 120. |
| Importing DX7 banks can overwrite factory presets, and factory reset restores the *last import* (community report, pre-V16). V16 asks for a destination bank first. | Librarian keeps a **backup set** on SD, warns before any bank write and prompts the user to pick the destination bank on the FM-1 ([idea 01](../ideas/01-syx-librarian-tag-browser-breeder.md)). |

---

## 5. FX Control: CC Map & Value Scaling

### 5.1 History

* **≤ V15:** FX on **CC 0–23** on the Effect channel, per M-VAVE's official "FM-1 MIDI" control sheet: per block `[Switch, P1, P2, P3]`, with the ranges below. ✅
* **V16:** the old map is **disabled**. The official V16 release notes put FX on the **contiguous CC 70–93** range on the Effect channel (Filter 70–73, Reverb 74–77, Delay 78–81, Distortion 82–85, Chorus 86–89, Phaser 90–93), each group controlling the effect's on/off and its parameters. ✅ The per-parameter order inside each group is **🟡 derived** as `V16 CC = 70 + V15 CC` (M-VAVE has not published the V16 per-CC table).
* **V16 FX library:** 128 named FX groups stored separately from sound presets. Changing a preset, pattern or arranger column **no longer changes FX** ✅, which keeps FMputer's FX shadow valid across program changes.

### 5.2 V16 FX CC table (send on **Effect Ch**)

| CC (V16) | Legacy CC | Block | Parameter | Valid range | Dead zone |
|---:|---:|---|---|---|---|
| **70** | 0 | Filter | On / Off | 0 = off, ≥1 = on (send 0 / 127) | — |
| **71** | 1 | Filter | Type | 0 = LP, 1 = BP, 2 = HP | 3–127 🟡 |
| **72** | 2 | Filter | Cutoff | **0–107** (≈100 Hz → 20 kHz) | 108–127 |
| **73** | 3 | Filter | Resonance (Q) | **0–10** | 11–127 |
| **74** | 4 | Reverb | On / Off | 0 / ≥1 | — |
| **75** | 5 | Reverb | Type | 0 = Room, 1 = Hall, 2 = Plate | 3–127 🟡 |
| **76** | 6 | Reverb | Decay | **0–100** | 101–127 |
| **77** | 7 | Reverb | Mix | **0–100** | 101–127 |
| **78** | 8 | Delay | On / Off | 0 / ≥1 | — |
| **79** | 9 | Delay | Decay (feedback) | **0–100** | 101–127 |
| **80** | 10 | Delay | Rate (time) | **0–100** | 101–127 |
| **81** | 11 | Delay | Mix | **0–100** | 101–127 |
| **82** | 12 | Distortion | On / Off | 0 / ≥1 | — |
| **83** | 13 | Distortion | Gain | **0–100** | 101–127 |
| **84** | 14 | Distortion | Tone | **0–100** | 101–127 |
| **85** | 15 | Distortion | Level | **0–100** | 101–127 |
| **86** | 16 | Chorus | On / Off | 0 / ≥1 | — |
| **87** | 17 | Chorus | Freq (rate) | **0–100** | 101–127 |
| **88** | 18 | Chorus | Depth | **0–100** | 101–127 |
| **89** | 19 | Chorus | Mix | **0–100** | 101–127 |
| **90** | 20 | Phaser | On / Off | 0 / ≥1 | — |
| **91** | 21 | Phaser | Freq (rate) | **0–100** | 101–127 |
| **92** | 22 | Phaser | Depth | **0–100** | 101–127 |
| **93** | 23 | Phaser | Mix | **0–100** | 101–127 |

Rules ✅ (official ranges): The FM-1 clamps each value to its max, so any value above the ceiling is a **dead zone** (the last ~20 % of a hardware knob does nothing). CCs outside the FX range on the Effect channel are discarded. FX state is **global per unit**, not per part. The cutoff and rate curves between endpoints (linear vs. log) are not published 🔬.

> Legacy firmware support: FMputer stores a per-device `fxCcBase` (`70` for V16, `0` for ≤ V15) so the same code drives older units.

### 5.3 Value-rescaling formulas

FMputer UIs always work in a **normalised float `x ∈ [0.0, 1.0]`** (or musical units) and convert at the edge. **Never send raw 0–127 to an FX CC.**

```c
// Continuous parameter → CC value with a hard ceiling (no dead zone).
static inline uint8_t fx_scale(float x, uint8_t ceiling) {   // ceiling: 100, 107 or 10
    if (x <= 0.f) return 0;
    if (x >= 1.f) return ceiling;
    return (uint8_t)lroundf(x * ceiling);
}

// Incoming 0–127 controller (e.g. IMU, LFO, external knob) → full usable travel.
static inline uint8_t fx_rescale127(uint8_t v, uint8_t ceiling) {
    return (uint8_t)((v * ceiling + 63) / 127);              // integer rounding
}

// Enum parameters: clamp, never wrap.
static inline uint8_t fx_enum(int idx, uint8_t maxIdx) {     // maxIdx: 2 for Type params
    return (uint8_t)(idx < 0 ? 0 : (idx > maxIdx ? maxIdx : idx));
}

// On/Off: send 0 or 127 (anything ≥1 is "on").
static inline uint8_t fx_toggle(bool on) { return on ? 127 : 0; }
```

**Resolution notes:**

* **Resonance** has only **11 steps**. LFOs on Q will audibly stair-step. FMputer's LFO engine marks Q as `stepped` and quantises with hysteresis to avoid chattering between two values.
* **Cutoff** has 108 steps. An LFO at slow rates should **dedupe** (only transmit when the integer value changes) to save BLE bandwidth.
* Musical display for cutoff (approximate, assumes log mapping 🔬):
  `f(Hz) ≈ 100 · 200^(cc/107)` (100 Hz at 0, 20 kHz at 107). Label it "≈" in the UI until measured.

### 5.4 Recommended CC update budget

Per FM-1 over BLE, keep **automated CC traffic ≤ ~200 messages/s** (each CC = 3 bytes + timestamp; running status helps). The LFO engine updates at most every 10 ms per destination and only on value change.

---

## 6. SysEx: DX7 Voice Formats

The FM-1 accepts **Yamaha DX7 (Mark I) voice data**. These are the standard Yamaha layouts. The FM-1-specific behaviours are marked.

### 6.1 Message envelopes

| Message | Bytes on the wire | Layout |
|---|---|---|
| **Single voice (VCED)** | **163** | `F0 43 0n 00 01 1B` + 155 data + checksum + `F7` |
| **32-voice bank (VMEM)** | **4,104** | `F0 43 0n 09 20 00` + 4,096 data + checksum + `F7` |
| **Parameter change** | 7 | `F0 43 1n gg pp vv F7` |
| Raw `.syx` files on disk | 155/163 or 4,096/4,104 | Some files omit the envelope. Accept bare 4,096-byte VMEM and bare 155-byte VCED and wrap them. |

* `n` = device / MIDI channel nibble (0–15). Community dumps for the FM-1 use **`n = 0`** ✅. Whether the FM-1 ignores or checks `n` is 🔬. Always send `n = 0`.
* **Checksum:** `cs = (128 − (sum(data) & 0x7F)) & 0x7F`, over the data bytes only (not header, not `F7`).
* **Where does a single voice land?** 🔬 (edit buffer of the active part? overwrite a slot?). **Where does a bank land?** Community report: **it overwrites preset slots** (the factory set is lost unless backed up). Exact slot range 🔬.
* **Parameter change for live edits: ✅ officially documented** by M-VAVE as `F0 43 10 pp qq vv F7` (single-parameter write, param = `pp×128 + qq`, 0–155, value `vv`). Per-transport behaviour over BLE is 🔬 (probe P3). The visual editor ([idea 03](../ideas/03-visual-fm-operator-editor.md)) uses it as its primary push and keeps a debounced full-voice fallback.

### 6.2 VCED: single voice, 155 bytes (unpacked)

Operators are stored **OP6 first** (OP6, OP5, …, OP1), 21 bytes each:

| Offset in op block | Parameter | Range |
|---:|---|---|
| 0–3 | EG Rate 1–4 | 0–99 |
| 4–7 | EG Level 1–4 | 0–99 |
| 8 | Keyboard Level Scaling Break Point | 0–99 (39 = C3) |
| 9 | KLS Left Depth | 0–99 |
| 10 | KLS Right Depth | 0–99 |
| 11 | KLS Left Curve | 0–3 (−LIN, −EXP, +EXP, +LIN) |
| 12 | KLS Right Curve | 0–3 |
| 13 | Keyboard Rate Scaling | 0–7 |
| 14 | Amp Mod Sensitivity | 0–3 |
| 15 | Key Velocity Sensitivity | 0–7 |
| 16 | Output Level | 0–99 |
| 17 | Oscillator Mode | 0 = ratio, 1 = fixed |
| 18 | Freq Coarse | 0–31 |
| 19 | Freq Fine | 0–99 |
| 20 | Detune | 0–14 (7 = centre) |

Global parameters:

| Offset | Parameter | Range |
|---:|---|---|
| 126–129 | Pitch EG Rate 1–4 | 0–99 |
| 130–133 | Pitch EG Level 1–4 | 0–99 (50 = centre) |
| 134 | Algorithm | 0–31 (display 1–32) |
| 135 | Feedback | 0–7 |
| 136 | Oscillator Key Sync | 0–1 |
| 137 | LFO Speed | 0–99 |
| 138 | LFO Delay | 0–99 |
| 139 | LFO Pitch Mod Depth | 0–99 |
| 140 | LFO Amp Mod Depth | 0–99 |
| 141 | LFO Key Sync | 0–1 |
| 142 | LFO Wave | 0–5 (TRI, SAW↓, SAW↑, SQR, SIN, S&H) |
| 143 | Pitch Mod Sensitivity | 0–7 |
| 144 | Transpose | 0–48 (24 = C3) |
| 145–154 | Voice Name | 10 × ASCII 32–127 |
| *(155)* | *Operator on/off mask* | *Only via param change, not in dumps* |

Parameter number for a param-change message = the VCED offset (0–155): `gg = 0x00 | (p >> 7)`, `pp = p & 0x7F`.
Example: set ALG (134) to algorithm 5 (value 4) → `F0 43 10 01 06 04 F7`.

Operator frequency (ratio mode): `ratio = (coarse == 0 ? 0.5 : coarse) × (1 + fine/100)`.
Fixed mode: `f ≈ 10^((coarse mod 4) + fine/100)` Hz (decades starting at 1 / 10 / 100 / 1000 Hz).

### 6.3 VMEM: packed voice, 128 bytes (× 32 = 4,096)

Per operator (OP6 first), **17 bytes**:

| Byte | Content |
|---:|---|
| 0–3 | EG R1–R4 |
| 4–7 | EG L1–L4 |
| 8 | KLS Break Point |
| 9 | KLS Left Depth |
| 10 | KLS Right Depth |
| 11 | `0 0 0 0 RC1 RC0 LC1 LC0` (right curve ≪ 2 \| left curve) |
| 12 | `0 DT3 DT2 DT1 DT0 RS2 RS1 RS0` (detune ≪ 3 \| rate scaling) |
| 13 | `0 0 0 KVS2 KVS1 KVS0 AMS1 AMS0` (KVS ≪ 2 \| AMS) |
| 14 | Output Level |
| 15 | `0 0 FC4 FC3 FC2 FC1 FC0 M` (coarse ≪ 1 \| osc mode) |
| 16 | Freq Fine |

Global bytes:

| Byte | Content |
|---:|---|
| 102–105 | Pitch EG R1–R4 |
| 106–109 | Pitch EG L1–L4 |
| 110 | Algorithm (0–31) |
| 111 | `0 0 0 0 OKS FB2 FB1 FB0` (osc key sync ≪ 3 \| feedback) |
| 112 | LFO Speed |
| 113 | LFO Delay |
| 114 | LFO PMD |
| 115 | LFO AMD |
| 116 | `0 PMS2 PMS1 PMS0 W2 W1 W0 SYNC` (PMS ≪ 4 \| wave ≪ 1 \| LFO sync) |
| 117 | Transpose |
| 118–127 | Name (10 chars) |

Unpacking must **mask** every field (real-world `.syx` files often carry garbage in unused bits) and **clamp** to valid ranges before display or re-transmission.

### 6.4 Voice identity hash

To deduplicate thousands of patches, FMputer hashes the **126 + 19 sound-defining bytes** (VCED 0–144, i.e. everything except the name) with **FNV-1a 32-bit** after clamping. Same sound, different name ⇒ same hash. See [SOFTWARE_ARCHITECTURE.md §7](SOFTWARE_ARCHITECTURE.md#7-microsd-layout--file-formats).

---

## 7. SysEx: M-VAVE Native Messages (Read-Only Reference)

M-VAVE's own tools use manufacturer prefix **`00 32`** (community-reported). Documented here **only so FMputer can recognise and avoid them**. FMputer **never** sends firmware-update or factory-restore traffic.

| Purpose | Bytes | FMputer use |
|---|---|---|
| Identify query | `F0 00 32 45 00 00 00 40 7F F7` | 🔬 Optional, *read-only*: the MIDI Lab may send it to read the model/version string (`FM-1_0xx`) and auto-detect V15 vs V16. |
| Identify reply | `F0 00 32 45 58 01 00 00 23 4D 5A 44 …` (41 bytes, 7-bit packed) | Parse the version only. |
| Ack | `F0 00 32 01 08 00 00 00 00 7F 01 F7` | Log only. |
| **Enter upgrade mode** | `F0 22 24 35 7F F7` | ⛔ **Blocked.** The MIDI router has a hard filter that drops this sequence from every output. |
| Factory voice-block restore (`00 32 05…`, `00 32 09…`) | proprietary | ⛔ Never sent. |

---

## 8. BLE MIDI Transport Rules

### 8.1 GATT identifiers ✅ (MMA/AMEI BLE-MIDI 1.0)

| Item | UUID |
|---|---|
| MIDI Service | `03B80E5A-EDE8-4B33-A751-6CE34EC4C700` |
| MIDI I/O Characteristic | `7772E5DB-3868-4112-A1A9-F2669D106BF3` |
| Characteristic properties | Read, **Write Without Response**, **Notify** |

### 8.2 Central (Cardputer) connection sequence

1. **Scan** (active) for advertisements containing the MIDI service UUID. Both FM-1s typically advertise the **same name** 🔬, so **identify units by BLE address**, and let the user name them (`A` / `B`, colour) in `config.json`.
2. **Connect**, then immediately:
   * request **ATT MTU 247** (`NimBLEDevice::setMTU(247)` before connecting; the peer decides the final value). Payload per packet = `MTU − 3`. **Assume 20 bytes** until negotiated.
   * request **connection interval 7.5–15 ms** (`minInterval=6`, `maxInterval=12` in 1.25 ms units), latency 0, supervision timeout 2 s (`200` × 10 ms). With two FM-1s, use **11.25–15 ms** (`9–12`) to leave airtime for both links.
3. **Discover** service → characteristic, **subscribe** to notifications (incoming notes from FM-1 keys).
4. Perform a dummy **read** of the characteristic (spec: centrals should read once after connecting; some peripherals require it).
5. Mark device `READY`, push its shadow state if the user enabled *restore on connect*.

NimBLE-Arduino defaults allow **3 simultaneous connections** on ESP32 (configurable via `CONFIG_BT_NIMBLE_MAX_CONNECTIONS`). Two FM-1s fit inside the default.

### 8.3 Packet format ✅

```text
packet   := header ( timestamp midi-message )+
header   := 1 0 t12 t11 t10 t9 t8 t7        (bit7=1, bit6=0, 6 MSBs of 13-bit ms timestamp)
timestamp:= 1 t6 t5 t4 t3 t2 t1 t0          (7 LSBs of the timestamp)
```

* A **timestamp byte precedes every status byte**. Running status is allowed within a packet (data bytes without a new timestamp/status).
* Timestamp = `millis() & 0x1FFF`. FMputer sends the *current* time. We do not rely on the FM-1 honouring timestamps for scheduling 🔬.
* Real-time bytes (`F8`, `FA`, `FC`) get their own timestamp and may be inserted anywhere, **including inside a SysEx**.

### 8.4 SysEx over BLE (chunking without dropping bytes)

```text
first packet:   header  ts  F0  d d d … (fill to MTU−3)
middle packets: header  d d d d …                (NO timestamp: continuation)
last packet:    header  d d … ts F7              (timestamp byte right before F7)
```

Rules for FMputer's `BleMidiTx`:

1. Chunk to `payload = MTU − 3` bytes per write, accounting for header/timestamp bytes.
2. Use **Write Without Response**. NimBLE returns failure when controller buffers are full (`BLE_HS_ENOMEM`). **Retry with backoff (1–5 ms)**, never drop.
3. **Pace** large dumps: at most **4 packets per connection event** per link, and insert a **10 ms gap every 256 bytes** 🟡 (conservative; tune with the probe). A 4,104-byte bank ≈ 210 packets at 20 B, or 18 packets at 244 B.
4. While a SysEx is streaming to a device, **queue (do not interleave)** channel messages to that device, *except* clock bytes, which are legal mid-SysEx.
5. After the last packet, hold that device's SysEx lock for **≥ 50 ms** 🟡 before the next SysEx (gives the synth time to commit).
6. **Receiver side** (`BleMidiRx`): reassemble SysEx across notifications until `F7` into a bounded buffer (**5 KB** to cover a full bank). Abort and log on overflow or a new status byte that is not real-time.

### 8.5 Latency & jitter expectations

* BLE delivers on connection events: worst-case added jitter ≈ one connection interval (7.5–15 ms). This is fine for notes and CCs, and borderline for tight MIDI clock.
* For **clock-synced playback on two units**, prefer having each FM-1 run its own arp/sequencer **synced to FMputer's clock**. Alternatively, FMputer sends notes and accepts the jitter, or uses USB (sub-ms).

---

## 9. USB-C MIDI Host Transport Rules

### 9.1 Wiring options (zero-solder)

| Setup | Hardware | Power |
|---|---|---|
| 1 × FM-1, direct | USB-C (male) ↔ USB-C (male) **OTG-capable** data cable | Depends on Cardputer VBUS output 🔬. If the FM-1 does not enumerate, use the hub option. |
| 1–2 × FM-1, hub | **Powered** USB-C OTG hub with PD input (charger plugged into the hub) | Hub supplies VBUS to both FM-1s *and* can charge the Cardputer |

### 9.2 Class & descriptors ✅ (USB MIDI 1.0)

* FM-1 enumerates as **USB Audio Class / MIDI Streaming** (class-compliant on Windows, macOS, iOS, Android, Linux). Expect an Audio Control interface (and possibly audio streaming: the FM-1 also does USB audio) plus a **MIDI Streaming interface** with bulk IN/OUT endpoints (64-byte max packet at Full Speed).
* Data travels in **4-byte USB-MIDI Event Packets**: `[cable<<4 | CIN] [b0] [b1] [b2]`.

| CIN | Meaning | Bytes used |
|---:|---|---|
| `0x4` | SysEx start / continue | 3 |
| `0x5` | SysEx ends with 1 byte (or single-byte system common) | 1 |
| `0x6` | SysEx ends with 2 bytes | 2 |
| `0x7` | SysEx ends with 3 bytes | 3 |
| `0x8`–`0xE` | Note Off, Note On, Poly AT, CC, PC, Ch AT, Pitch Bend | 3/2 |
| `0xF` | Single byte (real-time, e.g. `F8`) | 1 |

A 4,104-byte bank = 1,368 event packets ≈ 86 bulk transfers of 64 B. Well under 100 ms at Full Speed.

### 9.3 Coexistence with BLE

* ESP32-S3 **USB-OTG and the BLE radio are separate peripherals**, and ESP-IDF supports running them together. However, the `ESP32_Host_MIDI` README states that on S2/S3 its USB Host mode and radios should not run at the same time. Treat this as a **library-level limitation**.
* **FMputer policy:** the transport is chosen at boot (**BLE mode** or **USB mode**, stored in `config.json`). Concurrent "USB + BLE bridge" mode is a **stretch goal**, built on a thin custom ESP-IDF `usb_host` MIDI class driver and validated on hardware 🔬.
* USB host mode takes over the USB port, so **no serial logs** while it runs. FMputer writes logs to `/fmputer/logs/` on microSD.

---

## 10. Alternative FM-1 Firmwares & the Flash-Chip Caveat

The FM-1 has a thriving custom-firmware scene. It is impressive, but **FMputer deliberately targets stock V16** so that users get advanced features with **zero risk to the synth**.

| Firmware | Author / license | What it is | FMputer compatibility |
|---|---|---|---|
| **Official V16** | M-VAVE | 8-part multitimbral, 20 voices, CC 70–93 FX | ✅ **Primary target** |
| Official V15 | M-VAVE | Single-timbral, FX on CC 0–23 | 🟡 Supported via `fxCcBase = 0`; no multi-part features |
| **FM1 Open** | M-VAVE, GPL-3.0 app code + closed engine libs | Official open SDK (8 tracks, 8 sample slots); base for GLIDER, GLITCH, ARPHONY, etc. | 🔬 MIDI map differs; not targeted |
| **Loom FM-1** | Co-oscillator, GPL-3.0 (Felucca platform) | 5-track synth/sampler/groovebox | ❌ Different MIDI model |
| **LOOM-8** | Charles Vestal, GPL-3.0 | OP-XY-style 8-track groovebox | ❌ |
| **TRIBE** | apiel, GPL-3.0 (Felucca/X0X fork) | 10-track, 25-engine groovebox (beta) | ❌ |
| **AMB-1** | Charles Vestal, GPL-3.0 | Generative ambient synth | ❌ |
| **CTL-1** | Charles Vestal, GPL-3.0 | Turns the FM-1 into a MIDI controller | ➕ Could *drive* FMputer as a controller over USB/TRS; not targeted |

### ⚠️ Flash-chip caveat

* Original units use a **Puya P25Q80H** flash (JEDEC `0x856014`). **Newer units** (community reports point to units **sold from autumn 2026**) ship a **UC25HQ80** (JEDEC `0xB36014`).
* Some custom firmwares are **incompatible** with the newer chip: they fail to save settings or refuse further updates, and there is at least one unconfirmed report of an apparently **bricked** unit. Recovery may need ROM-boot tricks or an RP2040 rescue dongle, which goes beyond our zero-soldering promise.
* **FMputer's stance:** nothing in this project requires flashing the FM-1. Every feature (librarian, editor, multi-part workstation, FX automation, 40-voice dual-unit polyphony) is delivered **from the outside, over standard MIDI, on stock V16**. The MIDI router also hard-blocks M-VAVE's upgrade-mode SysEx so a bug can never put a synth into update mode.

---

## 11. Open Questions (Probe Checklist)

The *MIDI Lab* ([idea 07](../ideas/07-midi-lab-router-probe.md)) ships a guided probe that answers these on real hardware and writes `/fmputer/probe/<unit>-<date>.json`. **Milestone 0 is not done until every row has an answer.**

| # | Question | Why it matters | Blocks |
|---|---|---|---|
| P1 | Does the FM-1 accept a 4,104-byte VMEM bank over **BLE**? At what pacing? | Wireless librarian | 01 |
| P2 | Does it accept a 163-byte **single voice** over BLE / USB, and where does it land (edit buffer vs slot; which part)? | Audition without overwriting | 01, 03 |
| P3 | Param change is officially supported: confirm it over **BLE** and USB, check all 156 params, measure latency and safe message rate | Real-time editor | 03 |
| P4 | Is the SysEx device nibble `n` checked? | Robustness | 01 |
| P5 | V16 FX CC 70–93: confirm per-parameter mapping and ceilings; measure cutoff curve | FX rack | 04 |
| P6 | Selectable range of **Effect Ch**; per-Voice default channels on V16; do notes 0–26 on Effect Ch also sound? | Setup wizard | 02, 04 |
| P7 | CC 7: master or per-part on V16? CC 10 pan per part? | Mixer | 02 |
| P8 | Program Change: per-part on V16? | Scenes | 02 |
| P9 | CC 120/123 behaviour | Panic | all |
| P10 | Negotiated **MTU** and accepted connection interval of an FM-1 | BLE tuning | all |
| P11 | Do two FM-1s advertise identical names? | Pairing UX | 02, 05 |
| P12 | Cardputer-Adv **VBUS** in host mode; FM-1 enumeration on a direct cable | USB guidance | 07 |
| P13 | Note-burst "pause" threshold (how many simultaneous note-ons) | Strum floor default | 05, 06 |
| P14 | Clock jitter over BLE vs USB, as heard by the FM-1 arp | Sync guidance | 02, 06 |
| P15 | Does V16 **Bank Export** arrive over BLE as well as USB? | Real backups | 01 |

---

## 12. Sources

* M5Stack: [Cardputer-Adv product documentation](https://docs.m5stack.com/en/core/Cardputer-Adv) · [M5Cardputer library](https://github.com/m5stack/M5Cardputer)
* M-VAVE: [Downloads (V16, 2026-10-21)](https://www.m-vave.com/download) · [Official firmware update summary (forum)](https://forum.m-vave.com/topic/23) · [FM1 Open SDK](https://github.com/m-vave/fm1_open)
* Press: [Piano & Synth: V16 multitimbral update](https://pianoandsynth.com/m-vave-fm-1-official-firmware-updated-v16-multitimbral-greater-polyphony-more/) · [Synth Anatomy: V16 coverage](https://synthanatomy.com/2026/10/m-vave-fm-1-a-budget-friendly-dx-7-style-desktop-fm-polysynth.html)
* M-VAVE official docs (linked from the downloads page): [V16 release notes](https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/releaseNote/firmware/FM-1.txt) · ["FM-1 MIDI EN" control sheet (.docx)](https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/releaseNote/firmware/FM-1%20MIDI%20EN.docx)
* Community: [FM-1 MIDI Guide (CC 0–23 map, ceilings, channels, SysEx)](https://m-vave-fm1-midi-guide.up.railway.app/) · [The Synth Source FM-1 MIDI guide](https://thesynthsource.com/fm-1-midi-guide/) · [fm1-custom-fw resource hub (firmware catalog, flash-chip notes, RE docs)](https://github.com/aroum/fm1-custom-fw) · [FM-1 factory presets & SysEx protocol notes](https://github.com/KingParamount/fm1-factory-presets) · [awesome-fm-1](https://github.com/cicloid/awesome-fm-1)
* BLE: [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) · [Espressif BLE-MIDI profile notes](https://docs.espressif.com/projects/esp-iot-solution/en/latest/bluetooth/ble_midi.html) · [ESP-IDF multi-connection guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/ble/ble-multiconnection-guide.html)
* USB: [ESP32_Host_MIDI](https://github.com/sauloverissimo/ESP32_Host_MIDI) · [ESP-IDF USB Host docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/usb_host.html)
* DX7 data formats: Yamaha DX7 Owner's Manual SysEx appendix (VCED/VMEM). Widely mirrored, e.g. in the Dexed project documentation.
