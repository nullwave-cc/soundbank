# Parallax

Vast space: pipe organ, a ticking bell, a choir of air and a pad as wide as a horizon. Patient and huge.

Ten sounds for the FM-1, made for nullwave's firmware. The nullwave editor sends the whole pack in one go: each
sound goes into a user slot, from USER 21 to USER 30, and the first six can go straight onto the six
channels. The FM-1 has 32 user slots, so all three packs fit at once.

| Slot | Sound | Engine | Channel | Tags |
| --- | --- | --- | --- | --- |
| USER 21 | PEDAL ORGAN | WHEEL | 1 BASS | bass organ deep |
| USER 22 | CLOCKWORK BELL | PHYS | 2 ARP | arp bell ticking |
| USER 23 | CELESTE FLUTE | WHEEL | 3 LEAD | lead organ flute |
| USER 24 | STAR CATHEDRAL | WHEEL | 4 KEYS | keys organ cathedral |
| USER 25 | VAST HORIZON | SUPER | 5 PAD | pad wide space |
| USER 26 | DISTANT KIT | DRUM | 6 DRUMS | drums soft heartbeat |
| USER 27 | ORGAN SWELL | WHEEL |   | pad organ swell |
| USER 28 | ICE CHOIR | VOICE |   | pad choir air |
| USER 29 | SOLAR WIND | NOISE |   | texture air fx |
| USER 30 | DRIFTING BELLS | PHYS |   | keys bell space |

`sounds.json` is the pack: a `nullwave-pack` file holding each sound as a `nullwave-preset` (the format the editor
imports and exports, described in the fm1 repository's `docs/EDITOR-PROTOCOL.md`).

These sounds are original FM-1 patches made for nullwave.
