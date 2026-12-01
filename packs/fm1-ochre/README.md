# Ochre

Desert epic: a growling sub, plucked strings in triplets, an FM reed that spins, a throat choir, a temple horn, ritual drums, sand blowing through metal and a surge that climbs. Slow, vast and dusty.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The
nullwave editor sends the whole pack in one go, or the sounds you tick, and can put the first six straight onto the
six channels.

The FM-1 packs each take a block of ten user slots: Ochre USER 1–10, Gunmetal 11–20, Parallax 21–30, Rainlight 31–40,
all four at once on fm1 1.0 (64 user slots). Ochre's are USER 1–10, in the same order as every pack: its first six
sounds are a band for channels 1–6 (bass, motion, lead, keys, pad, drums), then a texture, a drone or second bass, a
hit and an effect.

| Slot | Sound | Category | Engine | Channel | What makes it |
| --- | --- | --- | --- | --- | --- |
| USER 1 | BASALT SUB | bass | ANALOG | 1 BASS | Sub wave with a slow half-note filter growl and a small pitch drop at each note. |
| USER 2 | CARAVAN | motion | PHYS | 2 MOTION | Plucked strings arpeggiated in swung triplets, two octaves, scattered across the stereo field. |
| USER 3 | SAND DERVISH | lead | FM6 | 3 LEAD | Own FM6 reed patch with feedback grit, folded; the filter and tone spin in triplet eighths, legato glide. |
| USER 4 | OUD STRINGS | keys | PHYS | 4 KEYS | Plucked strings with a little bend into each note and a slightly different pitch every time. |
| USER 5 | THROAT CHOIR | pad | VOICE | 5 PAD | A low throat voice an octave down, its vowel opening over seconds, chorused and wide. |
| USER 6 | RITUAL DRUMS | drums | DRUM | 6 DRUMS | A percussion kit tuned down, long decays, in a big room. |
| USER 7 | SANDSTORM | texture | NOISE |   | Dust noise, grains of sand through a resonant band-pass that jumps every beat, flanged into metal. |
| USER 8 | TEMPLE HORN | drone | FM6 |   | Own FM6 brass patch an octave deep that swells and opens like a huge horn. |
| USER 9 | STONE BOOM | hit | PHYS |   | A struck membrane with a deep pitch drop, driven, into a long reverb. |
| USER 10 | SIROCCO SURGE | fx | SUPER |   | A huge detuned saw stack climbing in pitch and brightness while a 16th-note pulse grows inside it, folded. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/ochre.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank slots.

These sounds are original FM-1 patches made for nullwave.
