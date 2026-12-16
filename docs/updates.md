# Update metadata

`../updates/hub-stable.json` is the stable hub update manifest. `../updates/modules.json` lists module update metadata. `../catalog/modules.json` is the public module catalog.

A manifest entry must only be published after its matching release asset exists. The updater should download to a staging location, verify SHA-256 and publisher authenticity where configured, check compatibility, and defer replacement while the target module or native bridge is still in use. Never force-unload a bridge that may still be referenced by the game process.

The initial manifests deliberately contain no download URLs and use version `0.0.0`; they are placeholders and must not be interpreted as available releases.
