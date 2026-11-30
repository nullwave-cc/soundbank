<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logotype-dark.svg">
    <img src="assets/logotype-light.svg" width="420" alt="nullwave">
  </picture>
</p>

# nullwave soundbank

The sounds nullwave products download: recorded instruments for nullwave learn, and later sounds and presets
for the FM-1 and samples for nullwave create.

## How it is laid out

Each pack has its own folder in `packs/`, with:

- `README.md`: what the pack is, who made it and which product uses it.
- `LICENSE.txt`: the pack's own licence. Packs come from different authors, so each keeps its terms.
- `pack.json`: its files, with their sizes and SHA-256, and the release they are attached to.

The FM-1 packs follow the [FM-1 sounds standard](https://github.com/nullwave-cc/fm1-sounds-standard): their
`pack.json` is also the standard's (`fm1pack`, the sounds in order, the licence, the rights), each sound is a
`sounds/<name>.fm1sound.json` and `banks/<pack>.syx` holds the pack's FM6 sounds as a DX7 32-voice bank. nullwave's own
layout (the user slots, the channels, the pack's short name) is in the `native.nullwave` blocks, so the editor plays
each sound exactly as it was made, and any firmware or tool that reads the standard gets the sounds too.

`index.json` lists every pack, so a product can find the ones meant for it (`"layout": "fm1pack"` marks a pack in the
standard).

The FM-1 packs share the FM-1's user slots, each sound naming its own slot. Ochre, Gunmetal and Parallax go by type:
USER 1–3 the basses, 4–6 the motion sounds, 7–9 the leads, 10–12 the keys, 13–15 the pads, 16–18 the drums, 19–21 the
textures, 22–24 the second basses and drones, 25–27 the hits, 28–30 the effects. Rainlight takes USER 31–40, in its
own order (bass, motion, lead, keys, pad, drums, texture, drone, hit, fx). All four packs fit at once on fm1 1.0,
which has 64 user slots; on fm1 0.1.x (32 slots) the editor puts Rainlight where there is room and says what doesn't
fit.

Small text files (presets, patch lists, sound files) can live in the pack's folder, in subfolders too, and so can a
pack's short previews (`previews/*.mp3`, a few seconds each), so a page can play them from the pack's folder. Other
audio and SoundFont files are attached to the soundbank's releases, never committed, so the repository stays small.
Releases are numbered for the whole soundbank (`1.0.0`, `1.1.0`, ...) and each one carries every pack's files. A
product downloads from:

```
https://github.com/nullwave-cc/soundbank/releases/download/<version>/<file>
```

Adding a pack or changing one makes a new release. Old releases stay, so older app versions keep working.

## Packs

| Pack | Used by | Licence |
| --- | --- | --- |
| [generaluser-gs](packs/generaluser-gs) | nullwave learn | GeneralUser GS licence (free to use and redistribute) |
| [fm1-ochre](packs/fm1-ochre) | FM-1 (nullwave editor) | MPL-2.0 |
| [fm1-gunmetal](packs/fm1-gunmetal) | FM-1 (nullwave editor) | MPL-2.0 |
| [fm1-parallax](packs/fm1-parallax) | FM-1 (nullwave editor) | MPL-2.0 |
| [fm1-rainlight](packs/fm1-rainlight) | FM-1 (nullwave editor) | MPL-2.0 |

## Adding a pack

1. Make `packs/<name>/` with its README, licence and `pack.json`.
2. Add it to the table above.
3. Make the next release and attach every pack's files to it.

Only add sounds whose licence allows redistribution, and keep the licence text with them.
