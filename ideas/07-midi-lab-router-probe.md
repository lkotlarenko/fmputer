# 07 · MIDI Lab: Monitor, Router, Clock Master & Protocol Probe

> **Codename:** `MidiLab` · **Rank #7 · Score 8.00** · App id: `lab`
>
> The Swiss-army knife of the suite and the **first thing we build**: a live MIDI monitor, a channel/merge router that lets two FM-1s talk through FMputer, a rock-solid clock master, and a **guided protocol probe** that answers the FM-1's undocumented behaviours on real hardware.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:**

* The FM-1 gives **no MIDI feedback** beyond notes on channel 1. When a setup doesn't work (wrong Effect Ch, part channels, sync off) there is nothing to look at.
* Two FM-1s can't be chained: no MIDI thru between units, no shared clock, no channel remapping.
* Key protocol facts are undocumented or contradictory (BLE SysEx acceptance, DX7 parameter-change, single-voice behaviour, V16 CC details, see [spec §11](../docs/HARDWARE_AND_MIDI_SPEC.md#11-open-questions-probe-checklist)). Every other app depends on them.

**What FMputer adds:**

* **Monitor:** a scrolling, decoded log of everything in and out per unit, with filters, SysEx hex view and capture to SD.
* **Router:** source → filter → transform → destination patches (e.g. "FM-1 A keys → B ch 3, transpose −12").
* **Clock master:** tempo, tap tempo, start/stop, swing-free 24 PPQN to A, B or both.
* **Setup wizard + Probe:** step-by-step configuration of each FM-1 and automated tests whose results are saved as JSON and consumed by the other apps.
* **Panic & health:** all-notes-off everywhere, link-quality stats (RSSI, MTU, interval, retries, queue fill).

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **6** | Mostly a power-user and setup tool, but it makes everything else reliable. |
| Z: Zero-solder | **10** | Uses only the same links as everything else. |
| D: Dual synergy | **7** | Unit-to-unit routing and a shared clock are core dual-unit enablers. |
| F: Feasibility | **10** | Simplest app; mostly the shared core plus views. |
| **Weighted** | **8.00** | |

---

## 2. Setup & Connection Mode

* **BLE** (1–2 units) or **USB-C Host** (1 unit direct, 2 via powered hub).
* The probe tests **both** transports when available and records results per transport.

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

Pages: **MONITOR · ROUTER · CLOCK · PROBE · LINKS** (`TAB`).

### 3.1 MONITOR

```text
┌──────────────────────────────────────────────┐
│ A● B●  BLE  LAB:MONITOR   filter: notes,cc   │
├──────────────────────────────────────────────┤
│ 12.401 A→ NoteOn  ch1 C4  v96                │
│ 12.512 →B CC      ch16 #72 (FLT.CUT) 64      │
│ 12.530 →A SysEx   163 B  F0 43 00 00 01 1B…  │
│ 12.611 A→ NoteOff ch1 C4                     │
│ 12.700 →A,B Clock ×24  ♩120.0                │
├──────────────────────────────────────────────┤
│ ␣ pause  F filter  H hex  C capture  ⌫ clear │
└──────────────────────────────────────────────┘
```

* Direction arrows: `A→` received from unit A, `→B` sent to unit B.
* **Decoded names** for FM-1 FX CCs (from the V16 table) and DX7 SysEx (`VCED "BRASS 1"`, `VMEM 32 voices`).
* `C` starts capture: raw `.syx` for SysEx and a Standard MIDI File (`.mid`, Type 0, with timestamps) for channel data → `/fmputer/captures/`.

### 3.2 ROUTER

```text
┌──────────────────────────────────────────────┐
│ ROUTES                                       │
├──────────────────────────────────────────────┤
│ 1 ● A keys  → B ch1     transpose -12        │
│ 2 ● Cardputer keys → A ch2, B ch2 (layer)    │
│ 3 ○ B keys  → A ch1     vel curve: soft      │
│ 4 ● Clock   → A, B                           │
├──────────────────────────────────────────────┤
│ N new  ⏎ edit  ␣ on/off  ⌫ delete  Ctrl+S    │
└──────────────────────────────────────────────┘
```

Each route has a source, filters (message types, channel, note range, velocity range), transforms (rechannel, transpose, velocity curve, CC remap with ceiling-aware rescale) and destinations. Routes are saved as `/fmputer/maps/*.fmmap.json` and shared with ideas 02 and 05.

### 3.3 CLOCK

`♩` big tempo display · `T` tap tempo · `- / =` ±1 BPM (`Shift` ±10) · `SPACE` start/stop · targets `A`/`B`/both · per-unit latency offset in ms (calibration helper plays alternating clicks).

### 3.4 PROBE (guided protocol tests)

```text
┌──────────────────────────────────────────────┐
│ PROBE  Unit A (V16)   transport: BLE         │
├──────────────────────────────────────────────┤
│ ✔ P10 MTU=185  interval 11.25ms              │
│ ✔ P5  FX CC70-93 mapping (listen & confirm)  │
│ ▸ P2  Single voice → hear "PROBE SINE"? Y/N  │
│ · P3  Param-change: ALG 1→32 sweep           │
│ · P1  32-voice bank over BLE (pacing sweep)  │
├──────────────────────────────────────────────┤
│ Y yes  N no  R retry  S skip  ⏎ next         │
└──────────────────────────────────────────────┘
```

* Many FM-1 behaviours can only be **heard**, because the synth sends nothing back. Each probe step plays a carefully designed stimulus and asks the user a yes/no question:
  * **P2:** send a single voice named `PROBE SINE` (pure sine, 1-op). "Does the FM-1 now play a pure sine?" Then: "Did the preset number/name on the FM-1 screen change?" (detects slot overwrite).
  * **P3:** send param-change messages setting OP1 output level 99 → 0 in steps while holding a note. "Did the sound fade out?"
  * **P1:** send a test bank (32 distinct sine/square test voices named `PRB01`…`PRB32`) at decreasing pacing gaps. "Does preset 5 now show `PRB05`?" Finds the fastest reliable pacing. The probe requires the user to confirm presets may be overwritten, and offers to restore from a bank file afterwards.
  * **P5:** for each FX CC: "Turn on Reverb and set mix to max: do you hear a big reverb?" Cutoff curve: sweep in 8 steps while the user tags perceived brightness.
  * **P12:** USB enumeration: detected automatically (direct cable vs. hub).
  * **P13:** send chords of increasing size with 0 ms stagger. "Did the sound drop out?" → sets the default strum floor.
* Results: `/fmputer/probe/<alias>-<transport>-<YYYYMMDD>.json`:

```json
{ "type": "fmprobe", "version": 1, "unit": "A", "firmware": "V16", "transport": "ble",
  "mtu": 185, "intervalMs": 11.25,
  "results": { "P1": { "ok": true, "gapEvery": 256, "gapMs": 12 },
               "P2": { "ok": true, "landsIn": "edit-buffer" },
               "P3": { "ok": false },
               "P5": { "ok": true, "mapMatchesDerived": true },
               "P13": { "maxSimultaneous": 6 } } }
```

  Other apps read the newest report to pick strategies automatically (e.g. the Editor's push strategy, the Librarian's audition mode).
* **Community value:** an "Export anonymised report" option strips BLE addresses so users can contribute results to `docs/probe-results/` via pull request, letting the project build a public, verified FM-1 V16 MIDI fact sheet.

### 3.5 LINKS

Per unit: state, RSSI, MTU, connection interval, TX packets/s, retries, queue fill, SysEx in progress, last disconnect reason. Buttons: reconnect, forget, swap A/B, set alias/colour.

---

## 4. Technical Architecture

* **Monitor tap:** MidiEngine copies every routed message into a 512-entry ring buffer (`{t_us, dir, dev, len, bytes[3] | sysexRef}`). The UI reads it lock-free (single producer/single consumer indices). SysEx bodies are referenced from a separate 8 KB SysEx history buffer.
* **Capture:** the Storage task drains the ring to SD in 4 KB blocks. SMF writer: delta-times from `t_us` at 480 PPQN @ 120 BPM equivalents (real-time capture), Type 0.
* **Router:** compiled route table (array of structs) swapped atomically (double buffer + pointer swap on Core 1) when edited, so there are no locks in the hot path.
* **Clock master:** shares the timing engine ([architecture §8](../docs/SOFTWARE_ARCHITECTURE.md#8-timing-engine-clock--sequencer)). Tap tempo averages the last 4 taps, rejecting outliers > 25 %.
* **Probe engine:** a scripted state machine (`ProbeStep { stimulus(), question, onAnswer() }`). Test voices are generated in code from templates (no binary assets needed).
* **LED identify:** "Identify unit" flashes all 27 key LEDs on the chosen FM-1 (notes 0–26 on its Effect Ch, V16), which makes A/B binding foolproof when both units advertise the same name.
* **Firewall view:** shows the count of blocked messages (e.g. M-VAVE upgrade SysEx), for transparency.

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **M0-a** | LINKS page + MONITOR (receive notes from FM-1 A/B over BLE) | See key presses from both units with timestamps |
| **M0-b** | Panic, CLOCK master, simple fixed routes (A keys → B) | Play B from A; clock both units' arps |
| **M0-c** | PROBE P10, P2, P3, P5, P1 over BLE + JSON reports | All high-priority unknowns answered for one unit |
| **v0.5** | USB host mode in the Lab (single device), probe P12, capture to SD | |
| **v0.8** | Full ROUTER editor with filters/transforms, saved maps | |
| **v1.0** | Anonymised report export, latency calibration, link stats graphs, firewall view | |
