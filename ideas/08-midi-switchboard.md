# Idea #8: MIDI Switchboard, a Router, Monitor & Clock Hub

> The Cardputer-Adv as a pocket MIDI hub. It bridges **BLE ↔ TRS ↔ USB**, routes and remaps channels, generates or follows clock, logs and decodes traffic, and measures latency. It's useful on its own, and it is where the shared **`lab-core`** library gets built and hardened for every other project.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#8** of 9: **28 / 40** |
| **Devices** | Cardputer-Adv + FM-1 A + FM-1 B (+ optional computer/DAW over USB) |
| **Scores** | Musical Impact 2 (×3) · Hardware Synergy 5 (×2) · Feasibility 4 (×2) · Build Time 4 |
| **Build order** | **2nd**: it builds the MIDI-2OUT board, dual BLE, clock and router that #1, #3 and #5 depend on |
| **Est. effort** | 6–9 evenings |

**Why it ranks #8 (but is built 2nd).** As an instrument it scores low: it makes no music itself. As infrastructure it has the best Hardware Synergy of any project. It uses every transport, both FM-1s, the screen as a monitor, and the keyboard for routing. Two features stand out on their own: **DAW → USB → Cardputer → TRS ×2** (one USB cable gives a computer two hardware-MIDI outputs to both FM-1s), and **FM-1 keys → BLE → TRS → the other FM-1** (one FM-1 plays the other with no computer).

---

## 2. Hardware Setup & Connections

