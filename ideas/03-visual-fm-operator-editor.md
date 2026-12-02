# 03 · Visual 6-Operator FM Patch Editor

> **Codename:** `OpScope` · **Rank #3 · Score 8.50** · App id: `editor`
>
> Edit DX7/FM-1 voices the way FM *should* be edited: an algorithm diagram you can see, operators as cards with ratio, level and a drawn envelope, and every change pushed to the synth as you type.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:** a DX7 voice has **145 sound parameters** (6 operators × 21 + 19 globals). On the FM-1, deep editing means menu-diving with a knob and a tiny screen, with no view of the algorithm's modulator/carrier structure, no envelope shapes, and no quick way to compare ratios across operators. Many owners never edit beyond presets.

**What FMputer adds:**

* A full-screen **algorithm diagram** (all 32 DX7 algorithms) with carriers and modulators highlighted and feedback shown.
* **Operator cards**: ratio/fixed frequency, output level, detune, velocity sensitivity, with a **drawn 4-rate/4-level envelope**.
* **Matrix view**: one parameter across all 6 operators at once (e.g. all ratios), ideal for FM sound design.
* **Live push** of every edit, plus undo, A/B compare, init templates, and save to the Librarian.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **10** | Deep FM editing on a big-enough screen with a real keyboard is transformative. |
| Z: Zero-solder | **9** | Pure SysEx over BLE/USB; no hardware. |
| D: Dual synergy | **6** | Edit on A while B plays the original for comparison; copy voices between units. |
| F: Feasibility | **8** | UI is substantial, but live edits use the **officially documented** DX7 single-parameter write (`F0 43 10 pp qq vv F7`, M-VAVE "FM-1 MIDI" sheet). Only per-transport behaviour needs a quick probe (P3). |
| **Weighted** | **8.50** | |

---

## 2. Setup & Connection Mode

* **Wireless BLE (default)** or **USB-C Host**. The editor targets one unit and part at a time (`A`/`Shift+A`, `1`–`8`).
* **Primary edit transport: DX7 single-parameter write**, officially documented by M-VAVE as `F0 43 10 pp qq vv F7` (param = `pp×128 + qq`, 0–155). Fallbacks exist in case a transport misbehaves, and are chosen automatically from the probe report (`/fmputer/probe/*.json`):

