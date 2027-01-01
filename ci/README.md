# CI files — move these to `.github/workflows/`

GitHub only runs workflows that live in `.github/workflows/`, and the GitHub app connected to
this workspace is not allowed to write there. Move each file once:

| Staged here | Move to | What it does |
|---|---|---|
| `sync-game-source.yml` | `.github/workflows/sync-game-source.yml` | Mirrors the whole game (src, data, assets, tools) from `EA790/Data-of-velocity` into this repository — starts automatically as soon as it is moved |
| `android-signed-apk.yml` | `.github/workflows/android-signed-apk.yml` | Builds `velocity.apk` (arm64-v8a), signs it (release keystore if the secrets exist, debug otherwise), verifies the signature, uploads the artifact |

## How to move a file on github.com

1. Open the file in this repository.
2. Click the pencil (**Edit this file**).
3. Replace the name in the file-name field with the full new path, e.g.
   `.github/workflows/sync-game-source.yml`.
4. **Commit changes**.

Order matters only in that `sync-game-source.yml` should land first, so the game files exist
before the APK workflow runs on a push to `main` (the APK workflow also works before the
mirror, by checking out the source repository itself).
