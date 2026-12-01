# Gunmetal

Aggressive action and dubstep: a screaming FM growl, stuttering arps, a synced screaming lead, hammered stabs, a reese, metal impacts and a riser, all moving in time.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The
nullwave editor sends the whole pack in one go, or the sounds you tick, and can put the first six straight onto the
six channels.

The FM-1 packs each take a block of ten user slots: Ochre USER 1–10, Gunmetal 11–20, Parallax 21–30, Rainlight 31–40,
all four at once on fm1 1.0 (64 user slots). Gunmetal's are USER 11–20, in the same order as every pack: its first six
sounds are a band for channels 1–6 (bass, motion, lead, keys, pad, drums), then a texture, a drone or second bass, a
hit and an effect.

| Slot | Sound | Category | Engine | Channel | What makes it |
| --- | --- | --- | --- | --- | --- |
| USER 11 | SCREAM GROWL | bass | FM6 | 1 BASS | Own FM6 patch with feedback, folded and driven; the LFO wobbles filter and shape in 1/8s. |
| USER 12 | RUSH STUTTER | motion | SUPER | 2 MOTION | Detuned saw stack arpeggiated up and down in 1/16s through a gated slicer, panned at random. |
| USER 13 | VOLTAGE SCREAM | lead | SUPER | 3 LEAD | A detuned stack of hard-synced saws: ENV 2 sweeps the sync, the LFO chops its shape in 16ths, fuzzed and wide. |
| USER 14 | HAMMER STABS | keys | SUPER | 4 KEYS | Detuned square chords over a sub, hard-clipped and stuttered in 16ths by the slicer, the filter snapping each hit. |
| USER 15 | STEEL HORIZON | pad | SUPER | 5 PAD | Morphing supersaw that swells in over seconds through a slow phaser, wide on the chorus. |
| USER 16 | BREACH KIT | drums | DRUM | 6 DRUMS | Tight kit tuned down, driven and slightly crushed, with a soft-clip insert for punch. |
| USER 17 | SHRAPNEL | texture | NOISE |   | Metallic noise, crushed: pitch, filter and pan jump to new values every eighth note, flanged. |
| USER 18 | REESE TORQUE | bass | SUPER |   | Detuned saws over a heavy sub, the phaser and a slow filter turning underneath. |
| USER 19 | WARHEAD | hit | FM6 |   | Inharmonic FM6 metal over a sub-octave boom, pitch dropping, into a long reverb. |
| USER 20 | TENSION RISER | fx | NOISE |   | Resonant noise whose pitch, filter and LFO speed all climb with ENV 2, flanged and wide. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/gunmetal.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank
slots.

These sounds are original FM-1 patches made for nullwave.
