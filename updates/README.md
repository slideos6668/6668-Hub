# Update feeds

- `hub-stable.json`: latest stable desktop Hub release.
- `modules.json`: latest stable module package versions.

A feed entry is installable only when it has a release URL and a SHA-256 hash. The build-and-release GitHub Actions workflow writes these values after packaging and publishing actual release assets.

The desktop application still needs a client-side updater that fetches these feeds, validates SHA-256, stages updates safely, and defers replacement until the Hub/module is not running. Publishing a manifest does not itself update an installed app.
