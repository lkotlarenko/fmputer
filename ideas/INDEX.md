# Ideas Index: Ranked Blueprints

Eight zero-soldering software projects that turn the Cardputer-Adv into the **brain, screen and storage drive** for one or two M-VAVE FM-1s. Each one is an *app* in a single FMputer firmware (see [SOFTWARE_ARCHITECTURE.md §10](../docs/SOFTWARE_ARCHITECTURE.md#10-app-model-one-firmware-many-tools)), so they share transports, storage and UI.

---

## 1. Gap Analysis: What the FM-1 Can't Do on Its Own

| # | FM-1 gap (stock V16) | Why it hurts | Solved by |
|---|---|---|---|
| G-A | **Tiny display, no patch names in a browsable list** | 128 presets navigated with a knob; no search, no tags | 01, 03 |
| G-B | **No on-the-go `.syx` library**: DX7 banks need a computer + USB | Thousands of free DX7 patches are effectively unreachable when away from a desk | 01 |
| G-C | **6-operator editing by menu-diving** | 145 parameters per voice through a knob and a small screen | 03 |
| G-D | **FX are "blind"**: 24 parameters, no overview, ceilings (0–100 / 0–107 / 0–10) waste knob travel | Hard to dial in and impossible to automate tastefully | 04 |
| G-E | **No song mode across units**: the V16 8×8 arranger is per-unit, and nothing saves "songs" externally | Can't build full arrangements or recall full setups | 02 |
| G-F | **Two FM-1s cannot talk to each other** (BLE peripheral-only, USB device-only) | A second unit can't be played from the first, and there is no shared clock or unified mixer | 02, 05, 07 |
| G-G | **20-voice ceiling** shared across 8 parts | Layered pads plus multitimbral parts run out of voices fast | 05 |
| G-H | **No chord / harmony tools; arp only** | Limited composition help for non-keyboardists | 06 |
| G-I | **No visibility into MIDI** (transmits notes on ch 1 only, no feedback) | Debugging setups is guesswork; key protocol facts are undocumented | 07 |
| G-J | **Auditioning patches requires the synth** | Curating a library on a train/plane is impossible | 08 |

---

## 2. Scoring Rubric

Each idea is scored **1–10** on four weighted criteria:

| Criterion | Weight | 10 means… | 1 means… |
|---|:-:|---|---|
| **U: FM-1 Gap-Filling Usefulness** | **35 %** | Fixes a daily, painful FM-1 limitation for most owners | Nice-to-have novelty |
| **Z: Zero-Soldering Plug & Play** | **20 %** | Works wirelessly out of the box on stock V16, no unknowns | Needs cables/hubs or depends on unverified protocol behaviour |
| **D: Dual-FM-1 Synergy** | **20 %** | Only possible (or dramatically better) with two units | Single-unit only |
| **F: Software Feasibility** | **25 %** | Well-understood, fits easily in ESP32-S3 RAM/CPU, low protocol risk | Large unknowns or tight resource limits |

**Weighted score** = `0.35·U + 0.20·Z + 0.20·D + 0.25·F` (max 10.00).

---

## 3. Ranked Comparison Matrix

| Rank | Blueprint | U | Z | D | F | **Score** | Fills gaps | MVP effort |
|:-:|---|:-:|:-:|:-:|:-:|:-:|---|:-:|
| **1** | [Pocket DX7 Librarian, Tag Browser & Patch Breeder](01-syx-librarian-tag-browser-breeder.md) | 10 | 9 | 7 | 9 | **8.95** | G-A, G-B | M |
| **2** | [Dual-FM-1 Workstation: Split/Layer, Scene Mixer & Song Arranger](02-dual-fm1-workstation-arranger.md) | 9 | 9 | 10 | 7 | **8.70** | G-E, G-F | L |
| **3** | [Visual 6-Operator FM Patch Editor](03-visual-fm-operator-editor.md) | 10 | 9 | 6 | 8 | **8.50** | G-C, G-A | L |
| **4** | [Visual 6-FX Macro Rack & Tempo-Synced LFO Modulator](04-fx-macro-rack-lfo.md) | 8 | 10 | 7 | 9 | **8.45** | G-D | S |
| **5** | [Dual-Unit 40-Voice Expander & Motion Expression](05-dual-unit-voice-expander-motion.md) | 7 | 10 | 10 | 7 | **8.20** | G-G, G-F | M |
| **6** | [Chord Progression Pad, Strummer & Euclidean Groove Sequencer](06-chord-pad-strummer-euclid.md) | 7 | 10 | 8 | 8 | **8.05** | G-H | M |
| **7** | [MIDI Lab: Monitor, Router, Clock Master & Protocol Probe](07-midi-lab-router-probe.md) | 6 | 10 | 7 | 10 | **8.00** | G-I, G-F | S |
| **8** | [Pocket FM Audition Engine & Sketchpad (standalone)](08-pocket-fm-audition-engine.md) | 6 | 10 | 4 | 6 | **6.40** | G-J | L |

Effort: **S** ≈ 1–2 weeks · **M** ≈ 3–5 weeks · **L** ≈ 6+ weeks of evenings for an MVP, on top of the shared core.

### Why this order

* **#1 Librarian** wins because it fixes the most-felt gap (thousands of DX7 patches, no way to reach them away from a computer) with mostly offline, well-understood code: parsing, indexing, browsing. Its one protocol risk (bank SysEx over BLE) has a clean fallback (USB OTG cable).
* **#2 Workstation** is the most *transformative* for two-unit owners (16 parts, unified mixer, songs), but needs the most engine work (sequencer, scenes), so it loses feasibility points.
* **#3 Editor** would be #1 on usefulness. M-VAVE's official MIDI sheet documents the DX7 single-parameter write (`F0 43 10 pp qq vv F7`), so live editing has a sanctioned path. It still loses points for a large UI and because transport behaviour over BLE needs a quick probe (P3).
* **#4 FX Rack** uses only **documented CCs**, so it is low risk and quick to ship. It scores slightly lower on usefulness because FX are secondary to sound selection.
* **#5–#7** are high-synergy or enabling tools. **#7 MIDI Lab** ranks low as an end-user product but is **built first as infrastructure** (it answers the protocol unknowns).
* **#8** is useful but duplicates what the FM-1 already does best (making sound), so it ranks last.

---

## 4. Shared Building Blocks

| Module | Used by | Built in milestone |
|---|---|:-:|
| BLE Central Manager (dual link) + BLE-MIDI codec w/ SysEx chunking | all | M0 |
| Device registry, router, firewall, shadow state | all | M0 |
| Storage task, atomic JSON, `/fmputer/` layout | all | M0 |
| UI shell: status/hint bars, ListView, Slider, launcher | all | M0 |
| DX7 codec (VCED/VMEM, checksum, hash) | 01, 03, 08 | M1 |
| Voice index + tag store | 01, 03, 08 | M1 |
| FX CC map + scaling + LFO engine | 04, 02, 05 | M2 |
| Clock + sequencer + pattern model | 02, 06, 05 | M3 |
| Voice allocator (cross-unit) | 05, 02, 06 | M4 |
| USB Host MIDI | 01 (fallback), 07, all | M1 (single device) / M5 (hub) |

---

## 5. Recommended Build Order

```text
M0  Core + MIDI Lab probe (07-lite)  ──►  answers P1–P14 on real FM-1s
M1  Librarian MVP (01)               ──►  first "wow": browse & beam DX7 patches wirelessly
M2  FX Rack + LFO (04)               ──►  quick win, reuses M0 entirely
M3  Workstation: scenes + split/layer, then song arranger (02)
M4  Voice Expander + motion (05)     ──►  reuses M3 router; small delta
M5  Editor (03)                      ──►  param-change push (official), probe-confirmed per transport
M6  Chord/Euclid (06), full MIDI Lab (07), Audition engine (08)
```

**Recommendation:** start with **M0 + M1** as one modular deliverable, the **"FMputer Core + Librarian"**. Building M0 forces the BLE dual-link manager, SysEx chunking and storage layer to be solid. The Librarian is the smallest app that proves all three end-to-end and is immediately useful with a single FM-1.
