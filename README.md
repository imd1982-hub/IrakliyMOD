# IrakliyMOD for SP-404MKII

Unofficial firmware for the Roland SP-404MKII: a sampler with its instruments already inside.

- **FX chain** (new in 2.96–3.21): our effects before Roland's effects chip or after it — on the whole mix and on LINE IN, MIC and USB audio; up to six effects at once
- **WRECK** (new in 3.04–3.12): waveshaper, bit and rate crush, dropouts, stutters and tape stops, crackle, glitch and noise
- **Modulation**: three LFOs and two looping envelopes (REPEAT) in KEYS, Grains, the synth and FM6 (3.08)
- **KEYS**: a pad's sample as a 10-voice chromatic instrument with a filter, LFOs and a modulation matrix; **SPECTR** stops the playhead without dropping the pitch (new in 2.70)
- **Mixer**: volume, pan, bus send, mute, solo and a three-band EQ for every pad that has sounded, over a playing pattern (new in 2.68; EQ in 2.77; a looper and the pads' START / LOOP / END in 2.91–3.21)
- **Grains** and **Wander**: granular clouds and three wandering playheads
- **Synth** and **FM6**: a four-voice synth and a six-operator DX7 emulation that loads DX7 banks from the SD card
- **One filter everywhere**: the synth's ladder filter with six types — LP24, LP12, MULTI, NOTCH, HP24, COMB with DAMP and COMB− — in the synth, FM6, KEYS, Grains and Wander (2.81–2.82)
- **FM drums**: 13 FM kits with a step sequencer (Euclid, probability, automation)
- **SOMA**: a pair of cross-fed delays you can play, inspired by the SOMA Laboratory Lyra-8; **Shimmer** and **Cloud** reverbs — all in the FX chain
- **Bounce in place**, **MIDI Capture**, **FX MOD**

**Manual and download:** https://imd1982-hub.github.io/IrakliyMOD/

**Build:** 3.28. The repository does not carry Roland’s firmware: on the [site](https://imd1982-hub.github.io/IrakliyMOD/#install) you choose your own `SP404MKII_APP1.bin` from the official Roland 5.52 update and the page adds IrakliyMOD to it in your browser (patch: [patches/](patches/)). Manual: [IrakliyMOD_manual.pdf](IrakliyMOD_manual.pdf).

## Install

1. The device must run the official Roland firmware **5.52**.
2. Make your `SP404MKII_APP1.bin` on the [site](https://imd1982-hub.github.io/IrakliyMOD/#install) from Roland’s 5.52 file and copy it to the root of the SD card.
3. `SHIFT` + `UTILITY` → SETTINGS → VERSION → UPDATE.
4. To go back, install the official 5.52 from Roland the same way.

Experimental firmware made by one person. It is not a Roland product and Roland does not support it. Install it at your own risk, and back up your projects first.

Built on DOOM OS 0.6.1 (MIT), Tracelistener SG / Kits (MIT) and msfa (Apache 2.0). Roland and SP-404 are trademarks of Roland Corporation; Yamaha and DX7 are trademarks of Yamaha Corporation; Lyra-8 is a product of SOMA Laboratory. This project is not affiliated with any of them.
