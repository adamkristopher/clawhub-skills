# Changelog

## 1.1.0 (November 28, 2026)

Security and transparency update after ClawHub's audit.

- **Nothing is saved unless you opt in.** Results come back in memory. Set `SAVE_RESULTS=true` in `.env`, or pass `save` on an API function, to keep JSON copies in `results/`. Before, every call saved automatically.
- **Storage is locked to the results folder.** Only the listed categories are accepted, so names like `../x` or absolute paths are refused, and loading only reads `.json` files inside `results/`. Saved files are private: 0600 for files, 0700 for folders.
- **SKILL.md declares what the skill needs and does:** required binaries, every environment variable, which API it calls, what it sends, and least-privilege advice for credentials.
- **`scripts/setup.sh` is gone.** The one install command is in SKILL.md.
- **`removeFromIndex` now requires `{ confirm: true }`** and is documented as destructive: it asks Google to drop the URL from Search. It's left out of the quick start.
- **Dependencies are pinned exactly and updated,** and `package-lock.json` is regenerated. This clears the critical protobufjs advisory and the high @grpc/grpc-js, brace-expansion, form-data and minimatch ones, with an override for uuid. `npm audit` now shows only moderate advisories, inside Google's own client libraries (gaxios → rimraf → glob/minimatch, and google-gax).
- **tsx and typescript are pinned devDependencies.** Run with `npm start` instead of an unpinned `npx tsx`.
- **About the "gaxios" finding:** gaxios is Google's own HTTP client (github.com/googleapis/gaxios), a dependency of googleapis. It isn't a typosquat of axios.

## 1.0.0

First release on ClawHub.
