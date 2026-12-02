# Software Architecture

> How FMputer is put together on the Cardputer-Adv. This covers the shared core that every
> app in the suite uses (transports, MIDI engine, storage, UI) and the rules that keep
> timing tight on a 512 KB, PSRAM-less ESP32-S3.
>
> Read [HARDWARE_AND_MIDI_SPEC.md](HARDWARE_AND_MIDI_SPEC.md) first for the hardware facts and protocols referenced here.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [System Overview](#2-system-overview)
3. [Dual-Core FreeRTOS Task Map](#3-dual-core-freertos-task-map)
4. [Inter-Task Messaging](#4-inter-task-messaging)
5. [Shadow State & the Source-of-Truth Rule](#5-shadow-state--the-source-of-truth-rule)
6. [Transport Layer](#6-transport-layer)
7. [microSD Layout & File Formats](#7-microsd-layout--file-formats)
8. [Timing Engine (Clock & Sequencer)](#8-timing-engine-clock--sequencer)
9. [UI Framework & Patterns](#9-ui-framework--patterns)
10. [App Model: One Firmware, Many Tools](#10-app-model-one-firmware-many-tools)
11. [Source Tree Layout (Planned)](#11-source-tree-layout-planned)
12. [Error Handling, Logging & Power](#12-error-handling-logging--power)
13. [Testing Strategy](#13-testing-strategy)

---

## 1. Design Goals

| # | Goal | Consequence |
|---|---|---|
| G1 | **Zero soldering, stock FM-1 V16** | Only BLE MIDI and USB MIDI. Everything else is software. |
| G2 | **Timing never waits on the UI or SD** | MIDI engine on its own core with the highest app priority. UI and SD I/O never block it. |
| G3 | **Cardputer is the source of truth** | The FM-1 transmits almost nothing back, so FMputer keeps a shadow of everything it sets. |
| G4 | **One firmware, a suite of tools** | Shared core plus an app launcher. Each idea in [`ideas/`](../ideas/INDEX.md) is an *app*. |
| G5 | **Human-readable data on microSD** | JSON for songs, scenes and config; `.syx` stays `.syx`. Users can back up and diff their work on a PC. |
| G6 | **Fit in 512 KB SRAM** | Static allocation for hot paths. No heap churn in the MIDI path. Paged indexes. Partial-screen sprites. |
| G7 | **Never endanger the synth** | Router-level firewall drops M-VAVE upgrade/restore SysEx. Destructive writes (bank loads) are confirmed and backed up. |

---

## 2. System Overview

```text
                        ┌──────────────────────────── Cardputer-Adv (ESP32-S3) ────────────────────────────┐
                        │                                                                                  │
  56-key keyboard ──I²C─┤► InputTask ──KeyEvent──►  ┌────────────┐   UiCommand    ┌──────────────────────┐ │
  (TCA8418, INT G11)    │                           │  UI Task   │ ─────────────► │   MIDI Engine Task   │ │
                        │                           │ (app logic │ ◄───────────── │  (Core 1, prio 20)   │ │
  BMI270 IMU ──────I²C──┤► SensorTask ─MotionEvt──► │  + render) │  EngineEvent   │  • router + firewall │ │
                        │                           └─────┬──────┘                │  • sequencer/arp/LFO │ │
  ST7789 240×135 ◄─SPI──┤◄──────── M5GFX sprites ─────────┘                       │  • voice allocator   │ │
                        │                                 ▲                       │  • shadow state      │ │
  microSD ◄──────SPI────┤◄──► StorageTask ◄─ StorageReq ──┘                       └───┬──────────────▲───┘ │
                        │      (Core 0, prio 5)                           TxPacket    │              │     │
                        │                                                 queues      ▼    RxPacket  │     │
                        │                          ┌─────────────────── Transport Layer ───────────────┐   │
                        │                          │  BleCentralManager (NimBLE host, Core 0)          │   │
                        │                          │    ├─ Link A ── FM-1 "A"                          │   │
                        │                          │    └─ Link B ── FM-1 "B"                          │   │
                        │                          │  UsbHostMidi (ESP-IDF usb_host, Core 0)  [USB mode]│   │
                        │                          └────────────────────────────────────────────────────┘   │
  ES8311 codec ◄──I²S───┤◄── AudioTask (optional: metronome / audition engine, idea 08)                    │
                        └──────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Dual-Core FreeRTOS Task Map

ESP32-S3 has two cores: **PRO_CPU (Core 0)** and **APP_CPU (Core 1)**. By default arduino-esp32 runs `loop()` on Core 1 and the NimBLE host on Core 0. FMputer **does not use `loop()`** for work: `setup()` creates the tasks below, and `loop()` just calls `vTaskDelete(NULL)`.

| Task | Core | Priority | Stack | Period / trigger | Responsibility |
|---|:-:|:-:|:-:|---|---|
| **MidiEngine** | **1** | **20** | 6 KB | Tick notification (1 kHz) + queue wake | Router, firewall, sequencer, arp, LFOs, voice allocator, shadow state, TX scheduling |
| **ClockISR → notify** | 1 | ISR | — | `gptimer` alarm at 1 ms (or per-tick when a song runs) | Gives MidiEngine a jitter-free time base via `vTaskNotifyGiveFromISR` |
| **NimBLE host** | 0 | 21 (lib default) | lib | Event-driven | GAP/GATT, connection events. Callbacks only **enqueue**. |
| **BleTx** | 0 | 18 | 4 KB | `TxPacket` queue wake | Packs BLE-MIDI packets, MTU chunking, retry/backoff, SysEx pacing per link |
| **UsbHost** *(USB mode)* | 0 | 18 | 4 KB | `usb_host_lib_handle_events` loop | Enumeration, MIDI class driver, bulk IN/OUT |
| **Input** | 0 | 10 | 3 KB | TCA8418 INT (GPIO11) → semaphore | Drains the key FIFO, emits `KeyEvent{code, pressed, t_us}` |
| **Sensor** | 0 | 8 | 3 KB | 100 Hz | BMI270 read, low-pass filter, emits `MotionEvent` (only when the active app subscribes) |
| **UI** | 0 | 6 | 8 KB | 30 fps frame budget (33 ms) | Active app's `onKey/onEvent/render`, partial redraws |
| **Storage** | 0 | 5 | 6 KB | `StorageReq` queue | All microSD I/O: index scans, file read/write, autosave. **Only task allowed to touch `SD`.** |
| **Audio** *(optional)* | 1 | 15 | 4 KB | I²S DMA callback | Metronome click; idea 08 audition engine |

**Why this split works:**

* Everything on **Core 1** is deterministic and allocation-free. MidiEngine wakes every 1 ms (or exactly on the next scheduled event) and never touches SPI, SD or the display.
* **Core 0** hosts all the bursty, blocking things (radio, SD, rendering, I²C). If an SD write stalls for 80 ms, the sequencer is unaffected. MidiEngine's output queues are sized to absorb it (see §4).
* The SPI buses are separate: the LCD uses the dedicated LCD pins (35/36/37) on one SPI host, and the SD card uses 40/14/39 on another. **No shared-bus mutex** is needed between UI and Storage.
* The I²C bus is shared by TCA8418, BMI270 and ES8311. One `i2cMutex` guards it. It is only taken on Core 0 (Input, Sensor, codec setup).

**Watchdog:** Task WDT on all Core 0 tasks. MidiEngine feeds its own software watchdog: if a tick is missed by more than 5 ms, an `EngineEvent::Overrun` is raised and counted in the status bar (debug builds).

---

## 4. Inter-Task Messaging

All queues are created once at boot with **static storage** (`xQueueCreateStatic`). No `new` in the MIDI path.

| Queue | Producer → Consumer | Item | Depth | Overflow policy |
|---|---|---|:-:|---|
| `qUiCmd` | UI → MidiEngine | `UiCommand` (24 B: type + params) | 64 | UI retries next frame; never blocks |
| `qEngineEvt` | MidiEngine → UI | `EngineEvent` (16 B) | 64 | Drop oldest *visual-only* events (meters) |
| `qTx[dev]` | MidiEngine → BleTx/UsbHost | `TxPacket` (up to 3 B msg + flags + deadline) | 256 per device | Never drop note-offs; coalesce CCs to the same controller (last value wins) |
| `qSysExTx[dev]` | MidiEngine/Storage → BleTx | Pointer to a pool block (5 KB pool × 2) | 2 | Caller waits for the pool (only in UI-initiated flows) |
| `qRx` | Transports → MidiEngine | `RxPacket` (msg + source device + t_us) | 128 | Drop real-time duplicates first |
| `qStorageReq` | UI/Engine → Storage | `StorageReq` (op + path id + callback token) | 16 | Caller shows "busy" |
| `qKey` | Input → UI | `KeyEvent` | 32 | Drop oldest |

**CC coalescing** is the key trick for BLE bandwidth: if an LFO produces CC 72 = 40, 41, 42 before BleTx drains the queue, only `42` is sent. Notes, program changes and SysEx are never coalesced.

```c
struct TxPacket {
    uint8_t  len;          // 1..3
    uint8_t  msg[3];
    uint8_t  flags;        // TX_COALESCE_CC | TX_REALTIME | TX_NOTE_OFF
    uint32_t due_us;       // 0 = ASAP; scheduled sends for look-ahead sequencing
};
```

---

## 5. Shadow State & the Source-of-Truth Rule

The FM-1 transmits only its own key presses (channel 1). It **never reports** preset, part settings or FX values. So:

> **Rule:** every parameter FMputer sends is first written to a **shadow model**. Every UI reads from the shadow. The shadow is persisted (scenes/songs) and can be **re-pushed** to a unit at any time.

```c
struct FxShadow   { uint8_t v[24]; uint32_t dirty; };            // CC70..93 values, per unit
struct PartShadow { uint8_t ch, program, volume, pan, expression;
                    int8_t  bendUp, bendDn; bool sustain; };
struct UnitShadow {
    char        alias[8];          // "A", "B", user-editable
    uint8_t     bleAddr[6];
    uint8_t     fxChannel;         // Effect Ch (1-16)
    uint8_t     fxCcBase;          // 70 on V16, 0 on <= V15
    FxShadow    fx;
    PartShadow  part[8];
    uint8_t     activeVoice[155];  // last single voice sent (VCED), if any
    uint32_t    voiceHash;
    bool        voiceKnown;        // false after the user touches the FM-1 panel
};
```

* **"Unknown" is a valid state.** If the user turns a knob on the FM-1 itself, FMputer cannot know. UIs show values as **"≈ last sent"** (dimmed) after a configurable idle time, and offer **Push** (re-send all) or **Adopt** (treat the shadow as stale).
* **Restore on connect** (optional, per unit): when a link (re)connects, MidiEngine replays the unit's shadow (FX, part volumes and programs), rate-limited.

---

## 6. Transport Layer

### 6.1 Device registry

Every MIDI endpoint is a `Device` with a stable index `0..3`:

| Index | Typical binding |
|:-:|---|
| 0 | FM-1 **A** (BLE link or USB port 1) |
| 1 | FM-1 **B** (BLE link or USB port 2) |
| 2 | Internal (idea 08 audition engine) |
| 3 | Virtual "keyboard" source (Cardputer keys) |

Apps address **logical destinations** (`Unit A part 3`, `Both units, FX`) and the router resolves them to `(device, channel)` pairs. This is what makes "16 parts across two units" a single concept for every app.

### 6.2 BLE Central Manager (NimBLE-Arduino 2.x)

State machine per link:

```text
 IDLE ──scan()──► SCANNING ──adv w/ MIDI UUID & known addr──► CONNECTING
   ▲                  │                                            │ onConnect
   │             timeout/none                                       ▼
   │                  ▼                                       DISCOVERING ── svc/char not found ──► ERROR
   │               IDLE                                            │ subscribe(notify) + read once
   │                                                               ▼
   └──── user forget ◄── LOST ◄── onDisconnect(reason) ◄──── READY ◄── MTU/params negotiated
                           │ auto-reconnect: backoff 0.5 s, 1 s, 2 s … max 10 s
                           └──────────────────────────────────────────────► CONNECTING
```

Implementation notes:

* `NimBLEDevice::init("FMputer")`, `NimBLEDevice::setMTU(247)`, `setPower(ESP_PWR_LVL_P9)` (or the 2.x equivalent).
* **One `NimBLEClient` per FM-1**, created with `NimBLEDevice::createClient(addr)`, kept for the session (never deleted inside callbacks).
* Connection params: single unit `6–12` (7.5–15 ms); two units `9–12` (11.25–15 ms); latency 0; timeout `200`.
* Scanning for a second unit while the first is connected is supported, but **pause scanning during SysEx transfers** to keep airtime free.
* **Pairing UI:** list discovered MIDI peripherals with RSSI. The user presses `A` or `B` to bind one. Bindings are persisted in `config.json`, so on boot FMputer connects to known addresses directly (no name matching).
* All NimBLE callbacks run on the host task (Core 0). They **only** copy data into `qRx` or post state changes, which keeps them short.

### 6.3 BLE-MIDI framing (BleTx / BleRx)

* **TX:** drains `qTx[dev]` every connection event window (wake on queue, or every 2 ms). It packs as many messages as fit into one `MTU−3` packet with running status and timestamps, then writes without response. On `ENOMEM` it backs off 1 ms and retries. SysEx is chunked per [spec §8.4](HARDWARE_AND_MIDI_SPEC.md#84-sysex-over-ble-chunking-without-dropping-bytes).
* **RX:** a parser state machine (header → timestamp → status/data, SysEx continuation) emits `RxPacket`s. SysEx is reassembled into a 5 KB pool block.

### 6.4 USB Host MIDI (USB mode)

* ESP-IDF `usb_host` library: install the host lib and register a client. On a new device, claim the **MIDI Streaming** interface (class `0x01`, subclass `0x03`) and open bulk IN/OUT endpoints.
* Behind a powered hub, each FM-1 is a separate device address and maps to registry index 0/1 by enumeration order. The user can swap them in Settings.
* Event packets ↔ bytes conversion per [spec §9.2](HARDWARE_AND_MIDI_SPEC.md#92-class--descriptors--usb-midi-10).
* `ESP32_Host_MIDI` can be used for a fast start (it already handles enumeration and parsing). The planned custom driver exists to allow concurrent BLE and multiple devices.

### 6.5 Router & firewall

```text
 sources: [Keys] [Seq/Arp] [LFO] [FM-1 A keys] [FM-1 B keys] [USB keyboard*]
            │       │        │        │              │
            ▼       ▼        ▼        ▼              ▼
        ┌─────────────────── Route table (per app) ───────────────────┐
        │  filter (type/channel/key-range) → transform (transpose,    │
        │  rechannel, velocity curve, CC rescale) → destinations      │
        └──────────────────────────┬──────────────────────────────────┘
                                   ▼
                         Firewall (always on)
          • drop F0 22 24 35 7F F7 (upgrade mode) and 00 32 05/09 restore traffic
          • clamp FX CC values to their ceilings (spec §5.2)
          • rate-limit per device (CC ≤ 200/s, SysEx locked per §8.4)
                                   ▼
                           qTx[device] queues
```

\* USB keyboard as a source is only possible in USB mode via a hub.

---

## 7. microSD Layout & File Formats

FAT32, 8.3-safe names *not* required (long file names are enabled). Root folder `/fmputer/`:

```text
/fmputer/
├── config.json                 # devices, transport mode, UI prefs, key repeat, theme
├── patches/                    # USER'S .syx LIBRARY. Any depth of subfolders; drop files in from a PC.
│   ├── factory-backup/         # auto-created backups before any bank write
│   └── bred/                   # offspring saved from the Breeder (idea 01)
├── index/
│   ├── voices.idx              # binary voice index (rebuilt on demand), see 7.2
│   ├── files.idx               # file table: id → path, size, mtime
│   └── tags.json               # user tags & favourites keyed by voice hash
├── scenes/   *.fmscene.json    # one full dual-unit state snapshot (idea 02, 04)
├── songs/    *.fmsong.json     # arrangement: patterns + scene changes + tempo map (idea 02)
├── patterns/ *.fmpat.json      # step / euclid / chord patterns (ideas 02, 06)
├── fx/       *.fmfx.json       # FX rack presets and macro scenes (idea 04)
├── maps/     *.fmmap.json      # split/layer & routing maps (ideas 02, 05)
├── probe/    *.json            # MIDI Lab probe reports (idea 07)
├── captures/ *.syx | *.mid     # captured SysEx & MIDI logs (idea 07)
└── logs/     fmputer.log       # rotating log (USB mode has no serial console)
```

### 7.1 `config.json` (example)

```json
{
  "version": 1,
  "transport": "ble",
  "units": [
    { "alias": "A", "color": "#B48CFF", "ble": "AA:BB:CC:DD:EE:01", "fxChannel": 16, "fxCcBase": 70, "firmware": "V16", "restoreOnConnect": true },
    { "alias": "B", "color": "#5EE6C8", "ble": "AA:BB:CC:DD:EE:02", "fxChannel": 16, "fxCcBase": 70, "firmware": "V16", "restoreOnConnect": false }
  ],
  "ui": { "brightness": 160, "keyRepeatMs": [350, 60], "theme": "dark" },
  "midi": { "strumFloorMs": 1, "blePacing": { "packetsPerEvent": 4, "gapEvery": 256, "gapMs": 10 } }
}
```

### 7.2 Voice index (`voices.idx`), binary, little-endian

Header (16 B): `magic "FMVX"`, `u16 version`, `u16 recSize (=32)`, `u32 count`, `u32 filesCrc`.

Record (32 B, fixed size, so the file can be seeked and paged):

| Off | Size | Field |
|---:|---:|---|
| 0 | 4 | `hash` FNV-1a of VCED 0–144 (sound identity) |
| 4 | 2 | `fileId` (→ `files.idx`) |
| 6 | 1 | `slot` 0–31 (or 0xFF for a single-voice file) |
| 7 | 1 | `alg` 0–31 |
| 8 | 10 | `name` (ASCII, space-padded) |
| 18 | 1 | `flags` (dup, favourite, bred, factory) |
| 19 | 1 | `feedback` + `lfoWave` packed |
| 20 | 4 | `tagBits` (32 quick tags; full tags in `tags.json`) |
| 24 | 4 | `featureVec` 4 × u8: brightness, attack, decay, modulation (for "similar sounds") |
| 28 | 4 | reserved |

10,000 voices ⇒ 320 KB on SD, **zero RAM** beyond one 4 KB page buffer. Name search streams pages and matches prefix/substring in a tight loop (~10k records in < 150 ms from SD, estimated 🟡).

### 7.3 Scene / Song JSON (abridged)

```json
{
  "type": "fmscene", "version": 1, "name": "Verse",
  "units": {
    "A": { "fx": [127,0,80,2, 127,1,60,30, 0,40,50,20, 0,0,0,0, 127,30,40,25, 0,0,0,0],
           "parts": [ { "ch": 1, "program": 12, "vol": 100, "pan": 64 } ] },
    "B": { "fx": [ ... ], "parts": [ ... ] }
  },
  "routing": "maps/split-bass-lead.fmmap.json"
}
```

```json
{
  "type": "fmsong", "version": 1, "name": "Night Drive", "bpm": 112, "ppqn": 96,
  "patterns": ["patterns/bass-a.fmpat.json", "patterns/arp-b.fmpat.json"],
  "arrangement": [
    { "bars": 8,  "scene": "scenes/intro.fmscene.json", "lanes": { "A1": 0, "B2": 1 } },
    { "bars": 16, "scene": "scenes/verse.fmscene.json", "lanes": { "A1": 0, "B2": 1, "B3": null } }
  ]
}
```

All JSON files carry `"type"` and `"version"` for forward-compatible migrations. Writes are **atomic**: write `name.tmp`, `fsync`, then rename over the original.

---

## 8. Timing Engine (Clock & Sequencer)

* **Time base:** `gptimer` at 1 MHz resolution; alarm every 1 ms → ISR notifies MidiEngine. MidiEngine keeps a 64-bit `now_us` from `esp_timer_get_time()` and processes everything due.
* **Internal resolution:** 96 PPQN. MIDI clock out = every 4th tick (24 PPQN).
* **Tempo changes** are applied on tick boundaries with fractional accumulation (no drift): `tick_us = 60e6 / (bpm × 96)` kept as a Q16.16 fixed-point accumulator.
* **Look-ahead:** events are generated up to 5 ms ahead and stamped with `due_us`. BleTx sends them as soon as the queue drains, because BLE adds its own latency (we do not rely on the FM-1 honouring BLE timestamps). In USB mode, BleTx's counterpart sends exactly at `due_us`.
* **Per-device latency offset** (ms, user-tunable in Settings, measured with the MIDI Lab): delays the faster transport so two FM-1s on different links (e.g. one BLE, one USB, or two BLE links with different intervals) sound tight together.
* **Swing:** applied as a per-step `due_us` offset, never by changing tick rate.
* **Clock out modes:** `off` · `to A` · `to B` · `to both`. Start/Stop always accompany clock. Song Position is never sent (the FM-1 discards it).

---

## 9. UI Framework & Patterns

### 9.1 Screen grid

240 × 135 px. Standard layout used by every app:

```text
┌──────────────────────────────────────────────┐  y=0
│ A● B○  BLE  ♩112  ▶  APPNAME        ▮▮▮▯ 87% │  status bar, 12 px
├──────────────────────────────────────────────┤  y=12
│                                              │
│               app canvas                     │  240 × 108 px
│          (sprite, partial redraw)            │
│                                              │
├──────────────────────────────────────────────┤  y=120
│ ⏎ Load  ␣ Audition  / Search  ⌫ Back  ? Help │  key-hint bar, 15 px
└──────────────────────────────────────────────┘  y=135
```

* **Status bar:** link dots per unit (filled = READY, hollow = scanning, red = lost), transport, tempo, play state, app name, battery.
* **Key-hint bar:** context-sensitive, always truthful. `?` toggles a full-screen key map for the current screen.
* Font: M5GFX built-in 6×8 (status/hints) and 8×16 (content). A 2× "big value" font for knob-like editing.

### 9.2 Rendering budget

* **No full-frame double buffer.** The app canvas is an M5GFX `LGFX_Sprite` of 240 × 108 in **8-bit palette** mode (26 KB), pushed with palette conversion. Status/hint bars are drawn directly and only when they change.
* Dirty-region tracking per widget. A slider move redraws only that slider (~2 ms).
* Target ≤ 15 ms render per frame at 30 fps, which leaves Core 0 headroom for BLE and SD.

### 9.3 Interaction conventions (all apps)

| Key | Meaning |
|---|---|
| `Fn + ; . , /` | Arrow navigation |
| `ENTER` | Confirm / open / load |
| `Fn + `` ` or `DEL` | Back |
| `TAB` / `Shift+TAB` | Next / previous panel |
| `/` | Search (where lists exist) |
| `SPACE` | Audition / play-stop (context) |
| `Ctrl + S` | Save |
| `Ctrl + Z` | Undo (editor, arranger: 32-step ring buffer) |
| `1`–`8` | Select part / slot / macro (context) |
| `Alt` held | Fine adjust (÷10 step) |
| `Shift` held | Coarse adjust (×10 step) or target **Unit B** in dual contexts |
| `Opt` held | "Both units" modifier |
| `Ctrl + P` | **Panic** (always available, every app) |
| `Fn + ENTER` (from any app) | Return to the launcher |

### 9.4 Widgets

`ListView` (paged, virtualised, backed by the index) · `Slider` (with ceiling-aware ticks) · `Knob2x` (big numeric) · `EnvGraph` (DX7 4-rate/4-level envelope) · `AlgoDiagram` (32 pre-rendered operator graphs as compact vector tables) · `StepGrid` (16/32/64 steps) · `Meter` · `Toast` · `ConfirmDialog` (destructive actions require typing `Y`).

---

## 10. App Model: One Firmware, Many Tools

```cpp
class App {
public:
    virtual const char* name() const = 0;
    virtual void onEnter(Core& core) {}
    virtual void onExit(Core& core) {}
    virtual void onKey(const KeyEvent& e) = 0;
    virtual void onEngineEvent(const EngineEvent& e) {}
    virtual void onMotion(const MotionEvent& e) {}     // only delivered if wantsMotion()
    virtual void render(Canvas& c, uint32_t dirty) = 0;
    virtual bool wantsMotion() const { return false; }
    virtual void routeTable(RouteTable& rt) {}         // app installs its MIDI routes
    virtual ~App() = default;
};
```

* The **launcher** lists the installed apps (ideas 01–08). Switching apps keeps the transports connected and the engine running (e.g. a song can keep playing while you browse patches), unless the app requests exclusive routing.
* **Shared services** available to every app via `Core&`: `devices`, `router`, `engine` (send/schedule), `storage` (async), `shadow`, `settings`, `toast()`.
* Apps are compiled in, not loaded dynamically. Feature flags in `platformio.ini` (`-DFMP_APP_LIBRARIAN=1` …) keep builds small during development.

---

## 11. Source Tree Layout (Planned)

```text
firmware/
├── platformio.ini
├── include/fmp_config.h
├── src/
│   ├── main.cpp                 # task creation only
│   ├── core/                    # Core, App base, launcher, settings
│   ├── engine/                  # MidiEngine, router, firewall, clock, sequencer, lfo, voice_alloc
│   ├── transport/               # ble_central, ble_midi_codec, usb_host_midi, device_registry
│   ├── storage/                 # sd_task, index, json_io, atomic_write
│   ├── dx7/                     # vced/vmem pack/unpack, checksum, hash, breed/mutate, algorithms table
│   ├── fm1/                     # V16 CC map, scaling, shadow model, probe routines
│   ├── ui/                      # canvas, widgets, fonts, theme
│   └── apps/                    # librarian/, editor/, workstation/, fxrack/, …
└── test/
    ├── test_dx7/                # native unit tests (pack/unpack round-trip, checksum, hash)
    ├── test_ble_codec/          # BLE-MIDI framing incl. SysEx chunking & interleaved real-time
    ├── test_scaling/            # CC ceilings, rescale formulas
    └── fixtures/                # small public-domain .syx test files
```

---

## 12. Error Handling, Logging & Power

* **Logging:** `FMP_LOG(level, tag, fmt…)` goes to a ring buffer in RAM (8 KB). Storage flushes it to `/fmputer/logs/fmputer.log` every 5 s (rotating at 256 KB), and to Serial when available. A hidden log viewer lives in the MIDI Lab app.
* **Link loss:** the UI shows a red unit dot and a toast. The engine keeps running, and notes for a lost unit are dropped *but note-offs are remembered*, so the unit receives all-notes-off on reconnect.
* **SD missing/corrupt:** the app runs in "no storage" mode (live tools work; save is disabled with a clear message).
* **Power:** display dims after 30 s idle, BLE stays connected. The battery gauge comes from ADC G10 (or M5Unified's `Power`). Wi-Fi is **off** unless an app needs it (none of the MVPs do).

---

## 13. Testing Strategy

| Layer | How |
|---|---|
| DX7 codec, BLE-MIDI codec, scaling, voice allocator, song model | **PlatformIO `native` env** unit tests (Unity), run in CI on every push |
| Transport timing | On-device test app that loops clock to an FM-1 and logs TX timestamps; MIDI Lab latency meter |
| FM-1 protocol facts | MIDI Lab probe ([idea 07](../ideas/07-midi-lab-router-probe.md)) writes JSON reports that are checked into `docs/probe-results/` (anonymised: no BLE addresses) |
| UI | Screenshot-on-keypress debug build (dumps the sprite to SD as BMP) for docs and regressions |
