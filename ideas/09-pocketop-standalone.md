# Idea #9: PocketOp, a Standalone Cardputer FM Synth & Tracker

> The Cardputer-Adv on its own. A 4-operator FM synth plus SD-sample drums rendered through its **ES8311 codec**, sequenced by a 4-track pocket tracker. Use it as a sketchpad on the go. When the FM-1s come out, any track can switch to an external MIDI output, so ideas move straight into the trio rig.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#9** of 9: **22 / 40** |
| **Devices** | Cardputer-Adv only (optionally + FM-1s via TRS/BLE) |
| **Scores** | Musical Impact 3 (×3) · Hardware Synergy 2 (×2) · Feasibility 3 (×2) · Build Time 3 |
| **Build order** | 9th (independent: start whenever you want a DSP project) |
| **Est. effort** | 14–18 evenings (MVP synth + tracker ≈ 8) |

**Why it ranks #9.** It's the only project that works with nothing else in your bag, and it's a great DSP learning project. But it doesn't use the FM-1s, the source of this lab's synergy, and a 1 W speaker / no-PSRAM device can't match an FM-1's sound. It covers the "Cardputer standalone" category and doubles as a sketchpad that feeds [#1](01-twin-fm-groovebox.md) (the same step format, so patterns export directly).

---

## 2. Hardware Setup & Connections

