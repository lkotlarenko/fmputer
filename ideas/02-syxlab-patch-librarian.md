# Idea #2: SyxLab, a DX7 Patch Librarian, Mutator & Morpher

> A pocket DX7 sound-design lab. Browse thousands of `.syx` banks from microSD, audition them on an FM-1 instantly, edit all 155 voice parameters with a real keyboard, and grow new sounds with constrained randomization, breeding and live morphing.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#2** of 9: **33 / 40** |
| **Devices** | Cardputer-Adv + 1 FM-1 (stock V16). A second FM-1 is optional for A/B comparison. |
| **Scores** | Musical Impact 4 (×3) · Hardware Synergy 5 (×2) · Feasibility 4 (×2) · Build Time 3 |
| **Build order** | 4th |
| **Est. effort** | 11–14 evenings |

**Why it ranks #2.** The FM-1 speaks DX7 SysEx (single voices, 32-voice banks, and a 7-byte single-parameter write), but on-device editing of a 6-operator synth through a few knobs is slow. The Cardputer has exactly what's missing: a full keyboard for 155 parameters, an SD card for the huge DX7 patch archive, and an IMU for hands-on morphing. Feasibility is high because this needs no tight clock. Musical Impact is a 4, not a 5, because it's sound design rather than performance.

---

## 2. Hardware Setup & Connections

