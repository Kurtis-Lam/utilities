# Instructions for AI assistants working on Utilities

Do these in every change, without being asked:

1. Compare your result with the files you were given and work out what actually changed.
2. Raise the number in `VERSION.txt` (format `x.y.z`, no `v` prefix): patch for fixes, minor for new features, major for breaking changes.
3. Add a matching `## [x.y.z] - YYYY-MM-DD` section at the top of `CHANGELOG.md` with short, user-facing bullet points. It becomes the GitHub release notes.
4. Never commit `botconfig.json`, `firebase_key.json`, `opencode.json`, `keys.txt`, or `*.zip`.
5. Keep cogs modular under `cogs/` and preserve existing command names and MongoDB schemas.
6. Run Python syntax checks before finishing (`python3 -m py_compile main.py cogs/*.py`).
7. Commit each changed file separately with its own commit message (one file per commit), and include `VERSION.txt` and `CHANGELOG.md` when releasing.

## Workflows

- **`.github/workflows/ci.yml`** — Runs CI checks on pushes and pull requests.
- **`.github/workflows/release.yml`** — Reads `VERSION.txt` and the matching `## [<version>]` section from `CHANGELOG.md`, then creates or updates the `v<version>` GitHub Release.
