# 06 · Chord Progression Pad, Strummer & Euclidean Groove Sequencer

> **Codename:** `ChordForge` · **Rank #6 · Score 8.05** · App id: `chords`
>
> The 56-key keyboard becomes a **scale-locked chord workstation**: one key = one diatonic chord, with voicings, strums and arps. A **polymetric Euclidean sequencer** drives rhythm parts on either FM-1.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:**

* The FM-1 has a small 2-octave-style key layout, an arpeggiator and a step sequencer, but **no chord memory, no scale lock and no harmonic helpers**. Non-keyboardists struggle to play full progressions.
* There are no generative rhythm tools (Euclidean, polymeter, probability). The internal sequencer is per-unit and edited on a tiny screen.
* With two units there is no way to have one play chords while the other plays a groove locked to the same clock and key.

**What FMputer adds:** chord pads with voice-leading, a strummer with musical timing, an arp that can span both units, and a Euclidean groove engine with up to 8 polymetric lanes, all sharing the same key and scale.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **7** | Strong composition aid; not as essential as library or editing tools. |
| Z: Zero-solder | **10** | Notes and clock only. |
| D: Dual synergy | **8** | Chords on A + groove/bass on B, same key and clock; split chords across units. |
| F: Feasibility | **8** | Music theory tables + the shared sequencer core. |
| **Weighted** | **8.05** | |

---

## 2. Setup & Connection Mode

