# 02 · Dual-FM-1 Workstation: Split/Layer, Scene Mixer & Song Arranger

> **Codename:** `TwinDeck` · **Rank #2 · Score 8.70** · App id: `workstation`
>
> Two FM-1s become one 16-part, 40-voice workstation: a unified mixer, keyboard splits and layers that span both units, recallable *scenes*, and a song arranger that chains patterns and scene changes into full tracks saved to microSD.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:**

* Two FM-1s **cannot talk to each other**. Both are BLE peripherals and USB devices. There is no way to play unit B from unit A's keys, share a clock, or see both units' parts at once.
* V16 gives each unit 8 parts and an 8×8 arranger matrix, but setups live **inside each unit**, are edited through a tiny screen, and can't be saved or recalled as a *combined* setup.
* There is no song mode that spans units, no tempo map, and no named sections with scene changes.

**What FMputer adds:** a hub that owns both units' parts as **16 logical parts** (`A1–A8`, `B1–B8`), with:

* **Mixer:** volume, pan, expression, program and mute/solo per part across both units, plus FX on/off per unit.
* **Split/Layer maps:** any key range of any source (Cardputer keys, FM-1 A's keyboard, FM-1 B's keyboard) to any combination of parts.
* **Scenes:** one keypress recalls a full dual-unit state.
* **Song arranger:** patterns (recorded or step-entered) on 16 lanes, arranged in sections with scene changes and tempo, then played back with clock to both units.

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **9** | Song mode + recallable multi-unit setups are the most-requested "studio" features. |
| Z: Zero-solder | **9** | Pure channel messages over BLE (documented). USB only if the user wants tighter timing. |
| D: Dual synergy | **10** | The point of the app is turning two units into one instrument. |
| F: Feasibility | **7** | Needs the sequencer, scene diffing and robust dual-link timing. Medium-large engine work. |
| **Weighted** | **8.70** | |

---

## 2. Setup & Connection Mode

