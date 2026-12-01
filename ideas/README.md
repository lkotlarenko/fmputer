# Project Index: Ranked Blueprints

> Nine standalone project blueprints for the Cardputer-Adv and two FM-1s, scored with one rubric. To start one, say **"Let's build Idea #X"**. Each file has milestones from MVP to Polish.
>
> Navigation: [README](../README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Connection Topologies](../docs/connection-topologies.md)

---

## Scoring rubric

| Criterion | Weight | 1 means… | 5 means… |
|---|---|---|---|
| **Musical Impact (MI)** | ×3 | A utility you rarely play with | Changes how you make music. You'll gig with it. |
| **Hardware Synergy (HS)** | ×2 | Uses one device superficially | Uses each device's unique strengths (FM-1 multitimbral/FX/SysEx, Cardputer keyboard/IMU/SD/BLE) |
| **Feasibility (F)** | ×2 | Many unknowns, hard real-time, custom hardware | Well-trodden libraries, few unknowns |
| **Build Time (BT)** | ×1 | > 30 evenings | ≤ 5 evenings (one evening ≈ 2–3 h) |

**Total = 3·MI + 2·HS + 2·F + BT → max 40.** Ties go to the higher Musical Impact.

---

## Ranked comparison matrix

| Rank | Project | Setup | Topology | MI | HS | F | BT | **Score** | Est. evenings | **Build order** |
|:--:|---|---|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | [**Twin-FM Pocket Groovebox**](01-twin-fm-groovebox.md): 16-track step/tracker hybrid driving both FM-1s | Trio | T2 → T4 | 5 | 5 | 3 | 3 | **34** | 14–18 | 3 |
| 2 | [**SyxLab**](02-syxlab-patch-librarian.md): DX7 `.syx` librarian, mutator, breeder and morpher | Duo | T1 / T5 | 4 | 5 | 4 | 3 | **33** | 11–14 | 4 |
| 3 | [**Euclid-16**](03-euclidean-polymeter-macro.md): Euclidean polymeter sequencer + macro-modulation workstation | Trio | T2 / T4 | 5 | 4 | 3 | 3 | **32** | 11–14 | 5 |
| 4 | [**TiltFX**](04-tiltfx-imu-controller.md): IMU tilt/gesture controller for the FM-1 FX chain | Duo | T1 | 3 | 4 | 5 | 5 | **32** | 3–5 | **1** |
| 5 | [**Split-Brain Live Rig**](05-split-brain-live-rig.md): FM1 Open drums/bass + stock poly FM, Cardputer as conductor | Trio | T4 | 5 | 5 | 2 | 2 | **31** | 19–25 | 7 |
| 6 | [**Chord & Arp Companion**](06-chord-arp-companion.md): scale-locked chord pads, strum, arp, auto-harmonize FM-1 keys | Duo | T1 | 4 | 3 | 4 | 4 | **30** | 7–10 | 6 |
| 7 | [**Twin-Firmware Generative Pair**](07-twin-firmware-generative-pair.md): AMB-1/Tuna on both FM-1s, room-reactive conductor | Dual FM-1 (+opt. Cardputer) | T3 / T6 | 4 | 3 | 3 | 5 | **29** | 3–5 | 8 |
| 8 | [**MIDI Switchboard**](08-midi-switchboard.md): BLE/TRS/USB router, monitor and clock hub. Becomes the shared `lab-core` library. | Trio utility | T4 + USB device | 2 | 5 | 4 | 4 | **28** | 6–9 | **2** |
| 9 | [**PocketOp**](09-pocketop-standalone.md): standalone Cardputer FM synth + tracker with an ES8311 audio engine | Single device | none (opt. T2) | 3 | 2 | 3 | 3 | **22** | 14–18 | 9 |

### Coverage check

| Category requested | Projects |
|---|---|
| Full trio (Cardputer + both FM-1s) | #1, #3, #5, #8 |
| Duo (Cardputer + one FM-1) | #2, #4, #6 |
| Single device / standalone / dual FM-1 custom firmware | #7 (dual FM-1 firmware setup), #9 (Cardputer standalone) |

---

## Recommended build order (and why it differs from rank)

Rank says **which project is best once finished**. Build order says **what to build first so each project reuses the last one's work**.

