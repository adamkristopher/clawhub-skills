# Changelog

## 1.1.0 (November 28, 2026)

Security and transparency update after ClawHub's audit.

- **Nothing is saved unless you opt in.** Results come back in memory. Set `SAVE_RESULTS=true` in `.env`, or pass `save` on an API function, to keep JSON copies in `results/`. Before, every call saved automatically.
- **Storage is locked to the results folder.** Only the listed categories are accepted, so names like `../x` or absolute paths are refused, and loading only reads `.json` files inside `results/`. Saved files are private: 0600 for files, 0700 for folders.
- **SKILL.md declares what the skill needs and does:** required binaries, every environment variable, which API it calls, what it sends, and least-privilege advice for credentials.
- **`scripts/setup.sh` is gone.** The one install command is in SKILL.md.
- **Dependencies are pinned exactly:** `dataforseo-client==1.0.48` and `python-dotenv==1.2.4`.
- **Known, not fixable here:** `dataforseo-client` (every release, 1.x and 2.x) requires `urllib3<2.2.3`, which has published advisories. Install in a virtual environment, and update when DataForSEO lifts the cap.

## 1.0.0

First release on ClawHub.