* **Wireless BLE** (default) for 1–2 units, or **USB-C Host** for the tightest strums.
* Destinations are logical parts (`A1`, `B3`…) via the router ([architecture §6.5](../docs/SOFTWARE_ARCHITECTURE.md#65-router--firewall)).
* Optional: FMputer sends clock so the FM-1's own arp can follow (`Sync` on in the FM-1 Arp page).

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

Pages: **PAD · PROG · EUCLID** (`TAB`).

### 3.1 PAD page: one key = one chord

```text
┌──────────────────────────────────────────────┐
│ A● B●  ♩96  CHORDS   Key: D minor (Dorian)   │
├──────────────────────────────────────────────┤
│  1:Dm7  2:Em7  3:Fmaj7 4:G7  5:Am7  6:Bø  7:C│ ← number row = diatonic degrees
│  Q-row: same degrees, 1st inversion / sus    │
│  A-row: add9 / 6 / 11 colours                │
│  Z-row: bass note only (→ B2 bass part)      │
│ ▸ now: Fmaj7  voicing: drop-2  spread: 2 oct │
│ strum ↓ 18ms  humanize 6ms  → A1 + B1 layer  │
├──────────────────────────────────────────────┤
│ K key  ,/ scale  V voicing  S strum  ⏎ rec   │
└──────────────────────────────────────────────┘
```

| Keys | Action |
|---|---|
| `1`–`7` | Play diatonic chord I–VII (7th chords by default) |
| `Q`–`U` | Same degrees, alternate quality (sus2/sus4 or inversion, per user setting) |
| `A`–`J` | Same degrees, colour tones (add9, 6, 11, 13) |
| `Z`–`M` | Bass note of the degree on the bass destination (e.g. B2) |
| `8`, `9`, `0` | Borrowed chords: ♭VI, ♭VII, V/V (secondary dominant), editable |
| `Shift` + chord | Strum up · `Alt` + chord | Arp the chord instead of strumming |
| `K` | Set key (type the note name, e.g. `F#`) · `Fn + , / /` cycle scale/mode |
| `V` | Voicing: close, drop-2, drop-3, spread, "keep top note" |
| `L` | **Voice-leading on/off**: choose the inversion closest to the previous chord |
| `S` | Strum time (0–80 ms) and direction |
| `H` | Humanise timing/velocity |
| `SPACE` | Hold / latch the current chord |
| `ENTER` | Record chord presses into the progression (PROG page) |

**Strum floor:** even "simultaneous" chords are staggered by ≥ 1 ms per note ([spec §4.4](../docs/HARDWARE_AND_MIDI_SPEC.md#44-known-firmware-quirks)) to avoid the V16 note-burst pause.

### 3.2 PROG page: progression slots

```text
┌──────────────────────────────────────────────┐
│ PROG "Neo-soul A"  4/4  2 beats/chord  LOOP  │
├──────────────────────────────────────────────┤
│ | Dm9  | G13  | Cmaj9 | A7♭9 |               │
│ | Dm9  | G13  | Fmaj7 | E7   | ▸             │
│ rhythm: [x . x . x x . x]  (per-chord comp)  │
├──────────────────────────────────────────────┤
│ ␣ play  ⏎ edit  C comp pattern  T templates  │
└──────────────────────────────────────────────┘
```

* Up to 32 chord slots, each with duration and an optional **comping rhythm** (a 16-step mask with velocity accents).
* `T` loads templates (I–V–vi–IV, ii–V–I, 12-bar blues, Andalusian cadence, …), transposed to the current key.

### 3.3 EUCLID page

```text
┌──────────────────────────────────────────────┐
│ EUCLID   ♩96   swing 54%                     │
├──────────────────────────────────────────────┤
│ L1 B2 kick  E(4,16) ●···●···●···●···  rot 0  │
│ L2 B2 snr   E(2,16) ····●·······●···  rot 4  │
│ L3 B3 hat   E(7,12) ●·●●·●·●●·●·      p 80%  │
│ L4 A3 pluck E(5,13) ●··●·●··●·●··  arp: scale│
├──────────────────────────────────────────────┤
│ 1-8 lane  ;. pulses  ,/ steps  R rot  P prob │
└──────────────────────────────────────────────┘
```

* **8 lanes**, each: destination part, `E(k, n)` with k pulses over n steps (n = 1–32, independent per lane → **polymeter**), rotation, probability, velocity accent pattern, step division (1/8, 1/16, 1/16T…).
* **Note source per lane:** fixed note (drum-style, e.g. an FM percussion patch), *scale walk* (each hit plays the next scale degree), or *chord tone* (follows the current PROG chord, which locks melody to harmony).
* `Shift + 1–8` mutes/unmutes lanes live. `Ctrl + 1–8` re-seeds probability lanes.

---

## 4. Technical Architecture

### 4.1 Music theory core (`theory/`)

* Scales as 12-bit masks: major, natural/harmonic/melodic minor, the 7 modes, pentatonics, blues, whole-tone, diminished, plus user scales.
* Chord builder: stack thirds on a scale degree, then quality overrides, extensions and alterations → note set. Voicing algorithms operate on MIDI note arrays (≤ 8 notes).
* **Voice-leading:** among inversions/octave placements within the allowed range, choose the one minimising `Σ|note_i − prev_i|` (small search, < 64 candidates).

### 4.2 Euclidean generator

Bjorklund/Bresenham form: `hit(i) = ((i + rot) * k) % n < k`. Computed once per edit into a 32-bit mask per lane. Playback is just a mask test per step on the shared 96 PPQN clock ([architecture §8](../docs/SOFTWARE_ARCHITECTURE.md#8-timing-engine-clock--sequencer)).

### 4.3 Engine integration

* Chords, strums and arps generate scheduled `TxPacket`s with `due_us` (strum offsets, humanise jitter from a seeded PRNG).
* The `NoteTracker` guarantees releases (chord change = release previous chord tones not in the new chord, if "legato common tones" is on).
* **LED chord display (V16):** the current chord tones are lit on the target FM-1's key LEDs (notes 0–26 on its Effect Ch, which don't sound), so the synth shows what you're playing.
* Patterns save as `fmpat` (shared with idea 02, so progressions and Euclid lanes can be dropped into the Song arranger):

```json
{ "type": "fmpat", "version": 1, "kind": "euclid", "name": "groove-1",
  "lanes": [ { "dest": "B2", "k": 4, "n": 16, "rot": 0, "prob": 100, "note": 36, "div": "1/16" } ] }
```

```json
{ "type": "fmpat", "version": 1, "kind": "prog", "name": "neo-soul-a", "key": "D", "scale": "dorian",
  "slots": [ { "deg": 1, "q": "m9", "beats": 2, "comp": "x.x.xx.x" } ] }
```

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-1** | PAD page: key/scale, 7 diatonic chords on number row, basic voicings, strum | Play a progression on an FM-1 with scale lock |
| **MVP-2** | Voice-leading, colour rows, bass row on a second destination (B) | |
| **v0.5** | EUCLID page: 4 lanes, polymeter, rotation, clock out | 4 lanes stay in sync for 10 min |
| **v0.7** | PROG page: record/edit progressions, comping rhythms, templates | |
| **v1.0** | 8 Euclid lanes, chord-tone/scale-walk sources, probability, swing; export to the arranger (idea 02) | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| Keyboard ghosting on multi-key presses | One key = one chord by design; modifiers are on dedicated modifier keys |
| Dense chords + Euclid exceed 20 voices | Voice budget display; optional chord-note limit; pair with the expander (idea 05) |
| Strum timing smeared by BLE | Strums are scheduled; USB mode for precision; per-unit latency offset |
