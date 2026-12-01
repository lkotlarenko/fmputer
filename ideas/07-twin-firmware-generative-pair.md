# Idea #7: Twin-Firmware Generative Pair

> Two FM-1s running **self-playing generative firmwares** (AMB-1 on A, Tuna or an AMB-1 fork on B), mixed into one endless ambient piece. On their own they're a dual-FM-1 installation that needs no code. With the Cardputer-Adv as an optional **room-reactive conductor**, the piece follows the room: the Cardputer's microphone and motion steer long-form changes.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#7** of 9: **29 / 40** |
| **Devices** | FM-1 A + FM-1 B on custom firmware. Cardputer-Adv optional (conductor). |
| **Scores** | Musical Impact 4 (×3) · Hardware Synergy 3 (×2) · Feasibility 3 (×2) · Build Time 5 |
| **Build order** | 8th (low code, but it involves flashing custom firmware. Do it after the stock-firmware projects work.) |
| **Est. effort** | 3–5 evenings (Phase A: 1 evening. Phase B: 2–4.) |

**Why it ranks #7.** This is the "dual FM-1 custom-firmware" category. It shows that running **different firmware on each unit** makes the pair more than two copies of one synth. The musical result is strong for ambient, sleep and installation use, and Phase A works with zero code. It ranks below the sequencer projects because the generative firmwares do most of the composing (lower synergy), and the conductor depends on how much MIDI control each firmware exposes, which is documented in their READMEs, not in any spec ❓.

---

## 2. Hardware Setup & Connections

### Phase A: dual FM-1 only (no Cardputer)

| Item | Detail |
|---|---|
| FM-1 A | **AMB-1** (`charlesvestal/fm1-amb`): generative ambient, plays itself from power-on |
| FM-1 B | A complementary generator: **Tuna** (`delirioux/tuna`, generative composition) or an AMB-1 fork with a different character (HYP-1, DUB-1, LOF-1, ECO-1, GRAV-1, genAMB…) |
| Install | Each firmware's web installer (Chrome/Edge, USB-MIDI SysEx). ⚠ **Check the README for UC25HQ80 flash support first** ([HW ref §11](../docs/hardware-reference.md#11-fm-1-open-source-firmware-ecosystem)). Keep M-UPGRADE ready to return to stock. |
| Audio | [T6](../docs/connection-topologies.md#6-t6-hybrid-audio-routing): passive or mini mixer → powered speaker. Battery-only = no hum. |
| Tuning | Set both to the same key/scale if the firmwares allow (check their menus) |

### Phase B: with the Cardputer conductor

| Item | Detail |
|---|---|
| Topology | [T3 Dual BLE](../docs/connection-topologies.md#3-t3-dual-ble-central-wireless-trio) (no cables, since generative music doesn't need tight timing), or TRS if a firmware only listens on TRS |
| Profiles | Write `amb-1.json`, `tuna.json` from each repo's README / source: which CCs, PCs or notes they respond to, and whether they follow clock |
| Sensors | ES8311 MEMS mic (room loudness/brightness) and BMI270 (motion/pickup detection) |

---

## 3. Core Features & User Workflow

### 3.1 Conductor features (Phase B)

| Feature | How |
|---|---|
| **Shared clock** | Send 24 PPQN clock to both, if their profiles say `clockIn: true`, so their pulses interlock |
| **Arc scheduler** | A 20–120 min "piece arc": density/brightness curves over time (e.g. dawn → day → dusk), sent as the CCs each profile exposes |
| **Room-reactive** | Mic RMS (A-weighted-ish, 1 s window) → when the room gets louder, the piece gets slightly denser/brighter, and when it's quiet it thins out. Spectral centroid → filter tilt. Hysteresis plus slow slew (30–120 s) so the piece never chases transients. |
| **Motion** | Picking up the Cardputer (accel magnitude change) triggers a "variation" (new seed/PC if supported). Laying it flat → "settle". |
| **Sleep timer** | 15/30/60/90 min fade via each device's volume/expression CC, then all-notes-off |
| **Scene memory** | Save the arc + mappings as `/lab/generative/<name>.json` |
| **Fallback for MIDI-deaf firmwares** | If a firmware ignores MIDI, the conductor manages only the other unit, and the screen shows "A: autonomous" |

### 3.2 Keys

| Key | Action |
|---|---|
| `Enter` | Start/stop the arc |
| `1`–`8` | Arc presets |
| `Fn+;`/`Fn+.` | Master intensity bias |
| `R` | Toggle room-reactive |
| `M` | Toggle motion |
| `S` | Sleep timer cycle |
| `G0` | Fade out now |

### 3.3 Screen

Arc timeline with a "now" cursor, mic level meter with the reactive threshold, per-device state (connected / autonomous / last CC sent), remaining sleep time. Dim the backlight to the minimum after 30 s idle (it's a bedside device).

---

## 4. Technical Architecture

| Area | Design |
|---|---|
| Audio input | ES8311 ADC via I²S (G41 SCLK, G43 LRCK, **G46 ASDOUT**), 16 kHz mono. `M5.Mic` (M5Unified) is enough. Compute RMS and a 4-band FFT (or Goertzel) every 250 ms. |
| Control rate | Arc + reactive evaluation at 2 Hz. CC changes slewed and sent ≤ 1 Hz per parameter. |
| BLE | 2 central links (`lab-core`), reconnect forever (the installation must self-heal) |
| Power | Long runs: BLE + mic + dim screen ≈ 150 mA, so ~8 h on battery. Plug in USB for all-night use. |
| Tasks | `mic_task` (core 1, prio 8) · `conductor_task` (core 1, prio 6) · `input_task` (core 0) · NimBLE (core 0) · `ui_task` (core 1, prio 3, 5 fps when dimmed) |
| Note | Mic and speaker share the ES8311. Keep the Cardputer speaker **silent** in this project to avoid feedback into the analysis. |

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Firmware research | Read the AMB-1 / Tuna / fork READMEs and sources for MIDI input handling (CC, PC, clock, channels). Write `amb-1.json` + `tuna.json` profiles, with unknowns marked. |
| **M1** | Phase A install (MVP, no code) | Both FM-1s flashed (flash chip checked), mixed, playing a satisfying 30-min piece. Return-to-stock tested on one unit. |
| **M2** | Conductor link | Cardputer connects to both over BLE and sends one verified control (e.g. volume) to each |
| **M3** | Shared clock | Both units follow the Cardputer tempo (only if the profiles allow it) |
| **M4** | Arc scheduler | 60-min arc preset changes density/brightness audibly and smoothly |
| **M5** | Room-reactive | Mic analysis drives slow changes with hysteresis. No pumping on a clap test. |
| **M6** | Motion + sleep timer | Pick-up variation, settle, fade-out timer |
| **M7** | Polish | Arc editor, scene save, bedside dim mode, unattended 8-hour soak test |
