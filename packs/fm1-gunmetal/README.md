# Gunmetal

Aggressive action and dubstep: a screaming FM growl, stuttering arps, a synced screaming lead, hammered stabs, a reese, metal impacts and a riser, all moving in time.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The
nullwave editor sends the whole pack in one go, or the sounds you tick, and can put the first six straight onto the
six channels.

Ochre, Gunmetal and Parallax share the FM-1's user slots by type, so the same kind of sound sits together on the FM-1:
USER 1–3 the basses, 4–6 the motion sounds, 7–9 the leads, 10–12 the keys, 13–15 the pads, 16–18 the drums, 19–21 the
textures, 22–24 the second basses and drones, 25–27 the hits, 28–30 the effects. In each three, Ochre comes first,
then Gunmetal, then Parallax; Rainlight follows in USER 31–40 (fm1 1.0 has 64 user slots). Every pack has the same
layout: its first six sounds are a band for channels 1–6 (bass, motion, lead, keys, pad, drums).

| Slot | Sound | Category | Engine | Channel | What makes it |
| --- | --- | --- | --- | --- | --- |
| USER 2 | SCREAM GROWL | bass | FM6 | 1 BASS | Own FM6 patch with feedback, folded and driven; the LFO wobbles filter and shape in 1/8s. |
| USER 5 | RUSH STUTTER | motion | SUPER | 2 MOTION | Detuned saw stack arpeggiated up and down in 1/16s through a gated slicer, panned at random. |
| USER 8 | VOLTAGE SCREAM | lead | SUPER | 3 LEAD | A detuned stack of hard-synced saws: ENV 2 sweeps the sync, the LFO chops its shape in 16ths, fuzzed and wide. |
| USER 11 | HAMMER STABS | keys | SUPER | 4 KEYS | Detuned square chords over a sub, hard-clipped and stuttered in 16ths by the slicer, the filter snapping each hit. |
| USER 14 | STEEL HORIZON | pad | SUPER | 5 PAD | Morphing supersaw that swells in over seconds through a slow phaser, wide on the chorus. |
| USER 17 | BREACH KIT | drums | DRUM | 6 DRUMS | Tight kit tuned down, driven and slightly crushed, with a soft-clip insert for punch. |
| USER 20 | SHRAPNEL | texture | NOISE |   | Metallic noise, crushed: pitch, filter and pan jump to new values every eighth note, flanged. |
| USER 23 | REESE TORQUE | bass | SUPER |   | Detuned saws over a heavy sub, the phaser and a slow filter turning underneath. |
| USER 26 | WARHEAD | hit | FM6 |   | Inharmonic FM6 metal over a sub-octave boom, pitch dropping, into a long reverb. |
| USER 29 | TENSION RISER | fx | NOISE |   | Resonant noise whose pitch, filter and LFO speed all climb with ENV 2, flanged and wide. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/gunmetal.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank
slots.

These sounds are original FM-1 patches made for nullwave.