```
 ①  TiltFX (#4) ─────────── BLE central, FX-CC profile, IMU pipeline, UI skeleton
      │                                                                (3–5 evenings: quick win)
 ②  MIDI Switchboard (#8) ── MIDI-2OUT board, dual BLE, clock engine, router → lab-core library
      │
 ③  Twin-FM Groovebox (#1) ─ sequencer engine, pattern storage, 16-track UI   ← flagship
      │
 ④  SyxLab (#2) ──────────── VCED/VMEM codec, SysEx pacing, (USB host spike)
      │
 ⑤  Euclid-16 (#3) ───────── reuses the #1 engine, adds generators and macro LFOs
      │
 ⑥  Chord & Arp (#6) ─────── voicing engine (reused by #5)
      │
 ⑦  Split-Brain (#5) ─────── combines #1 + #6 + an FM1 Open profile
      │
 ⑧  Generative Pair (#7) ─── firmware flashing, conductor mode (low code, after you trust the rig)
      │
 ⑨  PocketOp (#9) ────────── audio engine (independent. Start any time you want a DSP project.)
```

**Want something playable this weekend?** Build #4 TiltFX. **Want the flagship fastest?** Build #8 (milestones M1–M3 only), then #1.

---

## Shared foundation: `lab-core`

Every project uses the same few modules. Build them once (mostly in #4 and #8) and reuse them as a PlatformIO library under [`firmware/lib/lab-core/`](../firmware/README.md) when coding starts:

| Module | Responsibility | First built in |
|---|---|---|
| `transport_trs` | UART1/UART2 @ 31 250, per-port queue, real-time byte injection, SysEx pacing | #8 |
| `transport_ble` | NimBLE central, ≤ 2 links, BLE-MIDI packetizer/parser, coalescing, auto-reconnect | #4 → #8 |
| `transport_usb` | USB device MIDI (to DAW). USB host MIDI (experimental). | #8 / #2 |
| `clock` | gptimer 96 PPQN master, 24 PPQN out, swing, start/stop, external-sync follower | #8 |
| `router` | `(device, part) → (port, channel)` mapping, one transport per traffic class | #8 |
| `profiles` | Load `/lab/profiles/*.json`. CC lookup by name. Value scaling (§8.4). | #4 |
| `ui_kit` | 240×135 sprite renderer, list/grid/knob widgets, Fn-arrow navigation, toast messages | #4 |
| `input` | TCA8418 key events + BMI270 samples, one I²C owner task | #4 |
| `storage` | Low-priority SD writer, JSON config, atomic save (write tmp → rename) | #8 |

### Standard FreeRTOS layout (all trio projects)

| Task | Core | Priority | Period / trigger | Notes |
|---|:--:|:--:|---|---|
| `clock_isr` → `seq_task` | 1 | 22 | gptimer every 96-PPQN tick (5.2 ms @ 120 BPM) | Computes events, writes straight to UART TX buffers. No allocation, no SD, no logging. |
| `midi_out_task` | 1 | 20 | queue | Drains per-port queues, enforces SysEx pacing |
| `ui_task` | 1 | 5 | 33 ms | Renders from a **snapshot** of state (double-buffered struct, swapped atomically) |
| `input_task` | 0 | 10 | TCA8418 INT + 200 Hz IMU | Sole owner of I²C0 |
| NimBLE host | 0 | (lib) | | Wi-Fi off |
| `ble_tx_task` | 0 | 12 | 5 ms coalesce window | One buffer per link |
| `storage_task` | 0 | 3 | queue | Pattern streaming, saves |

---

## Before any project: one-time checklist

1. Update both FM-1s to **stock V16** and label them **A** and **B**.
2. Set up the channel plan ([Topologies §8](../docs/connection-topologies.md#8-fm-1-setup-checklist-per-unit)).
3. Build the MIDI-2OUT board ([HW ref §4](../docs/hardware-reference.md#4-midi-out-from-a-33-v-esp32-s3-trs-type-a)). Needed by #1, #3, #5, #8 (optional for the rest).
4. Run the [FX CC verification script](../docs/hardware-reference.md#85-two-minute-verification-script-run-once-per-firmware) and commit the profile JSON.
5. Format a microSD card FAT32 and copy [`sd-card/lab/`](../sd-card/README.md) to its root ([Topologies §7](../docs/connection-topologies.md#7-device-profile-files-on-microsd)).
