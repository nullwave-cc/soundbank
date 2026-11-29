# Rainlight

A rain-soaked city at night: a warm brass polysynth swelling over the skyline, glass bells echoing off wet streets, a smoky reed lead, slow strings, metallic rain, distant thunder and an analog kit in a big room.

Ten sounds for the FM-1, made for nullwave's firmware, from its oscillators and modulation only (no samples). The same
layout as every nullwave FM-1 pack: its first six sounds are a band for channels 1–6 (bass, motion, lead, keys, pad,
drums), then a texture, a drone, a hit and an effect.

Ochre, Gunmetal and Parallax fill USER 1–30 by type, so Rainlight has no slots of its own: the nullwave editor sends it
from the start you pick (by default the first ten empty user slots in a row, else USER 1), names the slots it would
replace and asks first. You can also play any of its sounds on a channel, or put the first six on channels 1–6, without
keeping them.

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

`sounds.json` is the pack: a `nullwave-pack` file holding each sound as a `nullwave-preset` (the format the editor
imports and exports, described in the fm1 repository's `docs/EDITOR-PROTOCOL.md`), each with its `category`.

These sounds are original FM-1 patches made for nullwave.