| Mode | Setup |
|---|---|
| Standalone | Nothing: internal speaker (NS4150B, 1 W) or headphones (the speaker mutes on plug-in) |
| Hybrid | MIDI-2OUT board ([T2](../docs/connection-topologies.md#2-t2-dual-trs-uart-wired-trio)). Each track's output = internal / TRS A / TRS B / BLE. Cardputer audio into the mixer ([T6](../docs/connection-topologies.md#6-t6-hybrid-audio-routing)) as a third voice (e.g. drums from SD samples while the FM-1s play harmony). |

Audio path: ESP32-S3 I²S → ES8311 DAC (**DSDIN = G42**, SCLK G41, LRCK G43, no MCLK, so clock the codec from SCLK) → NS4150B amp / headphone jack. Codec config over I²C (G8/G9, 0x18).

---

## 3. Core Features & User Workflow

### 3.1 Sound engine

| Part | Spec |
|---|---|
| **FM voices** | 4 operators, 8 algorithms, per-op ratio/fine/level/ADSR, feedback on op 4, velocity → level. 6 voices of polyphony (stretch: 8). |
| **Drum sampler** | 8 one-shot slots from `/lab/pocketop/kits/<kit>/*.wav` (16-bit mono, ≤ 1 s each, loaded into RAM: 8 × 32 KB @ 16 kHz = 256 KB is too much without PSRAM, so use **8 × 16 KB** (≈ 0.5 s @ 16 kHz), or stream from SD with a 2-buffer cache) |
| **FX** | One stereo-ish delay (≈ 300 ms @ 22 kHz mono = 13 KB) + soft-clip drive + 1-pole LP/HP filter |
| **Rate** | 22.05 kHz or 32 kHz, 16-bit. Pick per CPU headroom. |
| **Stretch: DX7 mode** | 6-op playback of `.syx` voices (the same banks as your FM-1s) at 4 voices. A CPU estimate is in §4.2. |

### 3.2 Tracker

- 4 tracks × 64-row patterns, 16 patterns, song chain. **Step format identical to [#1](01-twin-fm-groovebox.md)** (6 bytes: note, vel, gate, ratchet, micro, lock).
- Columns per track: note, instrument, velocity, FX command (e.g. `Cxx` cutoff, `Rxx` retrigger, `Pxx` pitch slide).
- Track output assignable: internal engine / TRS A / TRS B / BLE A / BLE B.

### 3.3 Keys

| Key | Action |
|---|---|
| `Z S X D C V G B H N J M` / `Q 2 W 3 E R 5 T 6 Y 7 U` | Piano (two octaves, standard tracker layout) |
| `Fn+;` `Fn+.` `Fn+,` `Fn+/` | Cursor |
| `Tab` | Next column/track |
| `Enter` | Play/stop · `Ctrl+Enter` play from the cursor row |
| `Del` | Clear cell · `-`/`=` octave ∓ |
| `Fn+1…4` | Screens: PATTERN, SONG, INSTRUMENT (FM op editor), KIT |
| `Opt` + piano | Audition without entering |
| `G0` | Panic / stop |

### 3.4 Screens

PATTERN (8 rows visible × 4 tracks on 240 × 135, 6 × 8 px font), SONG (chain), INSTRUMENT (4 op columns with ADSR mini-graphs and algorithm diagram), KIT (sample slots, pitch, decay, level).

---

## 4. Technical Architecture

### 4.1 Audio pipeline

```
 audio_task (core 1, prio 23) ── renders 128-sample blocks ──► I²S DMA (4 × 128 × 16-bit)
     ▲                                                          │
     │ sample counter = master clock                            ▼
 seq events scheduled by sample index                        ES8311 → amp / phones
```

- **The sample clock is the sequencer clock.** Events are scheduled by sample index inside each block, so internal-engine timing is sample-accurate. External MIDI events are emitted from the same counter. TRS timing is ±1 block (≈ 4–6 ms), or use a gptimer for MIDI-only tracks.
- **Codec init**: either `M5.Speaker` (M5Unified handles the ES8311 + amp enable, which isn't documented on the pin table) streaming via `playRaw` with double buffers, **or** ESP-IDF `i2s_std` + `esp_codec_dev` (ES8311 driver) for full control. Start with M5Unified for bring-up and move to `i2s_std` if latency or control needs it.
- **Latency**: 4 buffers × 128 samples @ 32 kHz ≈ 16 ms.

### 4.2 CPU budget (ESP32-S3 @ 240 MHz, single core for audio)

| Load | Estimate |
|---|---|
| 1 FM operator-sample (sine LUT + phase acc + envelope, fixed point) | ~25–35 cycles |
| 4 ops × 6 voices × 32 000 Hz | 768 k op-samples/s ≈ 27 M cycles/s ≈ **11 %** of one core |
| DX7 stretch: 6 ops × 4 voices × 32 000 | 768 k op-samples/s, same ≈ 11 % (+ envelopes and LFO) |
| 8 sample voices + delay + mix | ≈ 5–8 % |
| Headroom target | Keep audio < 50 % of core 1 so UI rendering (also core 1, low prio) stays smooth |

Use the S3's single-precision FPU only for control-rate math. Keep the audio path in **Q15/Q31 fixed point** with a 1024-entry sine LUT and linear interpolation.

### 4.3 Memory (no PSRAM)

| Item | RAM |
|---|---|
| I²S DMA buffers | 1 KB |
| Delay line | 13–20 KB |
| Samples | ≤ 128 KB (8 × 16 KB) |
| Patterns (playing + edit) | 12 KB |
| Sine LUT | 2 KB |
| Display sprite 240×135×16-bit | 64 KB (or 8-bit palette sprite = 32 KB) |
| BLE (if enabled) | ~50–70 KB |

Total ≈ 270–300 KB. That's tight, so offer a **"no-BLE" build flag** and an 8-bit display sprite.

### 4.4 Tasks

| Task | Core | Prio |
|---|:--:|:--:|
| `audio_task` (render + sequencer) | 1 | 23 |
| `ui_task` | 1 | 4 |
| `input_task` | 0 | 10 |
| `midi_out_task` (hybrid) | 0 | 15 |
| `storage_task` | 0 | 3 |

### 4.5 Storage

```
/lab/pocketop/songs/<name>.json + patterns.bin   # same step format as twinfm
/lab/pocketop/instruments/*.json                 # 4-op patches
/lab/pocketop/kits/<kit>/*.wav                   # 16-bit mono WAV
```

Export: "Send to TwinFM" writes the patterns into `/lab/projects/twinfm/<name>/` with tracks mapped to FM-1 parts.

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Audio bring-up | A 440 Hz sine plays cleanly on the speaker and headphones at 32 kHz. Amp mute on headphone insertion confirmed. |
| **M1** | Mono 2-op FM voice (MVP) | Playable from the piano keys, with envelope, no clicks |
| **M2** | 4-op × 6-voice poly engine | 8 algorithms, voice stealing, measured CPU < 25 % |
| **M3** | Tracker core | 4 tracks, sample-accurate playback from the sample clock |
| **M4** | PATTERN UI + entry | Write a full loop on the device |
| **M5** | Drum sampler + kits from SD | 8 slots, pitch/decay |
| **M6** | INSTRUMENT editor + save/load | Patches and songs persist |
| **M7** | FX + song mode | Delay/drive/filter. Pattern chain. |
| **M8** | Hybrid outputs | Any track → TRS A/B or BLE. "Send to TwinFM" export. |
| **M9** | Stretch: DX7 mode | Play 6-op voices from `/lab/syx` (reuses the #2 codec + msfa-style engine), A/B against an FM-1 by ear |
