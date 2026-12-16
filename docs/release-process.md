# Publishing a 6668 Hub release

The website reads public GitHub Releases automatically. The module directory reads `catalog/modules.json`. The Hub and module update feeds live in `updates/`.

## One-time source setup

The repository currently contains the website and release metadata, not the desktop application source. Put the contents of the current 6668 Hub source package into the repository's `app/` folder (so `app/Build-Hub.ps1`, `app/Hub.Desktop/`, `app/Frontend/`, and `app/Plugins.Phasmophobia/` exist). Keep `docs/`, `updates/`, and `catalog/` at the repository root.

## Build and publish

1. Open **Actions → Build and publish 6668 Hub release**.
2. Choose **Run workflow** and enter a version such as `0.1.0`, or push a tag such as `v0.1.0`.
3. GitHub Actions builds the Windows x64 Hub and Phasmophobia module on a Windows runner.
4. The workflow creates a GitHub Release containing the Hub ZIP, standalone module ZIP, and `SHA256SUMS.txt`.
5. It updates `updates/hub-stable.json`, `updates/modules.json`, and `catalog/modules.json` with actual release URLs and SHA-256 hashes. GitHub Pages then serves the updated catalog.

Do not publish a release from an untested build. Test the Hub and module on a clean Windows machine before tagging a production release.

## Update safety

- The manifests are metadata, not an updater by themselves. The desktop app must fetch the stable manifest, compare semantic versions, download to a staging directory, verify SHA-256, and only then offer/apply the update.
- Never execute a downloaded file before its checksum is verified.
- Do not replace the running Hub executable in place. A separate updater/bootstrapper should stage the replacement, wait for the Hub to exit, back up the current install, apply the new files, and roll back if validation fails.
- Do not update or remove an active module. Deactivate it first; modules with native bridges may need the game process to exit before their files can safely be replaced.
- The Phasmophobia module version is read from `app/Plugins.Phasmophobia/plugin.json`.

## Current state

No release is published yet. The manifests intentionally contain no download URLs or hashes, so the website will not offer an unverified download.