Three transport options, chosen per operation by the profile ([HW ref §10](../docs/hardware-reference.md#10-fm-1-transport-quirks-ble-vs-usb-vs-trs)):

| Operation | Preferred | Alternative | Avoid |
|---|---|---|---|
| Parameter tweak / morph (7 B messages) | BLE ([T1](../docs/connection-topologies.md#1-t1-duo-ble-one-fm-1-wireless)) | TRS, **paced ≥ 3 ms** | |
| Single voice audition (163 B) | BLE (MTU 247) | 155 paced param-changes over TRS (~0.5 s) | Raw VCED dump over TRS (overflows above ~60 B) |
| Full bank send (4104 B) | **USB host** ([T5](../docs/connection-topologies.md#5-t5-usb-host-librarian-duo)) | BLE (slow, test it) | TRS |
| Bank export from the FM-1 | USB host / BLE notify | | TRS (the FM-1 can't transmit on TRS) |

**Minimum rig:** Cardputer + FM-1 over BLE. Nothing to solder.
**Full rig:** add a USB-C OTG power-inject cable for bank transfers.

---

## 3. Core Features & User Workflow

### 3.1 Screens

| Screen | Content |
|---|---|
| **BROWSE** | SD tree `/lab/syx/**`. Bank list → 32 voice names. Search-as-you-type over the names of every indexed bank. |
| **VOICE** | Name, algorithm mini-diagram (carriers bottom row, modulators above, feedback loop), 6 operator output-level bars, ratio/fixed indicators |
| **EDIT** | Operator page (21 params × selected op) and Global page (pitch EG, alg, feedback, LFO, transpose, name). Numeric fields with live send. |
| **MUTATE** | Mutation amount, locked parameter groups, generation history strip (last 16 voices) |
| **BREED** | Parent A × Parent B → 4 children (per-op crossover). Audition each, keep any. |
| **MORPH** | A ↔ B slider. Tilt the Cardputer (BMI270 roll) or use `,`/`/` to interpolate. Only changed params are sent. |
| **CRATE** | Your "keepers" (up to 32). `Fn+S` writes them as a valid DX7 bank `.syx`. |

### 3.2 Keyboard map

| Key | Action |
|---|---|
| `Fn+;` / `Fn+.` | Move up/down in lists or fields |
| `Fn+,` / `Fn+/` | Decrease/increase value (`Shift` = ×10) |
| `1`–`6` | Select operator 1–6 (EDIT) |
| `G` | Global page |
| `Space` | **Audition**: send the voice and play a preview phrase (configurable: single note, chord, or a 1-bar riff) |
| `Enter` | Load the voice to the FM-1 / confirm |
| `R` | Constrained random voice |
| `M` | Mutate the current voice (amount set on the MUTATE screen) |
| `B` | Breed with the voice marked as Parent B (`Shift+B` marks) |
| `K` | Keep → add to CRATE |
| `U` / `Ctrl+U` | Undo / redo (16-deep) |
| `L` | Lock/unlock the focused parameter group from mutation |
| type letters | Search (BROWSE) / rename (EDIT name field) |
| `G0` | Panic |

### 3.3 Generative rules (where the musical value is)

- **Constrained random**: pick the algorithm first, look up its **carrier set** (Dexed's algorithm table), then set carrier OL 80–99, modulator OL 0–85 weighted low, ratios from a musical set {0.5, 1, 2, 3, 4, 5, 7, 9, 11, 14} with a fine-detune chance, and envelopes from shape archetypes (pluck, pad, organ, perc, swell) rather than uniform noise.
- **Mutate**: Gaussian nudges per unlocked group. Amount 1–100 % scales σ. Algorithm changes only above 70 %.
- **Breed**: for each operator, inherit the whole 21-param block from A or B (keeps operator coherence). Globals come from the parent with the same algorithm, or 50/50.
- **Morph**: linear interpolation of continuous params. Discrete params (algorithm, osc mode, curves, waveform) switch at the 50 % point. Rate-limit to ≤ 50 param-changes per 20 ms, sending only the deltas.

### 3.4 Typical session

1. Copy DX7 bank archives into `/lab/syx/`. The first boot indexes them into `/lab/syx/index.bin` (name, bank, slot, algorithm).
2. Type "bell" → 140 hits → Space to audition each.
3. Find two good bells → mark A/B → BREED → keep two children.
4. MORPH with tilt while a pattern plays on the FM-1. Press K at a sweet spot.
5. CRATE → write `MyBells.syx` → send the bank over USB → choose the destination bank on the FM-1 when it prompts.

---

## 4. Technical Architecture

### 4.1 Modules

| Module | Job |
|---|---|
| `dx7_codec` | VCED (155 B) ⇄ VMEM (128 B packed) conversion, checksum, name handling, validation/clamping. Port from **Dexed** (`PluginData.cpp`, GPL-3.0, compatible with this repo's GPL-3.0 license) or **msfa** (Apache-2.0). |
| `alg_table` | 32 algorithms: carrier mask, modulation graph, feedback op (for diagrams and the randomizer) |
| `syx_index` | Background SD scan, compact index (≈ 24 B/voice → 10 000 voices ≈ 240 KB, kept on SD and paged in) |
| `voice_ops` | random / mutate / breed / morph, parameter-group masks |
| `sysex_tx` | Picks the transport per the profile. **TRS pacing** (7 B + 3 ms gap). BLE MTU segmentation. USB 4-byte packets. |
| `preview_seq` | Tiny one-shot phrase player (no master clock needed) |
| `lab-core` | BLE/TRS/USB transports, profiles, ui_kit, input |

### 4.2 Diff-based sending

Keep `shadow[156]` = the last values sent to the FM-1. On any edit, morph or mutation, compute `diff(shadow, target)` and emit only changed params, as param-change `F0 43 10 hi lo vv F7` with `hi = p >> 7`, `lo = p & 0x7F` ([HW ref §9](../docs/hardware-reference.md#9-fm-1-sysex--dx7-data-formats)). A full voice load is whichever is fewer bytes: a 163 B VCED dump (BLE/USB) or N × 7 B param-changes.

### 4.3 Tasks

| Task | Core | Prio | Notes |
|---|:--:|:--:|---|
| `ui_task` | 1 | 5 | 30 fps |
| `sysex_tx_task` | 1 | 15 | Pacing timer, transport fan-out |
| `preview_task` | 1 | 18 | Phrase timing (soft real-time) |
| `input_task` | 0 | 10 | Keys + IMU roll for MORPH |
| `index_task` | 0 | 2 | Background SD indexing, yields often |
| NimBLE / USB host | 0 | lib | |

### 4.4 Storage

```
/lab/syx/                 # user drops banks here (any folder depth)
/lab/syx/index.bin        # generated
/lab/syxlab/crate.json    # keepers (VCED hex) + provenance (parent ids, op)
/lab/syxlab/history.bin   # last 64 generated voices
/lab/syxlab/out/*.syx     # written banks
```

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | SysEx spike (critical) | Confirm on your FM-1: (a) param-change `F0 43 10 …` changes the sound over BLE **and** paced TRS; (b) whether a VCED single-voice dump loads into the edit buffer or asks for a slot; (c) maximum safe TRS pacing. Record the answers in the profile. |
| **M1** | Codec + unit tests | VCED/VMEM round-trip on 10 known banks is byte-identical. Checksums valid. Runs on host via PlatformIO `native` env. |
| **M2** | BROWSE (MVP) | Navigate the SD tree. List 32 names. Audition with Space over BLE. |
| **M3** | VOICE screen | Algorithm diagram + OL bars render for every algorithm |
| **M4** | EDIT | All 155 params editable with live diff-send. Undo/redo. |
| **M5** | CRATE + bank write | Write a valid 32-voice `.syx`. It loads in Dexed on a computer (cross-check). |
| **M6** | Random / Mutate | Constrained random produces mostly playable sounds (target > 70 % "usable" in a blind test of 20) |
| **M7** | Breed + Morph | IMU-tilt morph is smooth, with no SysEx flooding (≤ 50 msgs / 20 ms) |
| **M8** | Index + search | 10 000 voices indexed. Search returns in < 200 ms. |
| **M9** | USB host bank transfer (experimental) | Bank send over T5. Bank export from the FM-1 received and saved. Falls back to BLE if host mode fails. |
| **M10** | Polish | A/B compare across two FM-1s (send A to unit A, B to unit B). Provenance tree view. Favourites. |
