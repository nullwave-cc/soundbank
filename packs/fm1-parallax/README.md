# Parallax

Vast space and organ: pulsing pedal pipes, a ticking clockwork, a blooming lead, glass bells, a cathedral that swells, frozen hours, a void that blooms and a sweep across the stars.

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
| USER 3 | PEDAL DEPTHS | bass | WHEEL | 1 BASS | Organ pedal pipes with the sub drawbar out, pulsing every beat: the filter and level breathe at full depth, the rotor turning. |
| USER 6 | CLOCKWORK | motion | PHYS | 2 MOTION | A tiny struck metal tick repeated in eighths, swinging left and right with the beat: time passing. |
| USER 9 | NEBULA LEAD | lead | SUPER | 3 LEAD | A wide morphing stack, legato, its shape blooming with ENV 2 and turning every beat, into a long echo. |
| USER 12 | GLASS BELLS | keys | FM6 | 4 KEYS | Own FM6 bell patch at glassy ratios, every note placed somewhere else in the stereo field. |
| USER 15 | CATHEDRAL | pad | WHEEL | 5 PAD | Full pipe organ that swells from closed to open over seconds, slow rotor, the biggest reverb. |
| USER 18 | ORBIT KIT | drums | DRUM | 6 DRUMS | Deep kit tuned down and softened, far away in reverb and echo. |
| USER 21 | FROZEN HOURS | texture | SUPER |   | A wide morphing stack drifting out of tune, its shape and tone turning over four bars: time held still. |
| USER 24 | VOID BLOOM | drone | SUPER |   | Wide triangle stack over a heavy sub, its tone drifting over two bars, a phaser crawling. |
| USER 27 | HULL STRIKE | hit | FM6 |   | FM6 metal with a low thud, its pitch falling, echoing away. |
| USER 30 | STAR SWEEP | fx | SUPER |   | A massive detuned saw cloud through a resonant filter that sweeps up and down over two bars, flanged, as wide as it goes. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category and its own user slot),
a portable description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice.
`banks/parallax.syx` holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank
slots.

These sounds are original FM-1 patches made for nullwave.
