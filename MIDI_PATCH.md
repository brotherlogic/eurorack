# Overnight AI MIDI Morphing — Master Plan & Week 1: "Desert Telemetry"

A weekly Eurorack workflow where every Sunday you rack a layout, write a short **vibe brief**, and build a simple self-playing **Night 1** patch. Each evening (Nights 1–5) you add one layer of cables, then plug the rack into your container server overnight. A container records the untouched **vanilla** patch, runs **6 rounds of AI-directed MIDI morphing** while listening back to each 2-minute recording, and finishes by recording the winning state.

> [!NOTE]
> Computer/container software implementation is **intentionally deferred** to later work. This document locks in the system architecture, hardware contract, data schemas, **(a) Week 1 module configuration**, and **(b) Week 1 incremental 5-night patch** (starting with a simple Night 1 patch you can try right away).

---

## System Overview

```mermaid
flowchart LR
    subgraph Rack["NiftyCASE (84HP — 80HP Used)"]
        MTV2["Befaco MIDI Thing V2 (+2HP USB-C)"]
        Synth["Pam's, Dice, Pixie, Resonate, Mojave"]
        MIA["3x MIA (Cascaded Mono Mix)"]
        MTV2 -->|"CV / Gate / Clock"| Synth
        Synth -->|"Audio"| MIA
        MIA -->|"Sec 3 Out -> to out"| NiftyOut["NiftyCASE 1/4 in Out"]
    end

    subgraph Server["Container Server (Overnight Loop)"]
        AudioIF["USB Audio Interface (Mono)"]
        Rec["Recorder (48kHz / 24-bit WAV)"]
        DSP["DSP Guardrails (Silence, Clip, RMS)"]
        LLM["Multimodal Audio LLM + Vibe Brief + Prior Notes"]
        Engine["Deterministic MIDI Playback Engine"]
        AudioIF --> Rec --> DSP --> LLM --> Engine
    end

    NiftyOut -->|"TS Cable (Mono)"| AudioIF
    Engine -->|"USB-C MIDI"| MTV2
```

### Core Weekly Cadence
* **Sunday:** Confirm the rack layout (up to 84HP), write a short **Vibe Brief**, update the Night 1 manifest, and patch Night 1.
* **Nights 1–5 (Every Night):** Add the next night's layer of cables to a **self-playing** patch, update the active ports in the manifest, and run the overnight container loop. Each night starts **fresh** on the newly patched cables while giving the AI previous nights' listening reports as context.

---

## Overnight Container Loop Blueprint *(Implementation Deferred)*

Each overnight session takes roughly **18–20 minutes** total (configurable via durations below).

1. **Initialize Neutral State & Cold-Boot Start**
   * Wait for cold-switched rack power-up and USB-C MIDI enumeration.
   * Send neutral vanilla values to all MIDI Thing V2 ports:
     * Unipolar CC ports (`0 to +5V`): `CC = 0` (`0V`)
     * Bipolar CC ports (`-5V to +5V`): `CC = 64` (`0V`)
     * Note/Gate ports: all notes off, gates low (`0V`)
   * Send **MIDI Start (`0xFA`)** so **`MIDI Thing V2 Out 2 (Run)`** goes **HIGH (`+5V`)**, starting Pam's Pro Workout on its internal clock from a cold boot. If `clock_mode: midi_synced`, also start the steady `vanilla_clock_bpm` clock.
   * Wait **2 seconds** for voltages and envelopes to settle.
2. **Vanilla Baseline (`00_vanilla.wav` — 2 min)**
   * Record 2 minutes of the untouched self-playing patch at 48 kHz / 24-bit mono.
   * Run lightweight DSP checks (non-silent, no hard clipping, peak dBFS, RMS loudness, DC offset).