| Probe P3 / P2 result | Strategy | Feel |
|---|---|---|
| **Default** (official): param change honoured on this transport | `F0 43 10 gg pp vv F7` per edit (7 bytes) | Real-time, like a hardware editor |
| Param change fails on this transport (probe P3), **single-voice dump** lands in an edit buffer | Debounced full **VCED** re-send (163 bytes) 80 ms after the last keypress | Near-real-time (~100–150 ms) |
| Single voice only via bank/slot write | "Commit" button sends the voice to a scratch slot (see [idea 01 §4.3](01-syx-librarian-tag-browser-breeder.md#43-audition-strategy-depends-on-probe-p2)) | Edit-then-listen |
| Offline / no unit | Edit freely; preview on the internal audition engine ([idea 08](08-pocket-fm-audition-engine.md)) | Headphones on the Cardputer |

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

Pages (cycle with `TAB`): **ALGO · OP · MATRIX · GLOBAL · VOICE**.

### 3.1 ALGO page

```text
┌──────────────────────────────────────────────┐
│ A● BLE  EDITOR  "BRASS 1*"   ALG 18  FB 6    │
├──────────────────────────────────────────────┤
│        ┌6┐↺                                  │
│        └┬┘                                   │
│   ┌2┐ ┌3┐ ┌5┐                                │
│   └┬┘ └┬┘ └┬┘        ■ carrier  □ modulator  │
│    └──┐│┌──┘         lvl: 1:99 2:76 3:81 ... │
│      ┌1┐                                     │
│      └─┘ → OUT                               │
├──────────────────────────────────────────────┤
│ [ ] alg  ;. FB  1-6 op  M mute op  ␣ play    │
└──────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `[` / `]` | Previous / next algorithm (live preview) |
| `Fn + ; / .` | Feedback ± |
| `1`–`6` | Jump to operator *n* (OP page) |
| `Shift + 1–6` | Mute/unmute operator (param 155 if supported, else temporary output level 0 with restore) |
| `SPACE` | Play a test note/chord from the Cardputer (configurable root, sent to the target part) |

### 3.2 OP page (one operator card)

```text
┌──────────────────────────────────────────────┐
│ OP3  carrier  RATIO 2.00 (C2 F0)  DET +1     │
├──────────────────────────────────────────────┤
│ LEVEL ▆▆▆▆▆▆▆▁ 81      VEL 3   AMS 0   RS 2  │
│  99┤╲                                        │
│    │ ╲____                                   │
│    │      ╲___                               │
│   0┤          ╲__                            │
│     R1 85 R2 40 R3 30 R4 60 │ L 99 80 70 0   │
│ KLS BP C3  L-LIN 0  R-EXP 22                 │
├──────────────────────────────────────────────┤
│ ;./, sel  QWER rates ASDF levels  ⏎ type  ?  │
└──────────────────────────────────────────────┘
```

**Keyboard-native parameter entry**: the QWERTY layout is used as a parameter grid:

| Keys | Parameter (hold + `Fn ; .` to adjust, or type a number + `ENTER`) |
|---|---|
| `Q W E R` | EG Rate 1–4 |
| `A S D F` | EG Level 1–4 |
| `Z` / `X` / `C` | Freq Coarse / Fine / Detune |
| `V` | Oscillator mode (ratio ↔ fixed) |
| `L` | Output level |
| `K` | Key velocity sensitivity · `J` AMS · `H` rate scaling |
| `B` / `N` / `M` | KLS break point / left depth+curve / right depth+curve |
| `Alt` / `Shift` held | Fine / coarse step |
| Typing digits | Enter an exact value, e.g. `E` `4` `5` `ENTER` sets Rate 3 = 45 |
| `Ctrl + C` / `Ctrl + V` | Copy / paste a whole operator |
| `Ctrl + ;` / `Ctrl + .` | Previous / next operator |

### 3.3 MATRIX page

```text
┌──────────────────────────────────────────────┐
│ MATRIX: FREQUENCY RATIO       ALG 18         │
├──────────────────────────────────────────────┤
│      OP1   OP2   OP3   OP4   OP5   OP6       │
│ RAT  1.00  1.00 ▸2.00  3.00  1.00  7.07      │
│ LVL   99    76    81    65    70    58       │
│ DET   +0    -1    +1    +0    +0    +3       │
│ VEL    2     3     3     1     0     4       │
├──────────────────────────────────────────────┤
│ ;./, cell  type value  H harmonic-snap  ?    │
└──────────────────────────────────────────────┘
```

* `H` toggles **harmonic snap**: ratio edits jump through integer and half-integer ratios first, the musically useful ones.

### 3.4 GLOBAL page

Pitch EG (drawn), LFO (wave/speed/delay/PMD/AMD/sync), PMS, transpose, osc key sync. Same key conventions.

### 3.5 VOICE page

Rename (type directly), **A/B compare** (`TAB`-hold toggles between the edited voice and the original snapshot), **Init** templates (`Init 1-op sine`, `Init 2-op bass`, `Init EP`, `Init bell`), **Save** to the Librarian (`Ctrl+S`), **Send to other unit** (`Ctrl+B`), and an **undo history** (32 steps, `Ctrl+Z` / `Ctrl+Shift+Z`).

---

## 4. Technical Architecture

### 4.1 Modules

| Module | Role |
|---|---|
| `dx7/params.h` | Table of all 156 params: offset, name, range, group, kind, display formatter (e.g. ratio text), param-change address |
| `dx7/algorithms.h` | 32 algorithms as compact graphs: `{op, modulatedBy[], isCarrier, feedbackOp}` + a precomputed 2D layout per algorithm (node positions on a 6×4 grid) for the diagram widget |
| `apps/editor/edit_session.cpp` | Holds `working` (VCED), `original`, the undo ring and the dirty param list |
| `apps/editor/push_strategy.cpp` | Strategy interface: `ParamChangePush`, `DebouncedVoicePush`, `CommitOnlyPush`, `InternalPreviewPush` |
| `ui/widgets/env_graph.cpp`, `algo_diagram.cpp` | Rendering into the 8-bit canvas sprite |

### 4.2 Push pipeline

```text
key → EditSession.set(param, value) → undo.push → dirty.add(param)
    → PushStrategy.onEdit(param)
        ParamChange:    enqueue F0 43 1n gg pp vv F7 to qSysExTx (coalesce same param, last wins)
        DebouncedVoice: (re)arm 80 ms timer → on fire build VCED dump → qSysExTx
```

* **Coalescing:** holding a key that sweeps Rate 1 from 20 → 80 would produce 60 messages. The BleTx SysEx queue keeps only the latest value per param address that has not been sent yet.
* **Rate limit:** at most 1 full VCED per 100 ms per unit (BLE), and 1 per 30 ms over USB.
* **Undo** stores `(param, old, new)` tuples (4 B each), so 32 steps cost 128 B.

### 4.3 Algorithm diagram rendering

Each of the 32 algorithms has a hand-tuned layout table (≈ 6 nodes × 2 bytes + edges), about 1.5 KB total in flash. Nodes are drawn as 14 × 12 px boxes. Carriers are filled. Feedback loops are drawn as an arc glyph. The currently selected op is highlighted in the theme accent.

### 4.4 Interop

* Opens voices from the Librarian (`Ctrl+E` there) by voice hash. It saves into `/fmputer/patches/edited/` as single-voice `.syx` (163 bytes) and re-indexes.
* Can export the working voice into the Librarian's Bank Builder.

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-0** | Param table + algorithm graphs + native tests (round-trip edits through VCED ↔ VMEM) | |
| **MVP-1** | ALGO + OP pages, offline editing, save to SD | Edit and save a voice with no unit attached |
| **MVP-2** | Param-change push (default) + fallback strategies, auto-selected from the probe report | Hear every edit on an FM-1 within 30 ms (USB) / 50 ms (BLE) |
| **v0.6** | MATRIX + GLOBAL pages, undo, A/B compare | |
| **v0.8** | Init templates, operator copy/paste, harmonic snap, VOICE page | |
| **v1.0** | Envelope "draw" mode (adjust curve with arrows), randomise-within-limits per operator (shares the Breeder engine from idea 01), internal-engine preview (idea 08) | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| Param change unreliable on a given transport (P3) | Strategy pattern: debounced voice re-send or commit-only. The UI is identical. |
| Single voice overwrites a preset (P2) | Scratch-slot workflow plus a clear warning in the VOICE page |
| Edits made on the FM-1 panel are invisible | The editor always shows FMputer's working copy; "Push all" re-syncs |
| Screen too small for 6 envelopes | OP page shows one envelope large; MATRIX shows numbers; GLOBAL shows the pitch EG |
