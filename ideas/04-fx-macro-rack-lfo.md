# 04 · Visual 6-FX Macro Rack & Tempo-Synced LFO Modulator

> **Codename:** `FXRack` · **Rank #4 · Score 8.45** · App id: `fxrack`
>
> See and control all 24 FX parameters of each FM-1 at once, with proper V16 CC ranges (no dead zones). Build **macros** that move many parameters with one key, and add tempo-synced **LFOs** to any FX parameter.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:**

* The FM-1 has 6 FX blocks × 4 parameters (Filter, Reverb, Delay, Distortion, Chorus, Phaser), all edited "blind" through a small screen.
* Generic MIDI controllers send 0–127, but the FM-1 clamps most FX values at **100**, cutoff at **107** and resonance at **10**. Roughly **20 % of knob travel does nothing**, and resonance has only 11 steps.
* There is no modulation of FX (no filter sweeps synced to tempo, no auto-pan-like movement).
* V16 moved the FX map from CC 0–23 to **CC 70–93** on the *Effect channel*, which breaks every existing controller mapping.

**What FMputer adds:** a rack view per unit, a ceiling-aware engine that maps your full gesture onto each parameter's real range, assignable macros, and LFOs synced to FMputer's clock.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **8** | Makes FX visible, playable and automatable. Secondary to sound selection, but used constantly. |
| Z: Zero-solder | **10** | Plain CCs on a documented range. Works over BLE on day one. |
| D: Dual synergy | **7** | Control both units' FX side by side. Linked macros (e.g. one "Space" macro widening both units' reverb). |
| F: Feasibility | **9** | Small, self-contained, and uses only documented messages. |
| **Weighted** | **8.45** | |

---

## 2. Setup & Connection Mode

