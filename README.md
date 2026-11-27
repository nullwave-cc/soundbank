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

Small text files (presets, patch lists) can live in the pack's folder. Audio and SoundFont files are attached
to a GitHub release named after the pack and its version (`generaluser-gs-v1`), never committed, so the
repository stays small. A product downloads from:

```
https://github.com/nullwave-cc/soundbank/releases/download/<pack>-v<version>/<file>
```

A new version of a pack is a new release; old releases stay, so older app versions keep working.

## Packs

| Pack | Used by | Licence |
| --- | --- | --- |
| [generaluser-gs](packs/generaluser-gs) | nullwave learn | GeneralUser GS licence (free to use and redistribute) |

## Adding a pack

1. Make `packs/<name>/` with its README, licence and `pack.json`.
2. Create a release `<name>-v1` and attach the files.
3. Add it to the table above.

Only add sounds whose licence allows redistribution, and keep the licence text with them.
