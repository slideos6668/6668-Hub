# Publishing finished 6668 Hub packages

The public repository contains the website, release metadata, documentation, and finished binary downloads only. **The desktop application's source code stays private and is never committed here.**

## Publishing process

1. Keep the current 6668 Hub source package on the maintainer's Windows PC or private storage.
2. Install Visual Studio with .NET desktop development (and preferably C++ desktop development), .NET 8 SDK, Node.js LTS, and GitHub CLI.
3. Run `gh auth login` with an account that can publish releases to this repository.
4. From the private/local source folder, run `Publish-Release.ps1 -Version "0.1.0"`.
5. The script builds and packages the Hub and Phasmophobia module locally, computes SHA-256 checksums, then uploads only the finished ZIP packages and checksum file to a GitHub Release.
6. The script updates both root release metadata and the copies under `docs/` used by GitHub Pages.

The script does not upload C#, C++, XAML, TypeScript, project files, or source archives.

## Before publishing

Test the Hub and module on Windows before creating a production release. Use a new semantic version for each release. The Downloads page reads GitHub Releases automatically; the Modules page and Hub update check read the published JSON feeds.

## Update safety

The current Hub checks for a newer stable release and offers a download link. It does not silently replace the running executable. A separate staged updater/bootstrapper with checksum verification, backup, restart coordination, and rollback is still required for fully automatic installation. Active modules and native bridges must not be replaced while they are in use.
