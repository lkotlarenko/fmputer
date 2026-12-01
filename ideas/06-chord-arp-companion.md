# Idea #6: Chord & Arp Performance Companion

> Turn the Cardputer's 56 keys into a scale-locked chord instrument. Every key is a harmonically correct chord with smooth voice-leading, played as block chords, strums or arps on an FM-1. It can also listen to the FM-1's own keys over BLE and **harmonize every note you play**.
>
> [← Project index](README.md) · [Hardware Reference](../docs/hardware-reference.md) · [Topologies](../docs/connection-topologies.md)

---

## 1. Concept & Rank Summary

| | |
|---|---|
| **Rank** | **#6** of 9: **30 / 40** |
| **Devices** | Cardputer-Adv + 1 FM-1 (stock V16). The second FM-1 is an optional bass layer. |
| **Scores** | Musical Impact 4 (×3) · Hardware Synergy 3 (×2) · Feasibility 4 (×2) · Build Time 4 |
| **Build order** | 6th (its voicing engine is reused by [#5](05-split-brain-live-rig.md)) |
| **Est. effort** | 7–10 evenings |

**Why it ranks #6.** It's highly playable and teaches harmony, and it's fairly easy (no multi-track storage, soft real-time). Hardware Synergy is a 3 because it uses the FM-1 mainly as a sound module. The auto-harmonize mode (FM-1 keys → Cardputer → richer chords back to the FM-1) and V16's external-note ARP lift it above a generic chord app.

---

## 2. Hardware Setup & Connections

| Item | Detail |
|---|---|
| Topology | [T1 Duo BLE](../docs/connection-topologies.md#1-t1-duo-ble-one-fm-1-wireless) (bidirectional: needed for auto-harmonize). Optional single TRS port for lower-latency output. |
| FM-1 config | Voice 1 (ch 1) = chord sound · Voice 2 (ch 2) = harmony layer for auto-harmonize · Voice 3 (ch 3) = arp sound with the FM-1 **ARP on** (V16 accepts external notes) · Effect Ch 16 |
| Optional | FM-1 B on TRS B as a bass voice (root notes, one octave down) |

> ❓ **Local control**: the FM-1 has no documented Local Off, so in auto-harmonize mode the key you press also sounds on the FM-1's currently selected part. Route harmony to a **different** Voice/channel than the one the keys play, and voice the harmony **without** the played note to avoid doubling.

---

## 3. Core Features & User Workflow

### 3.1 Chord grid

```
                     I     ii    iii   IV    V     vi    vii°  │ extra keys
 Row 1 (1 2 3 4 5 6 7):   7th chords on each degree          │ 8 9 0 - = : sus2 · sus4 · add9 · 6 · 9
 Row 2 (Q W E R T Y U):   triads on each degree              │ I O P [ ] : bVI · bVII · iv · II7 · V/V (borrowed)
 Row 3 (A S D F G H J):   triads, alternate inversion        │ K L ; '   : voicing style ◄ ► · register ▼ ▲
 Row 4 (Z X C V B N M):   bass root only (to FM-1 B / ch 4)  │ , . /     : strum ↓ · strum ↑ · arp latch   Space = hold
```

- Key and scale: major, natural/harmonic/melodic minor, dorian, mixolydian, lydian, phrygian, pentatonic, blues. `Fn+K` cycles the key, `Fn+M` cycles the mode.
- **Voice-leading**: each new chord picks the inversion/octave that minimizes total semitone movement from the last chord (keeping notes inside a register window, C3–C5 by default).
- **Voicing styles**: close, open (drop-2), spread (root low + upper structure), shell (1-3-7), quartal.
- **Modifiers while holding a chord key**: `Shift` = minor↔major swap, `Ctrl` = add 9, `Opt` = sus4, `Alt` = add the bass note on FM-1 B.

### 3.2 Playing modes

| Mode | Behaviour |
|---|---|
| **Block** | All notes together, velocity from the profile setting (or IMU pitch angle as "dynamics") |
| **Strum** | Notes spread 5–80 ms apart. Direction by key (`,` down / `.` up) or alternating. |
| **Internal Arp** | Up, down, up-down, random, as-played, converge. 1–4 octaves, rate 1/4–1/32 + triplets, gate, swing. Clocked by the internal BPM (or ext clock in the trio). |
| **FM-1 Arp** | Send held chord notes on ch 3. The FM-1's own V16 ARP plays them, and you shape the arp on the FM-1's knobs. |
| **Auto-harmonize** | Each note from the FM-1 keys (BLE ch 1) is analysed as a scale degree → the matching chord (minus the played note) is sent to Voice 2 |
| **Progression record** | `Ctrl+Enter` records chord changes to a 1–8 bar loop that plays back in time. Up to 8 stored progressions. |

### 3.3 Screen

Header: key/mode, BPM, mode, BLE latency. Main: big chord name ("F#m7/A"), staff or piano-roll mini display of the voiced notes, voice-leading arrows from the previous chord. Footer: progression loop slots.

---

## 4. Technical Architecture

### 4.1 Modules

| Module | Job |
|---|---|
| `theory` | Scales (bitmasks over 12 semitones), degree → chord quality, chord naming, borrowed chords |
| `voicer` | Voice-leading search: candidate inversions × octaves, cost = Σ semitone moves + register penalty. ≤ 64 candidates, < 50 µs. |
| `arp` | Pattern generators, latch/hold, clocked by `lab-core/clock` |
| `strum` | Schedules note-ons spaced in ms on the high-res timer |
| `harmonizer` | BLE note-in → degree → chord minus input note → send on ch 2. Tracks note-offs to release exactly what it started. |
| `prog_rec` | Bar-quantized chord-change recorder/looper |

### 4.2 Timing

- Soft real-time. Strum/arp events are scheduled on the `lab-core` clock (96 PPQN) plus an `esp_timer` for sub-tick strum offsets.
- **Note bookkeeping**: a per-channel active-note table (128 bits × 16 ch) makes key-up release exactly the notes that key-down sent, even after voicing or key changes, with no stuck notes.
- Auto-harmonize round trip: BLE in (≈ 10 ms) + processing (< 1 ms) + BLE out (≈ 10 ms) ≈ **20 ms**. Acceptable for pads and chords. For tight rhythmic playing use TRS out (one BLE hop ≈ 10 ms total).

### 4.3 Tasks

| Task | Core | Prio |
|---|:--:|:--:|
| `seq_task` (arp/strum/prog loop) | 1 | 20 |
| `ui_task` | 1 | 5 |
| `input_task` | 0 | 10 |
| NimBLE + `ble_rx` → harmonizer | 0 | 12 |

### 4.4 Storage

```
/lab/chordcomp/settings.json        # key, mode, voicing, arp settings, register window
/lab/chordcomp/progressions.json    # 8 progressions (degree, quality, bars, voicing)
```

---

## 5. Step-by-Step Build Milestones

| # | Milestone | Done when… |
|---|---|---|
| **M0** | `theory` + `voicer` unit tests (native env) | Correct chord names and voice-leading for test progressions (ii–V–I, I–vi–IV–V) |
| **M1** | Block chords over BLE (MVP) | Row 2 plays diatonic triads in C major on the FM-1. No stuck notes. |
| **M2** | Full grid + key/mode | 7ths, inversions, extensions, borrowed chords, modifiers |
| **M3** | Voicing styles + voice-leading | Smooth progressions. Register window respected. |
| **M4** | Strum + internal arp | All arp patterns, latch, swing |
| **M5** | FM-1 ARP feed | Held chords drive the FM-1's V16 ARP on ch 3 |
| **M6** | Auto-harmonize | FM-1 keys → harmonized chords on Voice 2, measured latency on screen |
| **M7** | Progression record/loop | 8 slots, bar-quantized, saved to SD |
| **M8** | Polish | IMU dynamics. Bass layer on FM-1 B over TRS. Chord-name display with a slash-bass view. |
