# Available Modules & Rack Layout (NiftyCASE — 84HP)

Canonical inventory of all owned Eurorack modules and the current **Cre8audio NiftyCASE** layout (84HP, 10 power headers, built-in 2-ch MIDI-to-CV, USB MIDI / 5-pin DIN Thru, and mono audio out).

- **Total Owned Modules:** 9 modules (**102HP** total; **104HP** with the MIDI Thing V2 2HP USB-C expander)
- **Currently in Rack:** 7 modules (**78HP used / 6HP free**, or **80HP used / 4HP free** with the 2HP USB-C expander mounted)

---

## Owned Modules Inventory (Available)

| Module | Manufacturer | Function | HP | Status |
| :--- | :--- | :--- | :--- | :--- |
| **MIDI Thing V2** | Befaco | 12-Ch MIDI-to-CV, USB Host & CC Automation *(+ included 2HP USB-C Device expander)* | 6HP *(+2HP)* | In Rack *(New)* |
| **Pam's Pro Workout** | ALM Busy Circuits | Master Clock & Modulation | 8HP | In Rack |
| **Dice** | After Later Audio (ALA) | Random Brain (Mutable Instruments Marbles clone) | 18HP | In Rack |
| **Pixie** | After Later Audio (ALA) | 24-Engine Macro Oscillator & LPG (Mutable Instruments Plaits clone) | 12HP | In Rack *(New)* |
| **Resonate** | After Later Audio (ALA) | Physical Modeling Resonator (Mutable Instruments Rings clone) | 14HP | In Rack |
| **Mojave** | Qu-bit | Live Granular Processor | 14HP | In Rack |
| **3x MIA** | Happy Nerding | 3-Ch Mixer / Attenuverter / Offset | 6HP | In Rack |
| **Cellz** | Cre8audio | Touchpad Dual CV Sequencer *(NiftyCASE bundle)* | 12HP | Shelf / Spare |
| **Chipz** | Cre8audio | Dual Chiptune Oscillator & Dual LFO *(NiftyCASE bundle)* | 12HP | Shelf / Spare |

### Newly Added Module Specs
- **After Later Audio Pixie:** 12HP, 25mm depth | Power: **+50mA** (+12V), **-5mA** (-12V), **0mA** (+5V) | Exact Mutable Instruments *Plaits* hardware replica (24 synthesis engines + built-in Low-Pass Gate).
- **Befaco MIDI Thing V2:** 6HP *(+ included 2HP USB-C Device expander)*, 30mm depth | Power: **+30mA** (+12V), **-5mA** (-12V), **+120mA** (+5V, varies with USB Host load) | 12 assignable outputs (CV, Gate, LFO, Env, Clock, Drum Trigger, MIDI CC, internal osc), 3.5mm Type-A TRS MIDI In/Out, USB-A Host port, OLED + rotary encoder, and optional 2HP USB-C Device expander for direct computer/DAW/VCV Rack connection.

---

## Current 84HP NiftyCASE Layout

Left-to-right signal flow: **MIDI/Clock/Brain &rarr; Sound Sources &rarr; Processing &rarr; Mixing**.

| Pos | Module | Function | HP |
| :--- | :--- | :--- | :--- |
| **1** | **Befaco MIDI Thing V2** | 12-Ch MIDI-to-CV & CC Automation | 6HP *(8HP w/ expander)* |
| **2** | **Pam's Pro Workout** | Master Clock & Modulation | 8HP |
| **3** | **ALA Dice** | Random Brain (Marbles Clone) | 18HP |
| **4** | **ALA Pixie** | 24-Engine Macro Voice & LPG (Plaits Clone) | 12HP |
| **5** | **ALA Resonate** | Resonator (Rings Clone) | 14HP |
| **6** | **Qu-bit Mojave** | Granular Processor | 14HP |
| **7** | **Happy Nerding 3x MIA** | Mixer / Attenuverter | 6HP |
| | **USED / FREE** | *7 of 10 NiftyCASE power headers used* | **78HP used / 6HP free** *(80HP / 4HP w/ expander)* |

### Layout Rationale
1. **MIDI Thing V2 (6HP):** On the far left for clean TRS MIDI and standalone USB Host access, plus direct Clock/Run sync into Pam's and up to 12 assignable CV, Gate, and MIDI CC automation lanes. While 6HP is open, you can mount the included **2HP USB-C expander** for direct computer/DAW/VCV Rack USB-C connectivity. If you later need those 2HP back, leave the expander out and route computer MIDI via the NiftyCASE rear USB port &rarr; rear 5-pin `MIDI Thru` &rarr; MIDI Thing V2 `MIDI In` (with a 5-pin DIN to 3.5mm Type-A TRS MIDI cable).
2. **Pam's Pro Workout (8HP):** Sits next to MIDI Thing V2 to lock to MIDI clock/run and distribute synced LFOs and Euclidean triggers across the rack.
3. **ALA Dice (18HP):** Takes clocking from Pam's to generate organic melodies and rhythms across two independent voices.
4. **ALA Pixie (12HP):** Primary macro voice (Plaits clone with built-in Low-Pass Gate), placed next to Resonate for two-voice generative or MIDI counterpoint and easy audio-excitation patching directly into Resonate.
5. **ALA Resonate (14HP):** Second sound source (physical modeling). Adjacent to both Pixie and Mojave for effortless excitation and granular routing.
6. **Qu-bit Mojave (14HP):** Sits right after the sound sources to process their audio into granular clouds.
7. **Happy Nerding 3x MIA (6HP):** At the far right to mix voices/effects and attenuate or invert CV modulation before sending the final mix out.

---

## Shelf / Spare Modules (Owned & Available to Swap In)

- **Cre8audio Cellz (12HP):** Touchpad dual CV sequencer *(NiftyCASE bundle)*. Available to swap in for patches like [CELLZ_LAB.md](file:///workspaces/eurorack/CELLZ_LAB.md), [CELLZ_CHIPZ_MASTERCLASS.md](file:///workspaces/eurorack/CELLZ_CHIPZ_MASTERCLASS.md), [RESONANT_CHIPTUNES.md](file:///workspaces/eurorack/RESONANT_CHIPTUNES.md), and [DARK_AMBIENT_TECHNO.md](file:///workspaces/eurorack/DARK_AMBIENT_TECHNO.md).
- **Cre8audio Chipz (12HP):** Dual chiptune oscillator & dual LFO *(NiftyCASE bundle)*. Available to swap in for the same bundle-focused patches above.

---

## Open Space / Planned Additions (Not Yet Owned)

- **Happy Nerding FX AID XL (6HP):** *Not owned* — carried over from the previous upgrade draft as a potential future end-of-chain 32-slot multi-FX module (3 param CVs + SRR, ~$260 new, 45mm depth). With 6HP currently free (omitting the MIDI Thing V2 2HP USB-C expander), it would sit between Mojave and 3x MIA to fill the rack to exactly 84HP.
