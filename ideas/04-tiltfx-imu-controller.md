# Idea #4: TiltFX, an IMU Tilt & Gesture FX Controller

> Hold the Cardputer like a game controller. Tilt to sweep the FM-1's filter, roll into reverb, shake for delay bursts, flick to toggle effects. The quickest way to make the FM-1's effect chain expressive, and a weekend build.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#4** of 9: **32 / 40** |
| **Devices** | Cardputer-Adv + 1 FM-1 (stock V16). Both FM-1s in Polish. |
| **Scores** | Musical Impact 3 (×3) · Hardware Synergy 4 (×2) · Feasibility 5 (×2) · Build Time 5 |
| **Build order** | **1st**: the quick win that builds `lab-core`'s BLE, profile, input and UI modules |
| **Est. effort** | 3–5 evenings |

**Why it ranks #4 (and is built first).** It's mostly well-trodden code (NimBLE client, BMI270 via M5Unified, a mapping layer) with no soldering and no tight clock, so it's the most feasible project. It ties #3 on score but loses the tie on Musical Impact: it adds expression rather than composition. Its real value is as the **foundation**. Everything learned here (BLE central, FX CC scaling, profile JSON, UI kit) carries into every other project.

---

## 2. Hardware Setup & Connections

| Item | Detail |
|---|---|
| Topology | [T1 Duo BLE](../docs/connection-topologies.md#1-t1-duo-ble-one-fm-1-wireless). No cables. |
| FM-1 config | Effect Ch = 16 (or keep the default 2 and set it in `config.json`). Bluetooth on, not connected to a phone. |
| Polish | [T3 Dual BLE](../docs/connection-topologies.md#3-t3-dual-ble-central-wireless-trio). Each gesture axis can target either FM-1. |
| Optional | TRS out for a wired, lower-latency variant |

---

## 3. Core Features & User Workflow

### 3.1 Gesture vocabulary

| Gesture | Sensor math | Default target (stock V16) |
|---|---|---|
| **Roll** (tilt left/right) | atan2(ay, az), complementary-filtered with gyro X | Filter cutoff (CC72, 0–107) |
| **Pitch** (tilt toward/away) | atan2(−ax, √(ay²+az²)) | Reverb mix (CC77, 0–100) |
| **Twist** (yaw rate) | gyro Z integrated, leaky | Phaser freq (CC91, 0–100) |
| **Shake** | high-pass accel magnitude > threshold for > 80 ms | Delay burst: Delay on + decay 85 + mix 70 for 1 beat, then restore |
| **Flick** (sharp roll impulse) | gyro X peak > 400 °/s | Toggle the distortion switch (CC82) |
| **Tap** (on the case) | accel spike < 30 ms | Tap tempo for the delay-rate mapping |

### 3.2 Modes

| Mode | Behaviour |
|---|---|
| **Hold-to-engage** (default) | Hold `Space`: the current orientation becomes zero (relative mode). Release: the CC stays (latch) or springs back (spring), selectable per axis. |
| **Always-on** | Absolute angles, calibrated "flat on table" = neutral |
| **XY pad (no IMU)** | Arrow keys move the crosshair, for tabletop use |

### 3.3 Screen

```
 ┌──────────────────────────────────────────────┐
 │ TiltFX ● FM-1 A  BLE 11ms   Preset 2: DUBBY  │
 │   ┌─────────────────┐  CUT  ████████░░  86  │
 │   │        ·        │  REV  ███░░░░░░░  31  │
 │   │      ──┼──  ◉   │  PHA  █████░░░░░  52  │
 │   │        ·        │  DLY  [burst ready]   │
 │   └─────────────────┘  DST  OFF   SPACE=hold │
 └──────────────────────────────────────────────┘
```

### 3.4 Keys

| Key | Action |
|---|---|
| `Space` (hold) | Engage |
| `1`–`8` | Mapping presets (stored on SD) |
| `Q W E R T Y` | Momentary toggles: Filter, Reverb, Delay, Distortion, Chorus, Phaser on/off (CC70/74/78/82/86/90) |
| `A S D` | Filter type LPF / BPF / HPF |
| `Fn+;` `Fn+.` `Fn+,` `Fn+/` | XY pad / edit fields |
| `M` | Mapping editor: axis → target CC, range min/max, curve (lin/exp/log), invert, smoothing |
| `C` | Calibrate flat |
| `G0` | Panic: all effects to the preset's "safe" values |

---

## 4. Technical Architecture

### 4.1 Pipeline

```
 BMI270 @ 200 Hz ─► input_task (I²C owner, core 0)
                     │  M5.Imu.update(); getAccel/Gyro
                     ▼
               orientation filter (complementary α=0.98) + gesture detectors
                     ▼  (queue, 100 Hz decimated)
               map_task (core 1): axis → curve → range scale (profile max) → hysteresis
                     ▼  only changed values, ≤ 50 Hz per CC
               ble_tx_task (core 0): coalesce 5 ms → one BLE write → FM-1
```

### 4.2 Key details

- **Scaling**: `profiles` gives each target's max (107, 100, 10, 2 or 1). Map to the real range **before** quantizing, so the full physical tilt covers the full parameter range ([HW ref §8.4](../docs/hardware-reference.md#84-value-scaling-quirk-dead-zone)).
- **Hysteresis**: only send if `|new − last| ≥ 1` *and* the value has been stable for one 10 ms frame. That stops jitter flooding at angle boundaries.
- **BLE**: one central link, MTU 247, interval 7.5–15 ms. Write without response. Up to ~6 CCs per packet with running status.
- **Restore logic**: the shake burst saves the previous delay CC values and restores them after one beat (uses tap tempo or a default of 120 BPM).
- **Libraries**: `M5Cardputer` (M5Unified IMU), `NimBLE-Arduino` 2.x, `ArduinoJson`.

### 4.3 Tasks

| Task | Core | Prio |
|---|:--:|:--:|
| `input_task` (keys + IMU 200 Hz) | 0 | 10 |
| `map_task` | 1 | 15 |
| `ble_tx_task` | 0 | 12 |
| `ui_task` (30 fps) | 1 | 5 |

### 4.4 Storage

```
/lab/tiltfx/presets/1.json … 8.json
{ "name":"DUBBY", "engage":"hold",
  "axes": { "roll":  {"dev":"A","cc":"Cutoff",   "min":10,"max":107,"curve":"exp","mode":"latch"},
            "pitch": {"dev":"A","cc":"Rev Mix",  "min":0, "max":80, "curve":"lin","mode":"spring"},
            "twist": {"dev":"A","cc":"Pha Freq", "min":0, "max":100,"curve":"lin","mode":"latch"} },
  "shake": {"dev":"A","action":"delayBurst"}, "flick": {"dev":"A","action":"toggle:Dist On"} }
```

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Hello Cardputer-Adv | Display, keys (TCA8418) and IMU readings on screen. I²C scan shows 0x18/0x34/0x68(9). |
| **M1** | BLE central (MVP) | Scan by MIDI service UUID, connect, send a CC on keypress. Auto-reconnect works. |
| **M2** | Roll → cutoff | Smooth filter sweep with scaling and hysteresis. Measured CC rate ≤ 50 Hz. |
| **M3** | All axes + engage modes | Roll/pitch/twist, hold/latch/spring, calibration |
| **M4** | Gestures | Shake burst with restore. Flick toggle. Tap tempo. |
| **M5** | Presets + mapping editor | 8 presets on SD, editable on device |
| **M6** | Profile-driven targets | All targets resolved by name from `fm1-stock-v16.json`. Swapping in `fm1-open-v14.json` works. |
| **M7** | Polish: dual FM-1 (T3) | Each axis targets A or B. Second BLE link. Latency/jitter shown in the header. |
| **M8** | Polish: extraction | BLE, profile, input and UI modules moved into `lab-core` for reuse by #8 and beyond |
