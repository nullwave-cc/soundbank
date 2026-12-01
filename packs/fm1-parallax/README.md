# Parallax

Vast space and organ: pulsing pedal pipes, a ticking clockwork, a blooming lead, glass bells, a cathedral that swells, frozen hours, a void that blooms and a sweep across the stars.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The
nullwave editor sends the whole pack in one go, or the sounds you tick, and can put the first six straight onto the
six channels.

The FM-1 packs each take a block of ten user slots: Ochre USER 1–10, Gunmetal 11–20, Parallax 21–30, Rainlight 31–40,
all four at once on fm1 1.0 (64 user slots). Parallax's are USER 21–30, in the same order as every pack: its first six
sounds are a band for channels 1–6 (bass, motion, lead, keys, pad, drums), then a texture, a drone or second bass, a
hit and an effect.

| Slot | Sound | Category | Engine | Channel | What makes it |
| --- | --- | --- | --- | --- | --- |
| USER 21 | PEDAL DEPTHS | bass | WHEEL | 1 BASS | Organ pedal pipes with the sub drawbar out, pulsing every beat: the filter and level breathe at full depth, the rotor turning. |
| USER 22 | CLOCKWORK | motion | PHYS | 2 MOTION | A tiny struck metal tick repeated in eighths, swinging left and right with the beat: time passing. |
| USER 23 | NEBULA LEAD | lead | SUPER | 3 LEAD | A wide morphing stack, legato, its shape blooming with ENV 2 and turning every beat, into a long echo. |
| USER 24 | GLASS BELLS | keys | FM6 | 4 KEYS | Own FM6 bell patch at glassy ratios, every note placed somewhere else in the stereo field. |
| USER 25 | CATHEDRAL | pad | WHEEL | 5 PAD | Full pipe organ that swells from closed to open over seconds, slow rotor, the biggest reverb. |
| USER 26 | ORBIT KIT | drums | DRUM | 6 DRUMS | Deep kit tuned down and softened, far away in reverb and echo. |
| USER 27 | FROZEN HOURS | texture | SUPER |   | A wide morphing stack drifting out of tune, its shape and tone turning over four bars: time held still. |
| USER 28 | VOID BLOOM | drone | SUPER |   | Wide triangle stack over a heavy sub, its tone drifting over two bars, a phaser crawling. |
| USER 29 | HULL STRIKE | hit | FM6 |   | FM6 metal with a low thud, its pitch falling, echoing away. |
| USER 30 | STAR SWEEP | fx | SUPER |   | A massive detuned saw cloud through a resonant filter that sweeps up and down over two bars, flanged, as wide as it goes. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/parallax.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank
slots.

These sounds are original FM-1 patches made for nullwave.