| Port | Hardware | Direction |
|---|---|---|
| TRS A / TRS B | MIDI-2OUT board on EXT (G13 / G15) ([HW ref §4.3](../docs/hardware-reference.md#43-dual-independent-outputs-recommended-for-the-trio)) | Out |
| TRS IN (optional) | 6N138/H11L1 optocoupler input on Grove **G1** (UART RX), Type-A jack | In |
| BLE A / BLE B | NimBLE central, 2 links ([T3](../docs/connection-topologies.md#3-t3-dual-ble-central-wireless-trio)) | In + out |
| USB | **USB MIDI device** to a computer (TinyUSB, `ARDUINO_USB_MODE=0`) | In + out |

```
                 ┌───────────── Cardputer-Adv Switchboard ─────────────┐
  DAW ──USB────► │ USB-dev ─┐                                ┌─► TRS A │──► FM-1 A
                 │          ├──► ROUTER (matrix, remap, ───┼─► TRS B │──► FM-1 B
  FM-1 A ─BLE──► │ BLE A ───┤      filter, clock merge)      ├─► BLE A │
  FM-1 B ─BLE──► │ BLE B ───┤                                ├─► BLE B │
  Ext ──TRS IN─► │ G1 RX ───┘                                └─► USB   │──► DAW
                 └─────────────────────────────────────────────────────┘
```

Note: USB **device** mode (to a DAW) and USB **host** mode (to an FM-1, [T5](../docs/connection-topologies.md#5-t5-usb-host-librarian-duo)) can't run at the same time. Switchboard uses device mode.

---

## 3. Core Features & User Workflow

### 3.1 Routing matrix

Sources × destinations grid (5 × 5). Each cell holds a route with:
- Channel filter (16-bit mask) and channel remap (e.g. BLE A ch 1 → TRS B ch 3)
- Message-type filter: notes / CC / PC / PB / AT / SysEx / clock / start-stop
- Transpose, velocity curve, CC remap (by profile name: "Cutoff" A → "Cutoff" B)
- **One-transport-per-device guard**: warns if a route would send the same device the same message on both TRS and BLE ([T4 trap](../docs/connection-topologies.md#4-t4-hybrid-wired--wireless-recommended-trio))

Presets (`1–8`): e.g. **"DAW → both"**, **"A plays B"** (BLE A ch 1 → TRS B ch 1), **"A+B layered"** (BLE A → TRS A + TRS B), **"Monitor only"**.

### 3.2 Clock

| Mode | Behaviour |
|---|---|
| Internal | `gptimer` master, BPM/swing, sent to the selected outputs |
| Follow USB | DAW clock in → re-clocked out on TRS (PLL-smoothed tempo, with an option to pass through raw) |
| Follow TRS IN | Same, from external hardware |
| Tap | `Space` taps the tempo |

Start/Stop/Continue are forwarded. Note: the FM-1 treats Continue as Start.

### 3.3 Monitor & tools

| Tool | Description |
|---|---|
| **MONITOR** | Scrolling decoded log (`12:03.411 BLE-A  NoteOn ch1 C4 v96`), hex toggle, filter by port/type, pause, save to `/lab/logs/` |
| **LATENCY** | Ping test: sends a note to an FM-1 over BLE and measures connection-event timing. Shows per-link interval, round trip, jitter histogram. |
| **CC LEARN** | Move an input control → shows its CC → assign to a profile target |
| **PROFILE WIZARD** | Runs the [2-minute verification script](../docs/hardware-reference.md#85-two-minute-verification-script-run-once-per-firmware) step by step, asks "did the filter switch on? Y/N", and writes the profile JSON |
| **PANIC** | `G0`: All-notes-off + CC121/123 on all channels and all outputs |
| **LOAD METER** | Per-TRS-port bandwidth % (31 250 bps budget) |

### 3.4 Keys

| Key | Action |
|---|---|
| `Fn+1…5` | Screens: ROUTES, CLOCK, MONITOR, TOOLS, SETTINGS |
| arrows | Navigate the matrix / lists |
| `Enter` | Toggle or edit a route |
| `1–8` | Load a routing preset (`Ctrl+1–8` saves) |
| `Space` | Tap tempo (CLOCK) / pause (MONITOR) |
| `P` | Pair BLE (scan, assign A/B) |

---

## 4. Technical Architecture

### 4.1 `lab-core` modules (finalized here)

| Module | API sketch |
|---|---|
| `MidiMsg` | 4-byte POD `{port, status, d1, d2}` + a SysEx side-buffer handle |
| `transport_trs` | `trsSend(port, msg)`, `trsSendRealtime(port, byte)`, `trsSendSysex(port, buf, len, paceMs)` |
| `transport_ble` | `bleScan()`, `bleAssign(slot, addr)`, `bleSend(slot, msg)`, rx callback → router queue. BLE-MIDI timestamp parse/encode. |
| `transport_usb` | TinyUSB MIDI device: rx → router, `usbSend(msg)` |
| `router` | Matrix of `Route{srcMask, dst, chanMask, remap[16], typeMask, transpose, ccMap}`. Lock-free SPSC queues in and out. |
| `clock` | `clockStart/Stop`, `setBpm`, `followExternal(src)`, tick callbacks at 96 PPQN |
| `profiles` | `ccByName(dev, "Cutoff") → {cc, chan, max}` |

### 4.2 Data path & tasks

| Task | Core | Prio | Job |
|---|:--:|:--:|---|
| `router_task` | 1 | 21 | Pops input queues → applies routes → pushes output queues |
| `clock_task` | 1 | 22 | Tick generation / external follow |
| `trs_out_task` | 1 | 20 | Drains TRS queues, real-time byte injection, SysEx pacing |
| `trs_in` (UART event) | 1 | 19 | Running-status parser |
| NimBLE + `ble_tx_task` | 0 | lib / 12 | Coalesced writes per link |
| TinyUSB task | 0 | lib | |
| `ui_task` | 1 | 5 | Monitor log from a 256-entry ring buffer (copied, never blocking the router) |
| `storage_task` | 0 | 3 | Log files, presets |

**Latency budget** (TRS in → TRS out): parse < 50 µs + route < 20 µs + UART byte time (320 µs/byte). Router overhead is negligible next to the wire.

### 4.3 Storage

```
/lab/config.json                     # BLE addresses, defaults (shared by all projects)
/lab/switchboard/presets/1..8.json   # routing matrices
/lab/logs/YYYYMMDD-HHMMSS.txt        # monitor captures
/lab/profiles/*.json                 # written by the wizard
```

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | MIDI-2OUT board | Board built. Scope/LED check. Middle C plays on both FM-1s via G13 and G15. |
| **M1** | `transport_trs` + clock (MVP) | Dual-port clock locked for 10 min. Real-time injection under a SysEx burst verified. |
| **M2** | `transport_ble` dual central | Both FM-1s connected. Key notes from each shown in MONITOR. Auto-reconnect. |
| **M3** | Router + "A plays B" preset | FM-1 A keys play FM-1 B over TRS. Channel remap works. No duplicate notes. |
| **M4** | USB MIDI device | DAW sees "Cardputer MIDI". DAW → TRS A/B routing. Clock follow from the DAW. |
| **M5** | MONITOR + LOAD METER | Decoded log, filters, save to SD |
| **M6** | PROFILE WIZARD + CC LEARN | Generates verified `fm1-stock-v16.json` |
| **M7** | LATENCY tool | Per-link stats and jitter histogram |
| **M8** | TRS IN (optional) | Optocoupler input on G1. External keyboard → both FM-1s. |
| **M9** | Polish + extraction | `lab-core` packaged as a PlatformIO library with examples and a native-env unit test suite (router, parsers, BLE packetizer) |