* **Wireless BLE (default):** one or both units. FX CCs are sent on each unit's **Effect Ch** (from `config.json`; factory 2, recommended 16).
* **USB-C Host:** identical behaviour, lower latency for fast LFOs.
* **Firmware awareness:** per-unit `fxCcBase` (70 on V16, 0 on ≤ V15), so older units work too ([spec §5](../docs/HARDWARE_AND_MIDI_SPEC.md#5-fx-control-cc-map--value-scaling)).

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

### 3.1 Rack page

```text
┌──────────────────────────────────────────────┐
│ A● B●  BLE ♩112  FX RACK      Unit A  [macro]│
├──────────────────────────────────────────────┤
│ FILTER ● LP   CUT ▆▆▆▆▆▆▁ 82/107  Q ▆▆▁ 3/10 │
│ REVERB ● HALL DEC ▆▆▆▆▁▁  60  MIX ▆▆▁▁  30   │
│ DELAY  ○      DEC ▆▆▆▁▁▁  40  RAT ▆▆▆▁ 50 ~ │ ← "~" = LFO assigned
│ DIST   ○      GAIN ▁▁▁▁▁   0  TONE ▆▆▁  50   │
│ CHORUS ● FRQ ▆▆▁ 30 DEP ▆▆▆▁ 40 MIX ▆▆▁ 25   │
│ PHASER ○      FRQ ▆▁▁  20 DEP ▆▆▁ 35 MIX ▆ 10│
├──────────────────────────────────────────────┤
│ ;./, nav  Q-Y toggle  ⇧B unit  L lfo  K macro│
└──────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `Q W E R T Y` | Toggle **Filter, Reverb, Delay, Distortion, Chorus, Phaser** on/off (left-to-right = rack order) |
| `Fn + ; / .` | Select parameter row/column · `Fn + , / /` decrease/increase value |
| `Alt` / `Shift` held | Fine (1 step) / coarse (10 % of range) |
| Number row `1`–`0` | **Direct set** the selected parameter to 10 %…100 % of its *real* range (e.g. `5` on cutoff → 54/107) |
| `[` / `]` | Cycle enum (filter type LP/BP/HP, reverb type Room/Hall/Plate) |
| `Shift + B` / `A` | Show Unit B / Unit A · `Opt` held: edits apply to **both** |
| `L` | Open the LFO editor for the selected parameter |
| `K` | Open the Macro page |
| `Ctrl + S` / `Ctrl + O` | Save / load an FX preset (`/fmputer/fx/*.fmfx.json`) |
| `Ctrl + P` | Push the full shadow to the unit (resync after panel edits) |

### 3.2 Macro page

```text
┌──────────────────────────────────────────────┐
│ MACROS  Unit A+B                             │
├──────────────────────────────────────────────┤
│ 1 SPACE   ████████▒▒▒  ← A.REV.MIX 10→80     │
│                         A.DLY.MIX 0→45       │
│                         B.REV.MIX 10→70      │
│ 2 GRIT    ███▒▒▒▒▒▒▒▒  ← A.DIST.GAIN 0→70    │
│ 3 SWEEP   ██████▒▒▒▒▒  ← A.CUT 20→100 (exp)  │
│ 4 WOBBLE  LFO depth                          │
├──────────────────────────────────────────────┤
│ 1-8 sel  ;. amount  ⏎ edit targets  M momentary│
└──────────────────────────────────────────────┘
```

* Up to **8 macros**. Each has up to **6 targets** (any unit, any of the 24 params), each with `min → max` and curve (`lin`, `exp`, `log`, `step`).
* **Momentary mode:** hold a key (e.g. `Z X C V`) to jump a macro to 100 %, release to snap back. This gives performance throws such as a dub delay throw or a filter drop.
* **Macro scenes:** store all 8 macro positions under `Shift + 1–8`.

### 3.3 LFO editor

```text
┌──────────────────────────────────────────────┐
│ LFO 1 → A.FILTER.CUT                         │
├──────────────────────────────────────────────┤
│ wave  [SIN] TRI SAW RAMP SQR S&H SMOOTH-RND  │
│ rate  1/4 bar ▸ (sync)   free: 0.75 Hz       │
│ depth ██████▒▒▒  ±35     center: 60/107      │
│ phase 0°   retrig: on Start   polarity: ±    │
│   ∿∿∿∿  preview                              │
├──────────────────────────────────────────────┤
│ [ ] wave  ;. rate  ,/ depth  S sync  ⌫ remove│
└──────────────────────────────────────────────┘
```

* **4 LFOs per unit** (8 total), each to one target (or to a *macro*, which fans out).
* Synced rates: 4 bars … 1/32, dotted and triplet. Free rate: 0.05–20 Hz.
* Stepped targets (resonance, enums) use **quantise-with-hysteresis** so values don't chatter.

---

## 4. Technical Architecture

### 4.1 Engine (Core 1)

```c
struct FxParam  { uint8_t block, idx, ceiling; bool isEnum, isToggle; };   // table of 24
struct LfoState { uint8_t wave, target, unit; float phase, rateHz; int16_t depth, center;
                  bool synced; uint16_t syncDiv; uint32_t rng; uint8_t lastSent; };
```

* **Update loop:** every 10 ms (100 Hz) MidiEngine evaluates active LFOs and macros, computes the target value in **normalised float**, converts with `fx_scale(x, ceiling)` ([spec §5.3](../docs/HARDWARE_AND_MIDI_SPEC.md#53-value-rescaling-formulas)), and **only transmits when the integer value changes** (dedupe). The result goes through the CC coalescing queue.
* **Combination order:** `final = clamp(base + Σ macro offsets + Σ LFO offsets)`, where `base` is the rack value. The rack shows `base`, plus a live "ghost" bar for the modulated value.
* **Bandwidth bound:** 24 params × 100 Hz = 2,400 msg/s worst case. Dedupe brings real traffic to ~50–200 msg/s, inside the BLE budget ([spec §5.4](../docs/HARDWARE_AND_MIDI_SPEC.md#54-recommended-cc-update-budget)). A per-unit governor drops the LFO rate to 50 Hz if `qTx` fill exceeds 50 %.
* **Sync:** LFO phase is derived from the song position (96 PPQN), so LFOs stay locked to the arranger (idea 02) and restart on Start.

### 4.2 Shadow & presets

* Rack values live in `UnitShadow.fx` ([architecture §5](../docs/SOFTWARE_ARCHITECTURE.md#5-shadow-state--the-source-of-truth-rule)). Presets are just snapshots:

```json
{ "type": "fmfx", "version": 1, "name": "Dub Space",
  "fx": [127,0,90,2, 127,1,70,35, 127,60,55,30, 0,0,50,50, 127,25,40,20, 0,0,0,0],
  "macros": [ { "name": "SPACE", "targets": [ { "unit": "A", "cc": 77, "min": 10, "max": 80, "curve": "lin" } ] } ],
  "lfos":   [ { "unit": "A", "cc": 72, "wave": "sin", "sync": "1/4", "depth": 35, "center": 60 } ] }
```

  `fx` is ordered as CC base+0 … base+23. Values are already within ceilings.
* FX presets can be referenced from scenes (idea 02).

### 4.3 Optional: IMU as a macro source

Tilt X/Y (BMI270 via the Sensor task) can drive any macro. This is shared with idea 05; it's off by default and toggled with `Ctrl + I`.

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-1** | Rack page for one unit: toggles, values with correct ceilings, presets | Every parameter reachable; never sends a dead-zone value (unit-tested) |
| **MVP-2** | Dual-unit view, `Opt` both-units editing, push/resync | |
| **v0.5** | LFO engine (4 per unit), synced to internal clock | Filter sweep stays locked to tempo for 10 min |
| **v0.7** | Macros (8 × 6 targets, curves), momentary keys, macro scenes | |
| **v1.0** | Integration with scenes/arranger (idea 02), IMU source, LFO → macro routing, measured cutoff-curve labels (probe P5) | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| V16 per-parameter CC layout differs from the derived table (P5) | The CC table is data (`fm1/v16_fx_map.h`), so fixing it is a one-line change. The probe confirms each slot. |
| Effect Ch collides with a part channel | Setup wizard recommends ch 16. The app warns when the FX channel equals a mapped part channel. |
| Zipper noise on slow LFOs over 108/11 steps | Dedupe, hysteresis, and a smooth-random wave option. Documented as a hardware resolution limit. |
