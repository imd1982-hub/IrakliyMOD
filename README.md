# IrakliyMOD for SP-404MKII

Unofficial firmware for the Roland SP-404MKII: a sampler with its instruments already inside.

**Latest (4.30–4.45)**

- **SHARD**, a new effect in the FX chain: it slices the bar and puts it together again, by itself (six types, 128 patterns) or by hand, with **32 effects on the pads** and a loop of your moves. `ROLL + RECORD SETTING` opens the pads. [How to use it, with films](https://imd1982-hub.github.io/IrakliyMOD/#shard)
- **Fixed**: gaps and crackle in recordings made with Shimmer, Cloud, SOMA or WRECK after MFX (Looper, RESAMPLE, Skip Back, PRINT FX)
- **PRINT FX**: exact start, a smooth seam in LOOP, a faded TAIL, and the reason on the screen when it cannot print
- **X-FADE** with LOOP on START: the end of the loop now goes over into its own beginning
- After MFX the **MIX** of our effects takes the dry sound away
- **FM drums**: no flicker, lighter, and always at the project's tempo

**Before that (4.26–4.29)**

- **Grains**: turn POSITION and the whole cloud moves to the new place at once; a new sample starts at DENSITY 50 ms
- **Filter TYPE** turns without steps from LP24 to NOTCH and HP24 in every engine that has it, and MORPH in the matrix of KEYS and Grains moves it from any of them
- A **synth loop** keeps its sounding note when you leave for the main screen and come back
- **SHIFT + MARK** opens the sample engine at once from a synth, Looper or Skip Back; **REMAIN + pad** reaches every page

**New in version 4 (3.96–4.25)**

- **ADDITIVE**: a new synth with 32 harmonics in every note — draw them by hand, morph between two spectra, lift one overtone out, let them drift
- **ANALOG** rebuilt: MORPH between two presets, CROSS (FM, RING, SYNC), DRIFT and WIDTH
- **Forty scales** (just, Georgian, Arabic, gamelan, equal steps and more) and a new **arpeggiator** with twelve modes, FIND and RHYTHM — in ANALOG, ADDITIVE, FM6 and KEYS
- **KEYS**: MUTATE makes new sounds from the sample, MORPH moves between four of them
- **X-FADE** with the seam drawn on the screen and an AUTO curve; **SPEED, PITCH and FINE** of a pad in the mixer
- A better filter, clean note tails, six new drum kits, a mixer that follows the bank

**Also inside**

- **Pad tools** (new in 3.78–3.95): FILTER, X-FADE, MONO and **PRINT FX** in the START / END menu — they rewrite the pad's own sample; PRINT FX records the pad through the effects and writes it back onto the same pad
- **Kept on the card** (3.66–3.87): the mixer's state and EQ; user presets of KEYS and Grains with the sample inside; a USER bank in FM6
- **Engines through RESAMPLE**: play an engine into Roland's own RESAMPLE in real time, for as long as you like
- **Wander: TAPE · DECAY · BROKEN** (3.84–3.85) and **INS / SEND for each chain effect** (3.87)
- **FX chain** (new in 2.96–3.21): our effects before Roland's effects chip or after it — on the whole mix and on LINE IN, MIC and USB audio; up to six effects at once
- **WRECK** (new in 3.04–3.12): waveshaper, bit and rate crush, dropouts, stutters and tape stops, crackle, glitch and noise
- **Modulation**: three LFOs and two looping envelopes (REPEAT) in KEYS, Grains and the synths (3.08)
- **KEYS**: a pad's sample as a chromatic instrument with a filter, LFOs and a modulation matrix; **SPECTR** stops the playhead without dropping the pitch (new in 2.70)
- **Mixer**: volume, pan, bus send, sends to the other buses and to our master effect (M.SEND), mute, solo and a three-band EQ for every pad, plus the playing engine's column, over a playing pattern; a looper of its own (new in 2.68; EQ in 2.77; looper in 2.91; pages and sends in 3.38–3.44)
- **LOOP pads** restart when a pattern or the mixer's loop hits them again, and take new START / LOOP / END at the end of their loop (3.61–3.65)
- **Grains** and **Wander**: granular clouds and three wandering playheads
- **ANALOG** and **FM6**: a four-voice synth and a six-operator DX7 emulation whose presets are DX7 bank files on the SD card (copy the `FM6` folder from the extras zip; since 3.59)
- **One filter everywhere**: the synth's ladder filter with six types — LP24, LP12, BP24, HP24, NOTCH, COMB with DAMP and COMB− — in ANALOG, FM6, KEYS, Grains and Wander (2.81–2.82, reworked in 4.22 and 4.28)
- **FM drums**: 19 FM kits with a step sequencer (Euclid, probability, automation)
- **SOMA**: a pair of cross-fed delays you can play, inspired by the SOMA Laboratory Lyra-8; **Shimmer** and **Cloud** reverbs — all in the FX chain
- **Bounce in place**, **MIDI Capture**, **FX MOD** — on Roland's effects and, since 3.29, on ours

**Manual and download:** https://imd1982-hub.github.io/IrakliyMOD/

**Build:** 4.45. The repository does not carry Roland’s firmware: on the [site](https://imd1982-hub.github.io/IrakliyMOD/#install) you choose your own `SP404MKII_APP1.bin` from the official Roland 5.52 update and the page adds IrakliyMOD to it in your browser (patch: [patches/](patches/)). Manual: [IrakliyMOD_manual.pdf](IrakliyMOD_manual.pdf).

## Install

1. The device must run the official Roland firmware **5.52**.
2. Make your `SP404MKII_APP1.bin` on the [site](https://imd1982-hub.github.io/IrakliyMOD/#install) from Roland’s 5.52 file and copy it to the root of the SD card.
3. `SHIFT` + `UTILITY` → SETTINGS → VERSION → UPDATE.
4. Copy the `FM6` folder from the extras zip to the root of the card (FM6's banks).
5. To go back, install the official 5.52 from Roland the same way.

Experimental firmware made by one person. It is not a Roland product and Roland does not support it. Install it at your own risk, and back up your projects first.

Built on DOOM OS 0.6.1 (MIT), Tracelistener SG / Kits (MIT) and msfa (Apache 2.0). Roland and SP-404 are trademarks of Roland Corporation; Yamaha and DX7 are trademarks of Yamaha Corporation; Lyra-8 is a product of SOMA Laboratory. This project is not affiliated with any of them.
