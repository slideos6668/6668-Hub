# Update metadata

The live GitHub Pages feeds are:

- `updates/hub-stable.json` — stable Hub update manifest.
- `updates/modules.json` — module update metadata.
- `catalog/modules.json` — public module catalog.

The canonical copies are also kept at the repository root under `../updates/` and `../catalog/`. The publisher script updates both locations because GitHub Pages publishes from the `docs/` folder.

A manifest entry is only published after its matching release asset exists and its SHA-256 hash has been calculated. The updater should verify the checksum before offering or installing a package. Never force-unload a native bridge that may still be referenced by a game process.