| Mode | Notes |
|---|---|
| **Wireless dual BLE (default)** | Cardputer connects to both FM-1s as Central. Connection interval 11.25–15 ms each (spec [§8.2](../docs/HARDWARE_AND_MIDI_SPEC.md#82-central-cardputer-connection-sequence)). |
| **USB-C via powered OTG hub** | Both units wired. Sub-millisecond timing for dense sequences. |
| **Mixed** | Not in v1 (needs concurrent BLE + USB, a stretch goal). |

**One-time unit setup (wizard):** FMputer walks you through setting each FM-1's part channels to **1–8** (V16 default 🟡) and **Effect Ch = 16** (or another unused channel), then stores this in `config.json`. Because both units are on separate links, *the same channel numbers can be reused on A and B*. Routing happens per link, so there are 16 parts with no channel clashes.

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

The app has four pages, cycled with `TAB`: **MIX · MAP · SCENES · SONG**.

### 3.1 MIX page

```text
┌──────────────────────────────────────────────┐
│ A● B●  BLE ♩112 ▶  MIX            Scene: VERSE│
├──────────────────────────────────────────────┤
│  A1  A2  A3  A4  A5  A6  A7  A8 │ FX A ●     │
│  █   ▇   ▅   ·   ·   ·   ·   ·  │ FX B ○     │
│  █   ▇   ▅                      │            │
│ 100  90  70                     │            │
│ EP1 BAS PAD                     │ ▸PRG 012   │
│ ── unit B ───────────────────── │  PAN  C    │
│  B1  B2  B3  B4  B5  B6  B7  B8 │  EXP 127   │
│  ▇   ▅   ·   ·   ·   ·   ·   ·  │  M  S      │
├──────────────────────────────────────────────┤
│ 1-8 part ⇧B-unit  ;. vol  ,/ sel  M S P  ?   │
└──────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `1`–`8` | Select part on Unit A · `Shift + 1–8` select on Unit B |
| `Fn + ; / .` | Volume ± (CC 7 / CC 11, depending on probe P7) · `Alt` fine, `Shift` coarse |
| `Fn + , / /` | Move between parameters (VOL, PAN, EXP, PRG, BEND) |
| `M` / `S` | Mute / Solo. Mute is implemented as expression 0 plus held-note release, so it's reversible without losing volume. |
| `P` | Program picker (type a number, or open the Librarian list for that part) |
| `Q` | Quick-copy the selected part's settings to the same part on the other unit |
| `Opt + key` | Apply to **both units** (e.g. `Opt+M` mutes A3 and B3) |
| `Ctrl + S` | Save the current state as a scene |

### 3.2 MAP page (split/layer)

```text
┌──────────────────────────────────────────────┐
│ MAP  "Bass+Lead split"     src: FM-1 A keys  │
├──────────────────────────────────────────────┤
│ C1        C3 │ C3           C6               │
│ ████████████ │ ░░░░░░░░░░░░░░░░              │
│ → A2 (BASS)  │ → A1 (EP)  + B1 (PAD) layer   │
│   oct -1     │   vel→B1 ≥ 90 only            │
├──────────────────────────────────────────────┤
│ N new zone  ⏎ edit  L learn split  ⌫ del     │
└──────────────────────────────────────────────┘
```

* **Sources:** `Cardputer keys`, `FM-1 A keyboard` (arrives on ch 1 over link A), `FM-1 B keyboard`.
* **Zone** = key range + velocity range + destinations (each with transpose, channel, velocity curve).
* `L` = **learn split**: press the lowest and highest note on the FM-1's own keys to set a range.
* **Signature trick:** play FM-1 A's keyboard and hear **FM-1 B**. That's impossible on stock hardware alone.
* **Local control caveat:** the FM-1 also plays its own keys internally. To use A's keys *only* as a controller for B, map A's keys to an A part whose volume is 0, or set A's local part to a channel nothing listens on. The wizard offers a one-key "Controller mode for A" preset that does this via the mixer.

### 3.3 SCENES page

```text
┌──────────────────────────────────────────────┐
│ SCENES                    morph: ▒▒▒▒░  2 bar│
├──────────────────────────────────────────────┤
│ [Q]INTRO  [W]VERSE▸ [E]CHORUS [R]BRIDGE      │
│ [A]BREAK  [S]DROP   [D]OUTRO  [F]---         │
├──────────────────────────────────────────────┤
│ Q-K recall  ⇧+key save  Ctrl+M morph time    │
└──────────────────────────────────────────────┘
```

* **16 scene slots on the Q-row and A-row letters.** Press a letter to recall, `Shift + letter` to store.
* Recall sends **only the diff** from the current shadow state (minimal BLE traffic). It is quantised to the next beat or bar when the song is playing.
* **Scene morph** (optional): interpolates continuous values (volumes, FX levels) over N beats via the LFO/automation engine. Programs switch at the end.

### 3.4 SONG page (arranger)

```text
┌──────────────────────────────────────────────┐
│ SONG "Night Drive"  ♩112  bar 17/64   ▶ LOOP │
├──────────────────────────────────────────────┤
│ SECTION  INTRO 8 │VERSE 16 │CHORUS 8│VERSE 16│
│ scene     Q      │  W      │  E     │  W     │
│ A1 EP   ▓▓▓▓░░░░ │▓▓▓▓▓▓▓▓ │▓▓▓▓▓▓▓▓│        │
│ A2 BASS ░░░░▓▓▓▓ │▓▓▓▓▓▓▓▓ │▓▓▓▓▓▓▓▓│        │
│ B1 PAD  ▓▓▓▓▓▓▓▓ │         │▓▓▓▓▓▓▓▓│        │
├──────────────────────────────────────────────┤
│ ␣ play  R rec  ⏎ edit pat  N section  Ctrl+S │
└──────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `SPACE` | Play / stop (sends Start/Stop + clock to the configured units) |
| `R` | Arm record on the selected lane: captures notes from any source in the active MAP into a pattern, with quantise options |
| `ENTER` | Open the pattern editor (step grid, 16/32/64 steps, per-step velocity/length/probability) |
| `N` | New section · `Ctrl + ; / .` reorder sections |
| `C` | Copy section · `V` paste · `Ctrl+D` duplicate |
| `- / =` | Tempo ∓ (per section tempo map) |
| `L` | Loop the selected section |
| `0` | Return to bar 1 |

---

## 4. Technical Architecture

### 4.1 Engine components (Core 1, `MidiEngine`)

| Component | Description |
|---|---|
| `PartMap` | `logicalPart (0–15) → {device, channel}` from `config.json` |
| `ZoneRouter` | Evaluates MAP zones for each incoming note: O(zones) ≤ 16 |
| `NoteTracker` | Per device × channel bitmap of sounding notes (128 bits × 16 ch × 2 units = 512 B). Guarantees note-offs follow re-routing changes (a note-off goes to wherever the note-on went). |
| `SceneEngine` | Holds the current `UnitShadow`s. `diff(target)` → ordered list of messages (programs first, then volumes, then FX). Rate-limited to ≤ 60 msgs per 10 ms per unit. |
| `Sequencer` | 96 PPQN, 16 lanes, pattern players with per-lane length (polymeter allowed), swing, look-ahead 5 ms |
| `Arranger` | Section list → at each section boundary: schedule scene diff (on the last tick before the downbeat), swap pattern assignments, tempo change |
| `ClockOut` | 24 PPQN to A, B or both + Start/Stop (note: the FM-1 treats Continue as Start) |
| `LedFeedback` | Optional: shows the playing step / section on each FM-1's 27 key LEDs via notes 0–26 on its Effect Ch (V16, silent) |

### 4.2 Timing across two BLE links

* Each link has its own latency (connection interval phase). The **per-device latency offset** ([architecture §8](../docs/SOFTWARE_ARCHITECTURE.md#8-timing-engine-clock--sequencer)) aligns them. The MIDI Lab measures it by sending a note to both and asking the user to tap along (or recording via the Cardputer mic: optional stretch).
* Sequenced notes are queued with `due_us`. Note-offs are never coalesced or dropped.
* **Program changes cause an audible gap on many synths.** The arranger sends scene PCs **one beat early** by default when the target part is silent in the upcoming beat (detected from the pattern data); otherwise on the downbeat.

### 4.3 Data model & microSD

* `scenes/*.fmscene.json`, `songs/*.fmsong.json`, `patterns/*.fmpat.json`, `maps/*.fmmap.json` (schemas in [architecture §7.3](../docs/SOFTWARE_ARCHITECTURE.md#73-scene--song-json-abridged)).
* Pattern format (compact, human-readable):

```json
{ "type": "fmpat", "version": 1, "name": "bass-a", "steps": 16, "ppqn": 96, "stepTicks": 24,
  "events": [ [0, 36, 110, 20], [4, 36, 90, 20], [8, 43, 100, 40] ] }
```

  Each event is `[step, note, velocity, lengthTicks]`, plus an optional 5th field for probability (0–100).
* **RAM budget:** up to 16 loaded patterns × 256 events × 4 B = 16 KB, plus the song model (< 4 KB). Larger songs stream patterns from SD at section boundaries (preloaded one section ahead by the Storage task).

### 4.4 Autosave & crash safety

The current song autosaves every 60 s while edited (atomic write). On boot, a `*.tmp` newer than the song prompts "Recover unsaved changes?".

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-1** | Dual-link connect + MIX page (vol/pan/program/mute per part, both units) | Change any of 16 parts from one screen. Shadow survives reconnect. |
| **MVP-2** | MAP page: split/layer from Cardputer keys **and FM-1 A's keys → FM-1 B** | Play B from A's keyboard with < 20 ms added latency (BLE) |
| **MVP-3** | SCENES: store/recall with diff, quantised recall | 16 scenes; recall sends < 40 messages typical |
| **v0.6** | Sequencer + pattern recorder + step editor, clock out | Loop 4 lanes for 10 minutes with no stuck notes or drift |
| **v0.8** | Arranger: sections, scene changes, tempo map, song save/load | Play a 64-bar song across both units |
| **v1.0** | Scene morph, latency calibration, polymeter lanes, probability steps, export song as `.mid` (Type 1) to SD | |
| **Later** | Concurrent USB + BLE (mixed rigs); import `.mid` patterns; FM-1 internal sequencer sync mode (FMputer as clock master only) | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| BLE jitter on dense sequences | Per-link latency offset, CC coalescing, USB-hub mode for dense songs |
| Program-change glitches | Early-PC scheduling, scene "PC lock" option |
| CC 7 semantics on V16 unknown (P7) | Mixer uses CC 11 (expression, per channel) for part level if CC 7 turns out to be master-only |
| Note bursts pause synthesis (forum report) | Strum floor (≈1 ms stagger) on chord-heavy steps |
| FM-1 panel edits desync the shadow | "≈" indicators + Push / Adopt actions ([architecture §5](../docs/SOFTWARE_ARCHITECTURE.md#5-shadow-state--the-source-of-truth-rule)) |
