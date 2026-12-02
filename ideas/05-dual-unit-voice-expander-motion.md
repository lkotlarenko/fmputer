# 05 · Dual-Unit 40-Voice Expander & Motion Expression

> **Codename:** `DuoVoice` · **Rank #5 · Score 8.20** · App id: `expander`
>
> Treat two FM-1s as **one 40-voice synth**: smart voice allocation across both units, unison/detune stacks for huge sounds, stereo spread, and **tilt-to-modulate** expression from the Cardputer's BMI270 IMU.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:**

* V16 has **20 voices shared across 8 parts**. Lush pads with sustain, layered parts or long release tails run out of voices quickly, and notes get stolen audibly.
* There is no unison or detune-stack mode across units, and no way to spread one sound across two outputs for width.
* Expression is limited: the FM-1 has no aftertouch or mod wheel of its own to play with *while* performing on the Cardputer keyboard.

**What FMputer adds:**

* **Poly-chain mode:** FMputer receives notes (from its keys, FM-1 A's keys, or the sequencer) and distributes them across **both** units → up to **40 voices** of one patch.
* **Stack mode:** every note plays on both units, with B detuned and/or an octave apart → thick unison or octave-doubled sounds at 20-voice polyphony.
* **Split-stereo:** A panned left and B panned right (both units' outputs into a stereo mixer) for true dual-synth width.
* **Motion expression:** tilt/roll mapped to mod wheel (CC 1), expression (CC 11), pitch bend, or any FX macro, with dead-zone, curve and "hold" latch.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **7** | Doubling polyphony and adding expression is genuinely useful, but mainly for two-unit owners. |
| Z: Zero-solder | **10** | Notes + CCs over BLE; the IMU is built in. |
| D: Dual synergy | **10** | Polyphony doubling only exists with two units. |
| F: Feasibility | **7** | The allocator is simple; making two BLE links feel tight needs latency calibration. |
| **Weighted** | **8.20** | |

---

## 2. Setup & Connection Mode

* **Wireless dual BLE** (default) or **USB-C via powered OTG hub** (tightest timing for chords split across units).
* **Patch matching:** both units must play the same (or a complementary) voice on the target part. The app offers **"Clone voice A → B"**, which uses the Librarian's single-voice send (idea 01) or a Program Change if both units have the same preset set.
* Audio: connect both FM-1 outputs to a mixer or a stereo Y-merge headphone splitter. Pure audio cabling, no soldering. 🔬 Note: a passive merge of two outputs works but slightly loads them; a small mixer is recommended.

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

```text
┌──────────────────────────────────────────────┐
│ A● B●  BLE  EXPANDER   mode: POLY-CHAIN      │
├──────────────────────────────────────────────┤
│ A ▮▮▮▮▮▮▮▮▮▮▯▯▯▯▯▯▯▯▯▯ 10/20                 │
│ B ▮▮▮▮▮▮▮▯▯▯▯▯▯▯▯▯▯▯▯▯  7/20                 │
│ alloc: round-robin  steal: oldest-released   │
│ stack: B detune +7c  octave 0   spread: L/R  │
│ motion: tilt-Y → CC1 ▆▆▆▁  roll → CUT ▆▁▁    │
├──────────────────────────────────────────────┤
│ M mode  ⏎ alloc  D detune  I imu  ␣ hold     │
└──────────────────────────────────────────────┘
```

### 3.1 Playing on the Cardputer keyboard

The keyboard becomes a two-row piano (like a tracker):

```text
 upper octave:   2 3   5 6 7   9 0   =        (black keys)
                Q W E R T Y U I O P [ ]       (white keys)
 lower octave:   S D   G H J   L ;            (black keys)
                Z X C V B N M , . /           (white keys)
```

| Key | Action |
|---|---|
| Note keys (above) | Play notes (fixed velocity, adjustable `Fn + -/=`, or IMU-velocity: tilt sets velocity at note-on) |
| `Fn + , / /` | Octave down/up · `Ctrl + , / /` transpose semitone |
| `TAB` | Sustain latch (sends CC 64) |
| `SPACE` (hold) | **Motion hold**: freeze the current tilt values while held, so you can play with both hands |
| `M` | Cycle mode: **POLY-CHAIN → STACK → SPLIT-STEREO → OFF** |
| `D` | Stack detune (cents) · `O` stack octave offset |
| `I` | IMU mapping page (axis → destination, range, curve, dead zone, invert) |
| `C` | Calibrate IMU: sets the "neutral" tilt to the current orientation |
| `Ctrl + L` | Latency calibration: plays alternating clicks on A and B and adjusts the per-unit offset |
| `Ctrl + P` | Panic (both units) |

### 3.2 Using FM-1 A's own keyboard as the controller

Set source = `FM-1 A keys`. A's internal part is muted via the mixer ("controller mode", see [idea 02 §3.2](02-dual-fm1-workstation-arranger.md#32-map-page-splitlayer)), and FMputer re-distributes every key press across A and B. The result is a 40-voice FM-1 played from its own keyboard.

---

## 4. Technical Architecture

### 4.1 Voice allocator (Core 1, MidiEngine)

```c
struct Voice { uint8_t unit, note, vel; uint32_t onAt, offAt; bool held, sounding; };
static Voice voices[40];   // 20 per unit (soft model of each FM-1's polyphony)
```

* **Model, not mirror:** the FM-1 does its own internal stealing. FMputer keeps a *soft model* (20 slots per unit, release time estimated from the voice's carrier R4) and routes each new note to the unit with the **most free modelled voices**. Ties use round-robin, or "same note → same unit" so re-triggers stay on the unit that holds the release tail.
* **Steal policy** when both are full: steal the oldest *released* voice first, then the quietest, then the oldest held. Send note-off for the stolen voice before the new note-on.
* **Stack mode:** each note-on fans out to A (as-is) and B (transposed by octave, plus detune via pitch bend offset or fine tune: V16 part tune is ±100 cents and set from the panel; FMputer uses a constant pitch-bend offset with the bend range set to 2 semitones when a fine detune is requested 🔬).
* **Multi-part awareness:** the allocator handles one *logical part* (e.g. A1 + B1). Other parts on the same units are subtracted from the voice budget using the shared `NoteTracker`.

### 4.2 Motion pipeline

```text
BMI270 @100 Hz (Sensor task, Core 0)
  → accel → pitch/roll angles (atan2), gyro-assisted complementary filter (α = 0.98)
  → MotionEvent{pitch, roll, t} → qMotion (depth 4, overwrite)
MidiEngine (Core 1) @100 Hz:
  angle → normalised x (dead zone ±4°, range ±35°, curve) → destination
     CC 1 / CC 11 / pitch bend → channel message to selected unit(s)
     FX macro → reuses idea 04 macro engine (ceiling-aware)
  dedupe + coalesce
```

* **Hold latch** (`SPACE`) freezes the outputs. **Auto-return** springs pitch bend back to centre when the device is level.
* Power: the IMU runs only while the expander app (or an app using motion) is active.

### 4.3 Storage

`/fmputer/maps/expander-*.fmmap.json` stores mode, allocation policy, stack settings and IMU mappings, and can be recalled from scenes (idea 02).

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-1** | Cardputer keyboard piano + STACK mode (A + B unison/octave) | Play stacked notes, no stuck notes on rapid playing |
| **MVP-2** | POLY-CHAIN allocator with soft voice model; visual voice meters | Hold a 30-note sustained cluster with no audible steals |
| **v0.5** | FM-1 A keys as controller; latency calibration | A+B chords sound simultaneous (< 5 ms skew after calibration) |
| **v0.7** | IMU mapping: CC 1/11/bend/FX macro, hold, calibration | |
| **v1.0** | Split-stereo helper (auto pan A=L, B=R via CC 10 if supported, probe P7), velocity-from-tilt, scene integration | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| The FM-1's internal stealing differs from the model | Conservative model (assume a longer release); optional "max 18 voices per unit" headroom |
| BLE skew between units makes chords flam | Latency calibration; USB-hub mode; strum floor kept at ≥ 1 ms (also avoids the note-burst pause) |
| Detune via pitch bend conflicts with player bends | Detune offset added to bend in the engine; bend range managed per part |
| IMU drift / noise | Complementary filter, dead zone, recalibrate key |