3. **Morphing Loop (Rounds 1–6, 2 min each)**
   * Feed the multimodal audio LLM:
     * Sunday **Vibe Brief**
     * Tonight's **Patch Manifest YAML** (only `active_ports` may be modulated)
     * Prior nights' summary notes (`night_1..N-1_report.md`)
     * DSP metrics + audio of `00_vanilla.wav`, current `best_round`, and the previous round
   * The LLM returns a short listening critique and a new **Structured MIDI Performance Spec (YAML/JSON)**.
   * The deterministic MIDI engine plays the spec for 2 minutes while recording `01_round.wav` .. `06_round.wav` (optionally sending **MIDI Stop `0xFC` → MIDI Start `0xFA`** between rounds to reset Pam's patterns to beat 1).
   * DSP guardrails + the multimodal LLM score the new recording. If it beats `best_round` (and passes guardrails), promote it to `best_round`; otherwise retain the previous `best_round` so a bad experiment never destroys progress.
4. **Final Recording (`final_output.wav` — 4 min default, configurable)**
   * Replay `best_round`'s MIDI spec and capture the final performance take, then send **MIDI Stop (`0xFC`)** to cleanly stop Pam's.
5. **Morning Artifacts**
   * `00_vanilla.wav`, `01_round.wav` .. `06_round.wav` + matching specs, `final_output.wav`, and `night_N_report.md` (scores, critique, winning spec summary, and lessons fed into Night `N+1`).

### Per-Night Patch Manifest Schema (Example: Week 1, Night 1)

```yaml
week: 1
title: "Desert Telemetry"
night: 1
vibe_brief: "vibe_brief.md"
clock_mode: self_clocked        # self_clocked (default) | midi_synced
transport_run_out: 2            # MIDI Start (0xFA) drives Out 2 HIGH (+5V) -> Pam's Run on cold boot
vanilla_clock_bpm: null         # set BPM only when clock_mode is midi_synced
durations_sec:
  settle: 2
  vanilla: 120
  round: 120
  rounds: 6
  final: 240
active_ports:
  - out: 9
    type: cc
    channel: 1
    cc: 22
    range: "-5V..+5V"
    neutral_value: 64
    target: "Pixie Timbre CV (attenuverter at 2 o'clock)"
    safe_bounds: [20, 108]
  - out: 10
    type: cc
    channel: 1
    cc: 23
    range: "-5V..+5V"
    neutral_value: 64
    target: "Pixie Morph CV (attenuverter at 2 o'clock)"
    safe_bounds: [20, 108]
```

### AI MIDI Performance Spec Schema (Example)

```yaml
round: 3
duration_sec: 120
bpm: 92
rationale: "Slow breathing waveshape motion on Timbre with a gentle mid-track Morph swell."
cc_lanes:
  - out: 9
    channel: 1
    cc: 22
    curve: sine_lfo             # static | ramp | sine_lfo | tri_lfo | stepped_hold | envelope
    min: 38
    max: 96
    period_bars: 8
    phase_deg: 0
  - out: 10
    channel: 1
    cc: 23
    curve: ramp
    segments:
      - { start_sec: 0,   end_sec: 55,  from: 56, to: 88 }
      - { start_sec: 55,  end_sec: 100, from: 88, to: 72 }
      - { start_sec: 100, end_sec: 120, from: 72, to: 58 }
note_tracks: []                 # populated on nights where Out 3/4 or Out 5/6 are active
gate_patterns: []               # e.g., Freeze or Gen gate triggers on Nights 3–5
```

### Deferred Implementation Roadmap
- [ ] Verify USB-C MIDI enumeration for MIDI Thing V2 in Linux/ALSA inside the container server
- [ ] Build mono audio capture script (48 kHz / 24-bit WAV) + DSP guardrails (silence, clipping, RMS, DC offset)
- [ ] Build deterministic Python MIDI spec player (CC curves, note tracks, gate patterns, optional MIDI clock)
- [ ] Integrate multimodal audio LLM prompt/judge loop with `best_round` tracking and `night_N_report.md` output
- [ ] Package as a Docker container / scheduled overnight runner

---

## Befaco MIDI Thing V2 — "House Standard" 12-Output Contract

Configure this **once** via the browser web configurer (`befaco.org/configmidithing2`) or the onboard OLED/encoder and leave it unchanged across weekly patches. Each night's manifest simply lists which outputs are actually patched.

> [!WARNING]
> **Reserved CC Warning:** Do **not** assign **CC 76, 77, 78, or 80** on MIDI Thing V2 — those CC numbers are hardcoded internally for its onboard LFO parameters. This House Standard uses **CC 20–25** to guarantee zero collisions.

| Out | Label | Mode | MIDI Source | Voltage Range | Vanilla Neutral | Typical Destinations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Master Clock** | Clock (24 PPQN) | MIDI Clock | `0 to +5V` | Stopped *(or steady BPM)* | Pam's `Clk` *(MIDI-synced weeks only)* |
| **2** | **Clock Run** | Start / Stop | MIDI Start/Stop | `0 to +5V` | **`+5V` via MIDI Start (`0xFA`) to cold-start Pam's** *(drops to `0V` on MIDI Stop `0xFC`)* | **Pam's `Run`** *(always patched for cold-boot start)* |
| **3** | **Voice 1 Pitch** | Note (1V/Oct) | Ch 1 Note | `0 to +8V` | Idle / `0V` | Pixie `FM` / `V/Oct`, Resonate `V/Oct` |
| **4** | **Voice 1 Gate** | Gate | Ch 1 Gate | `0 to +5V` | `0V` (Off) | Mojave `Freeze`, Pixie `Trig`, Resonate `Strum` |
| **5** | **Voice 2 Pitch** | Note (1V/Oct) | Ch 2 Note | `0 to +8V` | Idle / `0V` | Second voice `V/Oct` / pitch offset |
| **6** | **Voice 2 Gate** | Gate | Ch 2 Gate | `0 to +5V` | `0V` (Off) | Mojave `Gen`, Resonate `Strum`, Pixie `Trig` |
| **7** | **Mod A (Uni)** | MIDI CC | Ch 1 **CC 20** | **`0 to +5V`** | `CC 20 = 0` (`0V`) | **Pam's `CV1`** (0–5V), Pixie `Level` |
| **8** | **Mod B (Uni)** | MIDI CC | Ch 1 **CC 21** | **`0 to +5V`** | `CC 21 = 0` (`0V`) | **Pam's `CV2`** (0–5V), Resonate `Brightness` |
| **9** | **Mod C (Bi)** | MIDI CC | Ch 1 **CC 22** | **`-5V to +5V`** | `CC 22 = 64` (`0V`) | Pixie `Timbre`, Resonate `Brightness`, Mojave `Structure` |
| **10** | **Mod D (Bi)** | MIDI CC | Ch 1 **CC 23** | **`-5V to +5V`** | `CC 23 = 64` (`0V`) | Pixie `Morph`, Resonate `Damping`, Mojave `Distribute` |
| **11** | **Mod E (Bi)** | MIDI CC | Ch 1 **CC 24** | **`-5V to +5V`** | `CC 24 = 64` (`0V`) | Dice `Spread`, Pixie `Harmonics`, Mojave `Drift` |
| **12** | **Mod F (Bi)** | MIDI CC | Ch 1 **CC 25** | **`-5V to +5V`** | `CC 25 = 64` (`0V`) | Mojave `Structure` / `Whirl`, Pixie `Model`, Dice `Bias` |

### Clocking Modes
* **Self-Clocked Vanilla (Default):** Pam's `Clk` stays **unpatched** so Pam's runs on its own internal BPM, while **`MIDI Thing V2 Out 2 -> Pam's Run`** **is** patched (with Pam's `Input: Run` set to `RUN`, the default). When the rack is cold-switched on overnight, the container sends **MIDI Start (`0xFA`)** to drive `Out 2` HIGH (`+5V`) and start Pam's automatically, and **MIDI Stop (`0xFC`)** when done. The AI warps timing and probability via **Pam's `CV1` / `CV2`** (fed by unipolar `0–5V` MIDI Thing V2 outputs **Out 7 / Out 8**).
* **MIDI-Synced Vanilla (Optional for future weeks):** Patch `Out 1 -> Pam's Clk` and `Out 2 -> Pam's Run`, and set `clock_mode: midi_synced` with a `vanilla_clock_bpm` in the manifest. The baseline plays at that steady clock before the AI begins adjusting tempo and modulation.

> [!TIP]
> **Standalone Jamming Note:** When playing the rack standalone without USB MIDI connected, unplug the cable from Pam's `Run` jack — in `RUN` mode, a plugged-in `0V` cable holds Pam's stopped and blocks the front-panel Start button.

---

## (a) Week 1 Module Configuration (NiftyCASE — 84HP)

Keeps the current 7-module layout from [MODULES.md](file:///workspaces/eurorack/MODULES.md) with the **MIDI Thing V2 2HP USB-C expander** mounted (**80HP used / 4HP free**, **7 of 10 power headers used**).

| Pos | Module | Role in Week 1 | HP |
| :--- | :--- | :--- | :--- |
| **1** | **Befaco MIDI Thing V2 + 2HP USB-C Expander** | 12-Ch MIDI-to-CV & direct USB-C link to server | 8HP *(6+2)* |
| **2** | **ALM Pam's Pro Workout** | Internal Master Clock (92 BPM) & Synced Modulation | 8HP |
| **3** | **ALA Dice** *(Marbles clone)* | Generative pitch & trigger brain | 18HP |
| **4** | **ALA Pixie** *(Plaits clone)* | Primary macro voice & built-in LPG | 12HP |
| **5** | **ALA Resonate** *(Rings clone)* | Physical modeling resonator / second voice | 14HP |
| **6** | **Qu-bit Mojave** | Live granular processor & reverb cloud | 14HP |
| **7** | **Happy Nerding 3x MIA** | Cascaded mono master mixer & level trim | 6HP |
| | **TOTAL** | *7 of 10 NiftyCASE power headers used* | **80HP / 4HP free** |

### Physical Setup Checklist
* Mount the **2HP USB-C expander** directly next to MIDI Thing V2 (attach the internal ribbon cable before screwing both down).
* Connect **USB-C** directly from the expander to the container server (or your laptop for manual testing).
* Connect a mono **1/4" TS cable** from the NiftyCASE rear **Audio Out** into your USB audio interface's line/instrument input.

> [!IMPORTANT]
> **3x MIA Cascading & DC Offset Rule:** Leave Section 1 Out and Section 2 Out **unpatched** so they cascade down into Section 3 Out -> `NiftyCASE to out`. Keep **Section 3 Knobs A & B dead-center at 12 o'clock (0V)** whenever Section 3 inputs are unpatched — otherwise 3x MIA adds a DC voltage offset straight into your audio interface. Set voice balance and avoid clipping using **Section 1 Knob A** and **Section 2 Knob A**.

---

## Week 1 Sunday Vibe Brief — "Desert Telemetry"

* **Genre / Reference:** Organic Generative Ambient / IDM (*Boards of Canada, Rival Consoles, Floating Points*).
* **Tempo & Key Feel:** ~**92 BPM**, **Minor Pentatonic / Dorian** mood.
* **What "More Pleasing" Means to the AI:**
  * Warm, tape-worn analog plucks that breathe and evolve over the 2-minute arc.
  * Subtle polyrhythmic movement and harmonic tension-and-release — not static loops, not frantic chaos.
  * Spacious granular shimmer that lifts the melody without turning the low-mids to mud.
  * Clear dynamic contrast and musical phrasing (avoid flat noise walls, harsh high-frequency screeching, or dead silence).

---

## (b) Week 1 Incremental 5-Night Patch

> [!TIP]
> **Night 1 is designed to be dead simple and playable today.** Even before your container server is ready, you can patch those 7 cables (leaving `Out 2 -> Pam's Run` unplugged while jamming standalone), listen to the Pixie groove, and sweep CC 22 & CC 23 from a laptop or MIDI controller to hear what the overnight AI will do.

### Night 1 (Try Today!): The Breathing Macro Voice — *7 Cables Total (4 Standalone + 3 MIDI)*

**Goal:** Get a self-playing, hypnotic **Pixie** voice running straight through **3x MIA** with zero external VCA or envelope needed (Pixie's built-in Low-Pass Gate handles plucks automatically), plus **cold-boot Run control** into Pam's and two MIDI Thing V2 modulation lanes ready to morph timbre and waveshape.

```mermaid
graph LR
    MT2["MIDI Thing Out 2 (MIDI Start/Stop)"] -->|"Run (+5V)"| PRun["Pam's Run"]
    P1["Pam's Out 1 (x2 Euclid 7/16)"] -->|"Trig"| PTrig["Pixie Trig"]
    P2["Pam's Out 2 (/2 Quantized Random)"] -->|"V/Oct"| PVoct["Pixie V/Oct"]
    POut["Pixie Out"] -->|"Audio"| M1["3x MIA Sec 1A"]
    M1 -.->|"Internal Cascade"| M3["3x MIA Sec 3 Out"]
    M3 -->|"Mono Mix"| NO["NiftyCASE to out"]
    MT9["MIDI Thing Out 9 (CC 22)"] -->|"Timbre CV"| PTim["Pixie Timbre CV"]
    MT10["MIDI Thing Out 10 (CC 23)"] -->|"Morph CV"| PMor["Pixie Morph CV"]
```

**Cables (7 total):**
1. **Pam's Out 1** -> **Pixie `Trig`**
2. **Pam's Out 2** -> **Pixie `V/Oct`**
3. **Pixie `Out`** -> **3x MIA Sec 1 Jack A**
4. **3x MIA Sec 3 `Out`** -> **NiftyCASE `to out`** *(leave Sec 1 & 2 Outs empty to cascade)*
5. **MIDI Thing V2 Out 2** *(Clock Run, MIDI Start/Stop, `0..+5V`)* -> **Pam's `Run`** *(cold-boot start/stop; unplug only when jamming standalone without USB MIDI)*
6. **MIDI Thing V2 Out 9** *(Mod C, CC 22, `-5V..+5V`)* -> **Pixie `Timbre CV`**
7. **MIDI Thing V2 Out 10** *(Mod D, CC 23, `-5V..+5V`)* -> **Pixie `Morph CV`**

**Module Settings:**
* **Pam's Pro Workout:** Tempo **92 BPM**.
  * **Settings:** Long-hold the Program knob on the main BPM screen → verify **`Input: Run`** is set to **`RUN`** (the default).
  * **Out 1:** Modifier `x2`, **`Shape` = `Gate`** *(default square/pulse)*, **`Euclidean`**: turn **`Steps` = `16`** *(this reveals `Trigs` and `Pad`)*, then set **`Trigs` = `7`**, leave **`Pad` = `0`** and **`Rot` = `0`**.
  * **Out 2:** Modifier `/2`, Waveform **Random**, Quantize **Minor Pentatonic**, Level **~25–30%**, Loop **8 beats** (a repeating 8-beat phrase!).
* **Pixie:**
  * Engine: Green Bank **#1 (Virtual Analog)** or **#2 (Waveshaper)**.
  * `Frequency`: ~11 o'clock (warm mid-bass/baritone register).
  * `Harmonics`: ~11 o'clock.
  * `Timbre` & `Morph` main knobs: ~11 o'clock.
  * `Timbre CV` & `Morph CV` attenuverters: **~2 o'clock** (positive, moderate modulation depth).
* **3x MIA:** Sec 1 Knob A **~1 o'clock** (clean level into audio interface); Sec 3 Knobs A & B dead-center **12 o'clock**.
* **Active MIDI Ports Tonight (3):** `Out 2` (Pam's Run), `Out 9` (Timbre), `Out 10` (Morph).

> [!TIP]
> **Quick Manual Test Before the Server Is Built:** Listen to the standalone groove first with MIDI Thing V2 sitting at `0V`. Then plug your laptop into the 2HP USB-C port and slowly sweep **Ch 1 CC 22** (Timbre) and **CC 23** (Morph) — listen to how the voice opens from muted warm pulses into animated IDM textures.

---

### Night 2: Generative Brain & Timing Warp — *Add ALA Dice + Pam's CV1*

**Goal:** Hand melodic and rhythmic generation over to **ALA Dice**, giving the AI control over rhythmic probability/tempo drift (`Pam's CV1`) and melodic spread (`Dice Spread CV`).

```mermaid
graph LR
    MT7["MIDI Thing Out 7 (CC 20, 0..5V)"] -->|"CV1"| PC1["Pam's CV1"]
    P1["Pam's Out 1 (x2 Clock)"] -->|"Ext Clock"| DC["Dice Ext Clock (t)"]
    MT11["MIDI Thing Out 11 (CC 24)"] -->|"Spread CV"| DS["Dice Spread CV"]
    DC -->|"t1 Gate"| PTrig["Pixie Trig"]
    DC -->|"X1 Pitch"| PVoct["Pixie V/Oct"]
    POut["Pixie Out"] -->|"Audio"| M1["3x MIA Sec 1A"]
```

**Changes from Night 1:**
* *Unpatch* `Pam's Out 1` from `Pixie Trig` and `Pam's Out 2` from `Pixie V/Oct`.
* *Add:*
  1. **Pam's Out 1** *(change to steady `x2` pulse, turn Euclidean off)* -> **Dice `Ext Clock (t)`**
  2. **Dice `t1`** -> **Pixie `Trig`**
  3. **Dice `X1`** -> **Pixie `V/Oct`**
  4. **MIDI Thing V2 Out 7** *(Mod A, CC 20, `0..+5V`)* -> **Pam's `CV1`**
  5. **MIDI Thing V2 Out 11** *(Mod E, CC 24, `-5V..+5V`)* -> **Dice `Spread CV`** *(X-section)*

**Module Settings:**
* **Pam's:** In the menu, assign **`CV1`** to modulate Out 1 **`Skip` (probability)** *or* **BPM offset (±15%)** — at `0V` vanilla, Pam's plays completely straight; as the AI raises CC 20, rhythms breathe and drop ghosts.
* **Dice:** Scale **Minor Pentatonic**, `Rate` **12 o'clock** (follows external clock), `Bias` **12 o'clock**, `Jitter` **10 o'clock**, `Deja Vu` **~1 o'clock** (repeating loop that gently mutates), `Spread` **10 o'clock**, `Steps` **12 o'clock**.
* **Active MIDI Ports Tonight (5):** `Out 2`, `Out 7`, `Out 9`, `Out 10`, `Out 11`.

---

### Night 3: Granular Horizon — *Insert Qu-bit Mojave + AI Freeze & Shimmer*

**Goal:** Pass **Pixie** through **Qu-bit Mojave** (mono `Out L` to keep 3x MIA Section 2 free for Resonate tomorrow), letting the AI shift harmonic grain pitch (`Structure`) and hold frozen chord beds (`Freeze`).

```mermaid
graph LR
    POut["Pixie Out"] -->|"Audio L"| MojIn["Mojave In L"]
    P2["Pam's Out 2 (/16 Tri LFO)"] -->|"Drift CV"| MojDr["Mojave Drift CV"]
    MT12["MIDI Thing Out 12 (CC 25)"] -->|"Structure CV"| MojSt["Mojave Structure CV"]
    MT4["MIDI Thing Out 4 (Ch1 Gate)"] -->|"Freeze Gate"| MojFr["Mojave Freeze"]
    MojIn -->|"Mono Out L"| M1["3x MIA Sec 1A"]
```

**Changes from Night 2:**
* *Unpatch* `Pixie Out` from `3x MIA Sec 1 Jack A`.
* *Add:*
  1. **Pixie `Out`** -> **Mojave `In L`**
  2. **Mojave `Out L`** -> **3x MIA Sec 1 Jack A**
  3. **Pam's Out 2** *(set to `/16` slow Triangle LFO, Level ~30%, unquantized)* -> **Mojave `Drift CV`**
  4. **MIDI Thing V2 Out 12** *(Mod F, CC 25, `-5V..+5V`)* -> **Mojave `Structure CV`**
  5. **MIDI Thing V2 Out 4** *(Voice 1 Gate, Ch 1 Gate)* -> **Mojave `Freeze`**

**Module Settings:**
* **Mojave:** `Mix` **1 o'clock**, `Rate` **11 o'clock**, `Distribute` **11 o'clock**, `Structure` **11 o'clock** (warm detune at vanilla; AI pushes above 12 for fifths/octaves), `Sky Mode` **Minor / Pentatonic**, `Drift` **11 o'clock**, `Whirl` **10 o'clock**, `Gust` **1:30** (diffusion reverb).
* **Active MIDI Ports Tonight (7):** `Out 2`, `Out 4`, `Out 7`, `Out 9`, `Out 10`, `Out 11`, `Out 12`.

---

### Night 4: Acoustic Counterpoint — *Add ALA Resonate + Dune Feedback*

**Goal:** Add a physical-modeling counterpart melody from **ALA Resonate** driven by Dice's third outputs (`t3` / `X3`), closed-loop modulated by Mojave's `Dune` output, with the AI opening/darkening its tone via `Brightness CV`.

```mermaid
graph LR
    Dt3["Dice t3"] -->|"Strum"| RS["Resonate Strum"]
    DX3["Dice X3"] -->|"V/Oct"| RV["Resonate V/Oct"]
    Dune["Mojave Dune Out"] -->|"Organic Feedback"| RPos["Resonate Position CV"]
    MT8["MIDI Thing Out 8 (CC 21, 0..5V)"] -->|"Brightness CV"| RBr["Resonate Brightness CV"]
    ROut["Resonate Out (Odd)"] -->|"Audio"| M2["3x MIA Sec 2A"]
```

**Changes from Night 3:**
* *Add:*
  1. **Dice `t3`** -> **Resonate `Strum`**
  2. **Dice `X3`** -> **Resonate `V/Oct`**
  3. **Resonate `Out` (Odd)** -> **3x MIA Sec 2 Jack A** *(Knob 2A at ~11:30)*
  4. **Mojave `Dune Out`** -> **Resonate `Position CV`**
  5. **MIDI Thing V2 Out 8** *(Mod B, CC 21, `0..+5V`)* -> **Resonate `Brightness CV`**

**Module Settings:**
* **Resonate:** Mode **Green (Modal Resonator)** or **Yellow (Sympathetic Strings)**; tune `Frequency` harmoniously with Pixie; `Structure` **11 o'clock**, `Brightness` **10 o'clock** (warm muted vanilla — gives MIDI Out 8 room to brighten upward!), `Damping` **1 o'clock**, `Position` **11 o'clock**.
* **Active MIDI Ports Tonight (8):** `Out 2`, `Out 4`, `Out 7`, `Out 8`, `Out 9`, `Out 10`, `Out 11`, `Out 12`.

---

### Night 5 (Full Patch): Sympathetic Excitation & Full AI Expression

**Goal:** Connect **Pixie's `Aux` output** directly into **Resonate's audio input** so Pixie excites Resonate sympathetically, add slow breathing modulation from Pam's free outputs, and hand the AI pitch bends (`Pixie FM CV`) and on-demand granular bursts (`Mojave Gen`).

```mermaid
graph TD
    subgraph MIDI["Befaco MIDI Thing V2 (10 Active Outs)"]
        MT2["Out 2 (Run)"]
        MT7["Out 7 (CC 20)"]
        MT8["Out 8 (CC 21)"]
        MT9["Out 9 (CC 22)"]
        MT10["Out 10 (CC 23)"]
        MT11["Out 11 (CC 24)"]
        MT12["Out 12 (CC 25)"]
        MT3["Out 3 (Ch1 Note)"]
        MT4["Out 4 (Ch1 Gate)"]
        MT6["Out 6 (Ch2 Gate)"]
    end

    subgraph Clock["Pam's & Dice"]
        Pams["Pam's Pro Workout (92 BPM)"]
        Dice["ALA Dice"]
    end

    subgraph Voices["Voices & Space"]
        Pixie["ALA Pixie"]
        Res["ALA Resonate"]
        Moj["Qu-bit Mojave"]
    end

    subgraph Mix["Master Output"]
        MIA["3x MIA (Sec 1+2 -> Sec 3 Out)"]
        Out["NiftyCASE to out (Mono)"]
    end

    MT2 -->|"Run"| Pams
    MT7 --> Pams
    Pams -->|"Out 1 Clock"| Dice
    Pams -->|"Out 2 Drift"| Moj
    Pams -->|"Out 3 Damping"| Res
    Pams -->|"Out 4 Rate"| Moj
    Pams -->|"Out 5 Level"| Pixie
    MT11 -->|"Spread CV"| Dice
    Dice -->|"t1 / X1"| Pixie
    Dice -->|"t3 / X3"| Res
    MT3 -->|"FM CV"| Pixie
    MT9 -->|"Timbre CV"| Pixie
    MT10 -->|"Morph CV"| Pixie
    Pixie -->|"Out"| Moj
    Pixie -->|"Aux Exciter"| Res
    MT4 -->|"Freeze"| Moj
    MT6 -->|"Gen"| Moj
    MT12 -->|"Structure CV"| Moj
    Moj -->|"Dune Out"| Res
    MT8 -->|"Brightness CV"| Res
    Moj -->|"Out L"| MIA
    Res -->|"Out (Odd)"| MIA
    MIA --> Out
```

**Changes from Night 4:**
* *Add:*
  1. **Pixie `Aux`** -> **Resonate `In`** *(sympathetic audio excitation)*
  2. **Pam's Out 3** *(`/32` slow Sine, Level ~35%)* -> **Resonate `Damping CV`**
  3. **Pam's Out 4** *(`/16` slow Triangle, Level ~25%)* -> **Mojave `Rate CV`**
  4. **Pam's Out 5** *(`/32` slow Sine, Level ~40%)* -> **Pixie `Level CV`** *(organic LPG swells)*
  5. **MIDI Thing V2 Out 3** *(Voice 1 Pitch, Ch 1 Note, `0..+8V`)* -> **Pixie `FM CV`** *(set Pixie's `FM` attenuverter gently around **1 o'clock**)*
  6. **MIDI Thing V2 Out 6** *(Voice 2 Gate, Ch 2 Gate)* -> **Mojave `Gen`** *(on-demand granular bursts)*
* **Active MIDI Ports Tonight (10 of 12):** `Out 2`, `Out 3`, `Out 4`, `Out 6`, `Out 7`, `Out 8`, `Out 9`, `Out 10`, `Out 11`, `Out 12`. *(Outs 1 and 5 remain reserved for MIDI-synced weeks and a second note voice.)*

---

## Complete Master Patch Cable Map (Night 5 Full State)

| # | Added | Source Jack | Destination Jack | Function / Musical Role |
| :--- | :--- | :--- | :--- | :--- |
| **1** | N2 | **Pam's `Out 1`** (`x2` Clock) | **Dice `Ext Clock (t)`** | Master 92 BPM internal clock |
| **2** | N2 | **Dice `t1`** (Gate) | **Pixie `Trig`** | Primary generative LPG trigger |
| **3** | N2 | **Dice `X1`** (CV) | **Pixie `V/Oct`** | Primary quantized Minor Pentatonic pitch |
| **4** | N3 | **Pixie `Out`** | **Mojave `In L`** | Primary voice into granular buffer |
| **5** | N3 | **Mojave `Out L`** | **3x MIA `Sec 1A`** | Mono wet/dry granular voice mix |
| **6** | N1 | **3x MIA `Sec 3 Out`** | **NiftyCASE `to out`** | Cascaded mono master out to USB interface |
| **7** | N4 | **Dice `t3`** (Gate) | **Resonate `Strum`** | Call-and-response secondary trigger |
| **8** | N4 | **Dice `X3`** (CV) | **Resonate `V/Oct`** | Harmonically linked counterpart melody |
| **9** | N4 | **Resonate `Out` (Odd)** | **3x MIA `Sec 2A`** | Secondary resonator voice mix |
| **10** | N4 | **Mojave `Dune Out`** | **Resonate `Position CV`** | Closed-loop organic strike-position feedback |
| **11** | N5 | **Pixie `Aux`** | **Resonate `In`** | Sympathetic audio excitation |
| **12** | N3 | **Pam's `Out 2`** (`/16` Tri) | **Mojave `Drift CV`** | Slow granular buffer time drift |
| **13** | N5 | **Pam's `Out 3`** (`/32` Sine) | **Resonate `Damping CV`** | Breathing plucky-to-glassy decay |
| **14** | N5 | **Pam's `Out 4`** (`/16` Tri) | **Mojave `Rate CV`** | Subtle grain density drift |
| **15** | N5 | **Pam's `Out 5`** (`/32` Sine) | **Pixie `Level CV`** | Slow LPG amplitude swells |
| **16** | N1 | **MIDI Thing `Out 2`** (Start/Stop) | **Pam's `Run`** | Cold-boot remote start/stop for Pam's internal clock |
| **17** | N5 | **MIDI Thing `Out 3`** (Ch1 Note) | **Pixie `FM CV`** | AI harmonic pitch bends / interval shifts |
| **18** | N3 | **MIDI Thing `Out 4`** (Ch1 Gate) | **Mojave `Freeze`** | AI sustained frozen chord beds |
| **19** | N5 | **MIDI Thing `Out 6`** (Ch2 Gate) | **Mojave `Gen`** | AI on-demand granular bursts |
| **20** | N2 | **MIDI Thing `Out 7`** (CC 20, `0..5V`) | **Pam's `CV1`** | AI clock skip / BPM drift warp |
| **21** | N4 | **MIDI Thing `Out 8`** (CC 21, `0..5V`) | **Resonate `Brightness CV`** | AI muted-bell to glassy chime sweep |
| **22** | N1 | **MIDI Thing `Out 9`** (CC 22, `-5..+5V`) | **Pixie `Timbre CV`** | AI waveshape / harmonic character morph |
| **23** | N1 | **MIDI Thing `Out 10`** (CC 23, `-5..+5V`) | **Pixie `Morph CV`** | AI pulse width / fold / LPG decay morph |
| **24** | N2 | **MIDI Thing `Out 11`** (CC 24, `-5..+5V`) | **Dice `Spread CV`** | AI melodic range expansion & contraction |
| **25** | N3 | **MIDI Thing `Out 12`** (CC 25, `-5..+5V`) | **Mojave `Structure CV`** | AI grain detune / fifths / octave shimmer |

---

## 5-Night Habit & Experiment Checklist

- [ ] **Sunday:** Mount MIDI Thing V2's 2HP USB-C expander, load the House Standard 12-output preset (`befaco.org/configmidithing2`), double-check **no CC 76–78 or 80**, verify Pam's **`Input: Run` = `RUN`**, and confirm 3x MIA Sec 3 knobs are at 12 o'clock.
- [ ] **Night 1:** Patch the 7-cable Pixie groove (`Out 2 -> Pam's Run` for cold-boot start; unplug if testing standalone without USB MIDI), enjoy the pulse, and manually test CC 22 / CC 23 sweeps over USB-C.
- [ ] **Night 2:** Hand rhythm/pitch to Dice and route AI timing warp (`Out 7 -> Pam's CV1`) + spread (`Out 11 -> Dice Spread`).
- [ ] **Night 3:** Insert Mojave (`Out L -> 3x MIA Sec 1A`) and give the AI `Structure` shimmer (`Out 12`) + `Freeze` (`Out 4`).
- [ ] **Night 4:** Bring in Resonate counterpoint (`Dice t3/X3`), Dune feedback, and AI `Brightness` (`Out 8`).
- [ ] **Night 5:** Add Pixie `Aux` sympathetic excitation, Pam's slow breathing LFOs, `Pixie FM` (`Out 3`), and `Mojave Gen` (`Out 6`).
