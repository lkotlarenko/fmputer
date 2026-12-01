# Idea #1: Twin-FM Pocket Groovebox

> A 16-track step-sequencer and tracker hybrid on the Cardputer-Adv that drives **both FM-1s as one 40-voice, 16-part FM instrument**. Each FM-1 contributes 8 multitimbral parts.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#1** of 9: **34 / 40** |
| **Devices** | Cardputer-Adv + FM-1 A + FM-1 B (both stock V16) |
| **Scores** | Musical Impact 5 (×3) · Hardware Synergy 5 (×2) · Feasibility 3 (×2) · Build Time 3 |
| **Build order** | 3rd (after [#4 TiltFX](04-tiltfx-imu-controller.md) and [#8 Switchboard](08-midi-switchboard.md), whose `lab-core` it reuses) |
| **Est. effort** | 14–18 evenings |

**Why it ranks #1.** V16 made each FM-1 an 8-part, 20-voice multitimbral synth, but its own sequencer is driven from 27 small silicone keys and a 1.54" screen. The Cardputer adds a real keyboard, a sharper interface, SD storage and a deterministic dual-port clock. Together you get a pocket FM groovebox no single device can be: 16 independent parts, two FX chains, per-step parameter locks, and song mode. It scores less than 5 on Feasibility only because the sequencer UI and storage are real work.

---

## 2. Hardware Setup & Connections

**Topology:** [T2 Dual TRS](../docs/connection-topologies.md#2-t2-dual-trs-uart-wired-trio) for the MVP, upgraded to [T4 Hybrid](../docs/connection-topologies.md#4-t4-hybrid-wired--wireless-recommended-trio) in Polish (live recording from FM-1 keys over BLE).

| Item | Detail |
|---|---|
| MIDI-2OUT board | On EXT: G13 → Jack A, G15 → Jack B, 5 V buffered ([HW ref §4.3](../docs/hardware-reference.md#43-dual-independent-outputs-recommended-for-the-trio)) |
| Cables | 2 × 3.5 mm TRS↔TRS stereo |
| FM-1 config | **Plan A (mirrored)**: Voice 1–8 → ch 1–8, Effect Ch = 16, ARP/SEQ Sync = On |
| Audio | Both FM-1 outputs into a small mixer ([T6](../docs/connection-topologies.md#6-t6-hybrid-audio-routing)) |
| Optional | Unit 8Encoder on Grove (`Wire1`) for 8 hands-on knobs |

```
  Cardputer-Adv ── EXT ── MIDI-2OUT ──┬── TRS A ──► FM-1 A  (tracks A1–A8 → ch 1–8, FX ch 16)
                                      └── TRS B ──► FM-1 B  (tracks B1–B8 → ch 1–8, FX ch 16)
                  (Polish) BLE A/B ◄── FM-1 key notes for live recording
```

---

## 3. Core Features & User Workflow

### 3.1 Data model

| Level | Contents |
|---|---|
| **Project** | BPM, swing, 16 track configs, 16 patterns, song chain, FX snapshots |
| **Track** (16) | Device (A/B), MIDI channel, length 1–64, clock division (1/4…1/32, triplets), default velocity/gate, mute/solo, transpose, Program (PC) |
| **Pattern** (16 per project) | 16 tracks × up to 64 steps |
| **Step** (6 bytes) | note (0–127, 0xFF = empty), velocity, gate (1/16 step units), ratchet (1–4), micro-timing (−12…+12 ticks @ 96 PPQN), p-lock slot index |
| **P-lock** | Per-step override of one CC (any profile CC: FX, CC11 expression, CC1 mod) |
| **FX lane** (2 per device) | 64-step automation of any FX CC, interpolated or stepped |

### 3.2 Views (Fn + number)

| View | Shows | Main keys |
|---|---|---|
| **Fn+1 GRID** | 16 steps of the selected track (4 pages for 64 steps), playhead, p-lock dots | Step keys toggle, `Fn+,` / `Fn+/` page, `Fn+;` / `Fn+.` track |
| **Fn+2 TRACKER** | Vertical tracker: rows = steps, columns = 4 tracks (note, vel, fx) | Piano keys enter notes, `Del` clears, `Tab` next column |
| **Fn+3 MIXER** | 16 strips: CC11 level, mute, solo, PC number | `1–8` select strip (`Shift` = device B), arrows adjust |
| **Fn+4 FX** | Both FM-1 FX chains: on/off + 3 params × 6 effects, scaled to the real ranges | Arrows move, `Enter` toggles switch CCs |
| **Fn+5 SONG** | Pattern chain (up to 64 entries × repeat count) | `Enter` insert, `Del` remove |
| **Fn+6 PROJECT** | Load/save/new, BPM, swing, clock output on/off per port | |

### 3.3 Keyboard map (GRID view, STEP mode)

```
 Row 1:  `  1  2  3  4  5  6  7  8  9  0  -  =  Del      1–8 select track (Shift+1–8 = device B) · -/= BPM ∓ · Del clear step
 Row 2:  Tab Q  W  E  R  T  Y  U  I  O  P  [  ]  \       Q–I = steps 1–8   · [ ] pattern ∓ · \ copy
 Row 3:  Fn Sh A  S  D  F  G  H  J  K  L  ;  '  Ent      A–K = steps 9–16  · ' paste · Enter = PLAY/STOP
 Row 4:  Ctl Opt Alt Z  X  C  V  B  N  M  ,  .  /  Spc   Z = vel · X = gate · C = ratchet · V = micro · B = p-lock · Space = hold-to-preview
```

- **Tab** toggles **STEP mode** (toggle keys) and **NOTE mode** (tracker piano: `Z S X D C V G B H N J M` = C…B, `Q 2 W 3 E R 5 T 6 Y 7 U` = next octave).
- **Hold a step key + arrows** edits that step's note and velocity. **Hold a step + B + arrows** sets a p-lock.
- **G0 button** = panic (all notes off on 32 channels, Stop).
- **Live record** (Polish): `Ctrl+Enter` arms recording. Notes from the FM-1 keys arrive over BLE and are quantized into the selected track.
- **FM-1 key-LED cursor** (Polish): the playhead is mirrored onto each FM-1's 27 key LEDs by sending notes 0–26 on the Effect channel (V16 feature). The synth becomes a step display.

### 3.4 Typical session

1. `Fn+6` → New project → BPM 112.
2. Track A1 (ch 1) = kick-like FM perc. Program it with Z/X/C step edits.
3. Tracks A2–A4 = hats/snare/bass on FM-1 A. Tracks B1–B4 = pads, lead and arp on FM-1 B.
4. `Fn+4`: FM-1 A gets distortion + filter, FM-1 B gets reverb + chorus. Draw an FX lane: cutoff ramp over 64 steps on B.
5. Chain patterns in SONG view → `Enter` to play → save to `/lab/projects/twinfm/<name>/`.

---

## 4. Technical Architecture

### 4.1 Stack

| Layer | Choice |
|---|---|
| Framework | PlatformIO + Arduino-ESP32 2.0.x (M5Stack-recommended platform), ESP-IDF APIs where needed (`gptimer`, `uart`) |
| Libraries | `M5Cardputer` (M5Unified/M5GFX), `lab-core` (from #8), `ArduinoJson` 7, `SdFat` |
| BLE (Polish) | `NimBLE-Arduino` 2.x, 2 central links |

### 4.2 Timing engine

- **Master tick**: `gptimer` alarm at 96 PPQN (5.208 ms @ 120 BPM), reloaded on BPM change at the next tick.
- ISR does only `xTaskNotifyFromISR(seq_task)`. `seq_task` (core 1, prio 22):
  1. Every 4th tick: inject `F8` into **both** port queues **first**.
  2. Evaluate due events for 16 tracks (division, swing, micro-timing offsets) from the **active pattern buffer**.
  3. Push note-on/note-off/CC bytes into per-port lock-free ring buffers, then call `uart_write_bytes` (non-blocking, 1 KB TX buffer).
  4. Note-offs are scheduled in a 64-entry min-heap keyed by tick.
- **Bandwidth budget per port** (31 250 bps = 3125 B/s): worst case of 8 tracks × 4-voice chord on one step = 32 note-ons ≈ 64 B with running status ≈ 20 ms burst. Spread chord notes ≥ 1 tick apart, or accept the strum. Clock = 48 B/s @ 120 BPM. FX lanes are rate-limited to 1 CC per lane per tick, sent only when the value changes.
- **Swing**: delay even 16ths by `swing × 12 ticks`.
- **Start**: `FA` on both ports at bar 1, then the first `F8` exactly one tick later. Because the FM-1 treats **Continue as Start**, "resume" always restarts from the bar.

### 4.3 Memory & storage (no PSRAM)

| Item | Size |
|---|---|
| Step | 6 B |
| Pattern (16 tracks × 64 steps) | 6 KB |
| Resident: playing + queued + edit buffer | 18 KB |
| Full project on SD (16 patterns) | ~100 KB binary + JSON metadata |

- Patterns stream from SD. The next pattern in the song chain is **preloaded by `storage_task` (core 0) one bar ahead** and swapped atomically at the bar line.
- File layout: `/lab/projects/twinfm/<name>/project.json` (tracks, BPM, song, FX snapshot) + `patterns.bin` (16 × 6 KB, fixed offsets, so you can rewrite one pattern in place).
- Saves: write `patterns.tmp` → `rename`. Never save during playback unless the user asks (the save queues for the next stop).

### 4.4 Task map

| Task | Core | Prio | Job |
|---|:--:|:--:|---|
| `seq_task` | 1 | 22 | Tick processing, MIDI byte generation |
| `ui_task` | 1 | 5 | 30 fps sprite render from a state snapshot |
| `input_task` | 0 | 10 | TCA8418 FIFO → key events queue |
| `storage_task` | 0 | 3 | Preload/save |
| NimBLE + `ble_rx` | 0 | lib/12 | (Polish) live note input → quantizer |

UI ↔ engine: the UI sends **edit commands** (`SetStep{track, step, field, value}`) through a queue. The engine applies them between ticks. The UI never writes pattern memory directly.

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | Bring-up | MIDI-2OUT board works. Both FM-1s play test notes on ch 1–8. FX profile verified. |
| **M1** | Clock core (MVP) | 120 BPM clock on both ports. Both FM-1 SEQs stay locked for 10 min. BPM changes glitch-free. |
| **M2** | One-track sequencer | Hard-coded 16-step pattern on A1 plays in time. Note-off heap works with no stuck notes. |
| **M3** | 16 tracks, 2 ports | All 16 tracks with per-track channel/device/length. Polymeter lengths work. Mute/solo. |
| **M4** | GRID UI + STEP/NOTE entry | Program a beat entirely from the Cardputer keyboard |
| **M5** | Save/Load | Projects persist on SD. Pattern preload switching at bar lines without timing hiccups (measure with a logic analyzer or a second device). |
| **M6** | Step parameters | Velocity, gate, ratchet, micro-timing, PC per track |
| **M7** | P-locks + FX lanes | Per-step CC locks. Two FX lanes per device, profile-driven and scaled. |
| **M8** | MIXER + FX views | Live mixing with CC11 per part and FX chains per device |
| **M9** | Song mode | Pattern chain with repeats. Queued pattern switching. |
| **M10** | TRACKER view | Vertical tracker editing of 4 tracks at once |
| **M11** | Polish: live record (T4) | FM-1 keys over BLE recorded quantized into tracks |
| **M12** | Polish: LED cursor, undo, copy/paste, knob unit | Playhead on the FM-1 key LEDs. 16-level undo. Unit 8Encoder mapped to the current view. |

**Open questions to resolve in M0:** default per-Voice channels on your units (documentation is missing, so set them manually). Whether the FM-1's internal SEQ should run synced too, or stay stopped. (Keep it stopped. The Cardputer sequences everything. Sync On only matters for ARP.)
