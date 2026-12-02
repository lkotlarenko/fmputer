# 08 · Pocket FM Audition Engine & Sketchpad (Standalone)

> **Codename:** `PocketOp` · **Rank #8 · Score 6.40** · App id: `audition`
>
> A small DX7-compatible FM engine running **on the Cardputer itself** (ES8311 codec → headphones/speaker). Audition and curate patches, preview Breeder offspring and sketch ideas with **no FM-1 present**, then send the results to the real synths when you're back.

---

## 1. What FM-1 Limitation It Solves & Rank Breakdown

**The pain:** library curation (idea 01) and sound design (idea 03) are most valuable *away from the studio*: on a commute, a flight or the sofa. Without the FM-1 present you can read patch names but not **hear** them, which makes tagging and breeding guesswork.

**What FMputer adds:**

* A lightweight 6-op FM voice engine implementing the DX7 voice model (algorithms, envelopes, ratios, feedback, LFO) at reduced polyphony.
* Hooks into the Librarian, Breeder and Editor so `SPACE` (audition) works offline through headphones.
* A tiny sketchpad: play the keyboard piano, record a loop, and export it as a pattern for the Workstation (idea 02).

**Honest positioning:** the FM-1 will always sound better and fuller. This engine is a **preview tool**, not a replacement. Its sound will be close but not bit-identical to the FM-1's (different EG/LFO tables and output stage).

| Criterion | Score | Rationale |
|---|:-:|---|
| U: Gap-filling | **6** | Very handy for offline curation, but duplicates the FM-1's core strength. |
| Z: Zero-solder | **10** | Built-in codec, speaker and headphone jack. |
| D: Dual synergy | **4** | Mainly a single-device tool (it can act as a third "unit" in the router). |
| F: Feasibility | **6** | DSP on a PSRAM-less ESP32-S3 is doable at low polyphony, but needs careful optimisation and an open-licence engine. |
| **Weighted** | **6.40** | |

---

## 2. Setup & Connection Mode

* **Standalone:** no FM-1 required. Output via the 3.5 mm headphone jack (speaker auto-mutes) or the built-in 1 W speaker.
* **Coexistence:** can run while FM-1s are connected. The router exposes it as device index 2 ("Internal"), so the Workstation can use it as a 17th part (e.g. a click or a guide voice).

---

## 3. Complete UI Layout & 56-Key Keyboard Workflow

```text
┌──────────────────────────────────────────────┐
│ ○○  OFFLINE  POCKET-OP   🎧  vol ▆▆▆▁  4 vox │
├──────────────────────────────────────────────┤
│ voice: BRASS 1   (from Librarian)  ALG 18    │
│ ▁▂▅▇▅▃▂▁  scope                              │
│ CPU ▆▆▆▁▁ 61%   voices 3/4   SR 32 kHz       │
│ loop: ● REC  2 bars  ♩100                    │
├──────────────────────────────────────────────┤
│ keys play  Fn,/ oct  R rec  ␣ loop  ⏎ send→A │
└──────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| Piano keys (same two-row layout as [idea 05](05-dual-unit-voice-expander-motion.md#31-playing-on-the-cardputer-keyboard)) | Play the current voice |
| `Fn + , / /` | Octave down/up |
| `Fn + ; / .` | Volume |
| `[` / `]` | Previous / next voice in the current Librarian result list |
| `R` | Record a loop (1/2/4 bars, metronome click) · `SPACE` play/stop the loop |
| `ENTER` | Send the current voice to Unit A (`Shift` → B) when connected |
| `E` | Open in the Editor (edits are heard live on the engine) |
| `Q` | Quality: polyphony / sample rate trade-off (4 voices @ 32 kHz ↔ 6 voices @ 22 kHz) |

---

## 4. Technical Architecture

### 4.1 Engine choice & licensing

* The project is **MIT**, so the engine must be MIT/Apache-compatible. **Do not port GPL code** (e.g. Dexed's GPL parts).
* Candidate: the original **Music Synthesizer for Android (MSFA)** FM core (Apache-2.0), which is the ancestor of many DX7 engines. Alternatively, a clean-room implementation following the public DX7 voice model (spec [§6](../docs/HARDWARE_AND_MIDI_SPEC.md#6-sysex-dx7-voice-formats)).
* Fixed-point (Q24) sine lookup (1,024-entry table + interpolation), exponential EG via lookup, integer phase accumulators.

### 4.2 Real-time budget

* **Audio task on Core 1**, priority 15 (below MidiEngine's 20), I²S DMA with 2 × 128-sample buffers at 32 kHz (4 ms per buffer).
* Cost estimate 🟡: ~6 operators × 4 voices × 32k samples/s ≈ 768k operator-samples/s. At ~60–80 cycles each, that is ≈ 50–60 MHz of a 240 MHz core. Feasible, while leaving MidiEngine headroom. A CPU meter and an automatic voice limiter guard against overruns.
* The ESP32-S3's PIE SIMD instructions can be used later for 2–4× speedups (optional).
* RAM: per voice ~300 B state + 2 KB sine table + 1 KB EG tables + 1 KB DMA buffers. Tiny.

### 4.3 ES8311 setup

Via `M5Unified`'s `Speaker` / codec init (I²S pins in [spec §2.2](../docs/HARDWARE_AND_MIDI_SPEC.md#22-pin-map-)), 16-bit stereo, MCLK from the ESP32 I²S peripheral. Headphone detection mutes the NS4150B amp automatically (hardware).

### 4.4 Integration points

* `AuditionSink` interface used by the Librarian/Editor/Breeder: `audition(const Vced&)`. It resolves to an FM-1 (if connected and selected) or to the internal engine.
* Sketch loops save as `fmpat` patterns (shared with ideas 02/06).

---

## 5. Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **MVP-0** | ES8311 audio path + sine test + CPU meter | Clean 32 kHz output, no underruns over 10 min with BLE active |
| **MVP-1** | Single-voice 6-op engine (all 32 algorithms, feedback, EGs) | Recognisable rendering of classic DX7 voices (E.PIANO 1, BRASS 1) |
| **v0.5** | 4-voice polyphony, LFO, pitch EG, velocity | Under 70 % CPU at 4 voices |
| **v0.7** | Librarian/Editor/Breeder audition hooks (offline) | `SPACE` in the Librarian plays through headphones with no FM-1 |
| **v1.0** | Loop recorder + export, quality modes, router "Internal" device | |
| **Later** | SIMD optimisation, simple reverb, accuracy comparison against FM-1 recordings | |

**Risks & mitigations**

| Risk | Mitigation |
|---|---|
| CPU overruns starve MIDI timing | Audio runs below MidiEngine priority with a voice limiter; it can be disabled whenever FM-1s are connected |
| Licence contamination | Apache/MIT sources only; clean-room fallback; licence review checklist in CONTRIBUTING |
| Users expect FM-1-identical sound | Clear "preview" labelling in UI and docs |
