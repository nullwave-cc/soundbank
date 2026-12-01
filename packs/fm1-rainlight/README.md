# Rainlight

A rain-soaked city at night: a warm brass polysynth swelling over the skyline, glass bells echoing off wet streets, a smoky reed lead, slow strings, metallic rain, distant thunder and an analog kit in a big room.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The same
layout as every nullwave FM-1 pack: its first six sounds are a band for channels 1–6 (bass, motion, lead, keys, pad,
drums), then a texture, a drone, a hit and an effect.

The FM-1 packs each take a block of ten user slots: Ochre USER 1–10, Gunmetal 11–20, Parallax 21–30, and Rainlight
USER 31–40, in the order of the table below; on fm1 1.0 (64 user slots) all four fit at once. On fm1 0.1.x, which has
32 user slots, the nullwave editor puts Rainlight's sounds in the slots that are free, names the slots it would
replace, says what doesn't fit and asks first. You can also play any of its sounds on a channel, or put the first six
on channels 1–6, without keeping them.

| Sound | Category | Engine | Channel | What makes it |
| --- | --- | --- | --- | --- |
| NIGHT SUB | bass | ANALOG | 1 BASS | A warm saw sub, glided, its filter breathing over two bars. |
| GLASS ECHO | motion | FM6 | 2 MOTION | Own FM6 glass bell patch drowned in a long echo and reverb, each note placed somewhere else. |
| SMOKE REED | lead | VOICE | 3 LEAD | A reed lead from the formant voice, gliding, its vowel opening, breathy, with a late vibrato. |
| SKYLINE BRASS | keys | SUPER | 4 KEYS | A huge detuned saw stack whose filter swells open over seconds, as wide as the chorus goes. |
| RAIN STRINGS | pad | SUPER | 5 PAD | Slow morphing strings drifting out of tune, chorused, the filter turning over four bars. |
| WET ROOM KIT | drums | DRUM | 6 DRUMS | The 80s kit tuned down a little, in a very big room. |
| METAL RAIN | texture | NOISE |   | Dust noise, bright and resonant, flanged into rain on metal, wandering across the stereo field. |
| UNDERPASS | drone | SUPER |   | A detuned triangle stack over a heavy sub, the phaser crawling, the filter drifting over four bars. |
| FAR THUNDER | hit | NOISE |   | Low noise rolling in and dropping in pitch, far away in the longest reverb. |
| TOWER RISE | fx | SUPER |   | A wide saw stack rising in pitch and brightness while the phaser speeds up. |

The pack follows the FM-1 sounds standard (github.com/nullwave-cc/fm1-sounds-standard): `pack.json`, then each sound
in `sounds/` as a `.fm1sound.json`, in the pack's order. Each sound carries nullwave's own block (`native.nullwave`:
the preset exactly as the FM-1 keeps it, its values named as the FM-1 shows them, its category), a portable
description in real units for other firmwares, and for FM6 sounds the patch as a DX7 voice. `banks/rainlight.syx`
holds the pack's FM6 sounds as a DX7 32-voice bank, for a DX7, its emulations, or FM6's bank slots.

These sounds are original FM-1 patches made for nullwave.
