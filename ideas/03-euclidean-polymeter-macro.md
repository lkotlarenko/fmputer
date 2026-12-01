# Idea #3: Euclid-16, a Euclidean Polymeter & Macro Workstation

> A generative performance sequencer. 16 Euclidean rhythm lanes, each with its own length and clock division, spread across both FM-1s, plus 8 tempo-synced macro modulators sweeping the FM-1 FX chains. You perform it rather than program it.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#3** of 9: **32 / 40** |
| **Devices** | Cardputer-Adv + FM-1 A + FM-1 B (stock V16) |
| **Scores** | Musical Impact 5 (×3) · Hardware Synergy 4 (×2) · Feasibility 3 (×2) · Build Time 3 |
| **Build order** | 5th (reuses the clock and output engine from [#1](01-twin-fm-groovebox.md) and [#8](08-midi-switchboard.md)) |
| **Est. effort** | 11–14 evenings (≈ 7–9 if #1 already exists) |

**Why it ranks #3.** Euclidean rhythms over co-prime lane lengths make patterns that evolve for minutes from a few numbers. That suits FM percussion and plucks very well, and a 4-row keyboard is a fast way to perform it. The macro engine finally makes the FM-1's six effects move in tempo. It ranks just below #1 because it's less general-purpose, and Hardware Synergy is 4 because it doesn't use the FM-1's SysEx or input side.

---

## 2. Hardware Setup & Connections

| Item | Detail |
|---|---|
| Topology | [T2 Dual TRS](../docs/connection-topologies.md#2-t2-dual-trs-uart-wired-trio) (tight timing is essential for interlocking rhythms) |
| FM-1 config | Plan A: Voice 1–8 → ch 1–8, Effect Ch 16, Sync On |
| Optional | Unit 8Angle on Grove: 8 pots = 8 macro depths. Or [T4](../docs/connection-topologies.md#4-t4-hybrid-wired--wireless-recommended-trio) BLE for FX lanes if a TRS port gets busy. |

Suggested FM-1 voice layout: **A** = percussion kit (kick, snare, rim, hat, clap, tom, metal, noise-perc FM patches on Voices 1–8). **B** = melodic voices (bass, pluck, bell, pad, lead, arp, stab, drone).

---

## 3. Core Features & User Workflow

### 3.1 Lane model (16 lanes: A1–A8, B1–B8)

| Field | Range | Meaning |
|---|---|---|
| `N` steps | 1–64 | Lane length (co-prime lengths → long cycles) |
| `K` pulses | 0–N | Hits spread with the Bjorklund algorithm |
| `R` rotation | 0–N−1 | Pattern offset |
| `div` | 1/1, 1/2, 1/4, 1/8, 1/16, 1/32, + triplet and dotted | Step rate |
| `note mode` | fixed / scale-walk / chord-tone / random-in-scale | Pitch source per hit |
| `accent` | second Euclid (K₂, R₂) | Hits on accent get +velocity |
| `prob` | 0–100 % | Per-hit probability |
| `ratchet` | 1–4, with probability | Rolls |
| `mute` / `solo` | | |

Global: key + scale (shared with the macros' quantizer), BPM, swing, **cycle display** (LCM of the active lane lengths, telling you when the whole pattern repeats).

### 3.2 Macro engine (8 macros)

| Field | Options |
|---|---|
| Shape | sine, tri, saw up/down, square, S&H, smooth random, envelope (AD triggered by a chosen lane) |
| Rate | synced 1/32 … 32 bars, or free Hz |
| Target | any **profile** CC on device A or B (FX CC70–93, CC11, CC1). Up to 2 targets per macro, with independent depth/polarity. |
| Depth / offset | −100…+100 % of the target's **real range** (e.g. cutoff 0–107) |
| Source mod | IMU roll/pitch, or the 8Angle pots, can scale depth |

### 3.3 Screens & keys

| Screen | Visual | Keys |
|---|---|---|
| **RINGS** (home) | 4 lanes as concentric "necklace" rings with rotating playheads. `Tab` cycles the 4-lane group. | `1–8` select lane (`Shift` = B) · `Fn+;`/`Fn+.` choose field (N/K/R/div) · `Fn+,`/`Fn+/` adjust |
| **GRID** | All 16 lanes as horizontal dot rows | Same |
| **MACRO** | 8 macro scopes with live values | `Q–I` select macro · arrows adjust |
| **SCENES** | 8 snapshot slots (all lane params + macros) | `Fn+1…8` recall at the next bar · `Ctrl+Fn+1…8` store |

Performance keys (all screens):

| Key | Action |
|---|---|
| `Q W E R T Y U I` | Mute toggles A1–A8 |
| `A S D F G H J K` | Mute toggles B1–B8 |
| `Z` | **Mutate**: random rotation on unlocked lanes, quantized to the next bar |
| `X` | **Fill**: K → N for 1 bar on selected lanes |
| `C` | **Thin**: halve K for 1 bar |
| `V` | **Freeze**: hold all macros at their current values |
| `B` | **Reset**: realign all lanes to step 0 at the next bar |
| `Enter` | Play/Stop · `Space` (hold) momentary mute-all-but-selected |

### 3.4 Typical session

1. Load scene 1 (four-on-the-floor base). Lanes A1 `E(4,16)`, A4 `E(7,16,R2)` hats, B1 `E(5,13)` bass in scale-walk mode.
2. Add B3 bell `E(3,11)` at 1/8T. The cycle display shows "LCM 2288 sixteenths" (lengths 16 / 13 / 11: the whole texture repeats after ~4.8 min at 120 BPM).
3. Macro 1: smooth random → B FX cutoff (CC72) at 2 bars. Macro 2: triangle → A delay mix at 1/4 bar.
4. Perform: mutes, `Z` mutate, `X` fills, tilt the Cardputer to deepen macro 1.

---

## 4. Technical Architecture

### 4.1 Engine

- **Bjorklund** computed only on parameter change, into a 64-bit mask per lane (`uint64_t hits`, `accent`). Each tick then costs a single bit test per lane.
- **Tick** = 96 PPQN `gptimer` (from `lab-core/clock`). Per-lane phase accumulators handle the divisions: 1/16 = 24 ticks, 1/16T = 16 ticks, 1/32 = 12 ticks.
- **Macros** are evaluated every 2 ticks (≈ 10 ms @ 120 BPM) in `seq_task`, quantized to the target range, and sent **only on change**. That's ~50 Hz max per target.
- **Bandwidth budget** per TRS port (3125 B/s): clock 48 B/s + notes: 8 lanes all firing every 1/32 at 120 BPM = 8 × (16 hits/s × 2 msgs × 3 B) ≈ 770 B/s + 8 macro targets × 50 Hz × 2 B (running status) = 800 B/s. That's ≈ 50 % utilization, OK. The router warns at > 70 %.
- **RNG**: `xorshift32` seeded per scene, so a mutate is reproducible and stored with the scene.

### 4.2 Tasks

| Task | Core | Prio | Job |
|---|:--:|:--:|---|
| `seq_task` | 1 | 22 | Lanes, macros, note-off heap, port queues |
| `ui_task` | 1 | 5 | Rings render (precomputed sin/cos LUT for 64 positions) |
| `input_task` | 0 | 10 | Keys, IMU (macro scaling), optional 8Angle on `Wire1` |
| `storage_task` | 0 | 3 | Scenes/project |

### 4.3 Storage

```
/lab/projects/euclid/<name>.json
{ "bpm": 120, "swing": 8, "key": "D", "scale": "dorian",
  "lanes": [ { "dev":"A","ch":1,"N":16,"K":4,"R":0,"div":"1/16","mode":"fixed","note":36,
               "accK":1,"accR":0,"prob":100,"ratchet":1 }, ... ],
  "macros": [ { "shape":"srand","rate":"2bar","targets":[{"dev":"B","cc":"Cutoff","depth":60}] }, ... ],
  "scenes": [ ... 8 snapshots ... ] }
```

CC targets are stored **by profile name** ("Cutoff"), not by number, so projects survive firmware/profile changes.

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Reuse/port the `lab-core` clock + TRS from #8/#1 | Both FM-1s clocked and locked |
| **M1** | Bjorklund + 1 lane (MVP) | `E(K,N,R)` matches reference tables (unit test against the published Toussaint examples) |
| **M2** | 16 lanes, divisions, polymeter | Lanes drift and realign correctly. Cycle (LCM) display is correct. |
| **M3** | RINGS UI + editing | Edit N/K/R live with no timing glitches |
| **M4** | Note modes + scale engine | Scale-walk, chord-tone, random-in-scale |
| **M5** | Macro engine | 8 macros, profile-scaled targets, change-only sending, bandwidth meter |
| **M6** | Performance keys | Mutes, mutate, fill, thin, freeze, reset (bar-quantized) |
| **M7** | Scenes + save/load | 8 scenes per project, bar-quantized recall |
| **M8** | Polish | IMU and 8Angle depth control. Accent/probability/ratchet. Swing. Per-lane velocity curves. |
