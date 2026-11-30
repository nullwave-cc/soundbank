# Ochre

Desert epic: a growling sub, plucked strings in triplets, an FM reed that spins, a throat choir, a temple horn, ritual drums, sand blowing through metal and a surge that climbs. Slow, vast and dusty.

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
| USER 1 | BASALT SUB | bass | ANALOG | 1 BASS | Sub wave with a slow half-note filter growl and a small pitch drop at each note. |
| USER 4 | CARAVAN | motion | PHYS | 2 MOTION | Plucked strings arpeggiated in swung triplets, two octaves, scattered across the stereo field. |
| USER 7 | SAND DERVISH | lead | FM6 | 3 LEAD | Own FM6 reed patch with feedback grit, folded; the filter and tone spin in triplet eighths, legato glide. |
| USER 10 | OUD STRINGS | keys | PHYS | 4 KEYS | Plucked strings with a little bend into each note and a slightly different pitch every time. |
| USER 13 | THROAT CHOIR | pad | VOICE | 5 PAD | A low throat voice an octave down, its vowel opening over seconds, chorused and wide. |
| USER 16 | RITUAL DRUMS | drums | DRUM | 6 DRUMS | A percussion kit tuned down, long decays, in a big room. |
| USER 19 | SANDSTORM | texture | NOISE |   | Dust noise, grains of sand through a resonant band-pass that jumps every beat, flanged into metal. |
| USER 22 | TEMPLE HORN | drone | FM6 |   | Own FM6 brass patch an octave deep that swells and opens like a huge horn. |
| USER 25 | STONE BOOM | hit | PHYS |   | A struck membrane with a deep pitch drop, driven, into a long reverb. |
| USER 28 | SIROCCO SURGE | fx | SUPER |   | A huge detuned saw stack climbing in pitch and brightness while a 16th-note pulse grows inside it, folded. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/ochre.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank slots.

These sounds are original FM-1 patches made for nullwave.
