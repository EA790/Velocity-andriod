# Velocity — game data + signed Android APK

This repository holds **Velocity's game data only** (`data/**`, JSON) plus GitHub Actions
workflows that keep the data in sync and build + **sign** the Android APK.

- Game source (Godot project, GDScript, models, export preset): `EA790/Data-of-velocity`
- Game data (cars, brands, races, tuning, store, blacklist, world map, credits, schemas):
  this repository, under `data/`

The APK workflow overlays this repo's `data/` on top of the source project before exporting,
so editing a JSON file here and pushing to `main` produces a fresh APK with the updated data.

## Enabling the workflows (one time, ~30 seconds)

The GitHub app connected to this workspace can write normal files but not
`.github/workflows/**`, so the two workflows are staged in `ci/` and must be moved once:

| Staged file | Move to |
|---|---|
| `ci/sync-game-data.yml` | `.github/workflows/sync-game-data.yml` |
| `ci/android-signed-apk.yml` | `.github/workflows/android-signed-apk.yml` |

On github.com: open the file → **pencil (Edit)** → put the full new path in the file-name
field → **Commit changes**. Do `sync-game-data.yml` first: it runs immediately, imports all
37 JSON files into `data/` and pushes them as `github-actions[bot]`.

(Alternative, if you prefer: give the connected GitHub app the *workflows* permission and ask
Freecode to push them directly to `.github/workflows/`.)

## Repository layout

```
data/                          Game data (JSON only, loaded at runtime from res://data/)
  assets/ blacklist/ brands/ cars/ cockpits/ graphics/ races/ schemas/ store/ tuning/ world/
  credits.json
ci/                            Staged workflow files (move to .github/workflows/ to enable)
  android-signed-apk.yml       Builds + signs the APK, uploads it, optional Release asset
  sync-game-data.yml           Imports missing data/** from the game source repository
.github/workflows/             Enabled workflows (GitHub only runs files here)
```

## Keeping `data/` up to date

`Sync game data` clones the game source repository and copies in **only the files that are
missing here** — it never overwrites an edit you made in this repository. Run it again from
**Actions → Sync game data → Run workflow** after the source adds new JSON.

## How the APK workflow works

`android-signed-apk.yml` (name: **Signed Android APK**):

1. Checks out this repository (`data/`) and the game source repository
   (`EA790/Data-of-velocity`, override with the repository variable `SOURCE_REPO`).
2. Assembles the build tree: source project first, then this repo's `data/` on top. If a full
   Godot project ever lives in this repository, that copy is used as-is.
3. Installs JDK 17, Android SDK (platform 34 / build-tools 34.0.0) and Godot 4.8-stable with
   its Android export templates.
4. Imports the project and exports `build/velocity.apk` (arm64-v8a, `com.shutberry.velocity`).
5. **Signs it:**
   - Four signing secrets set → **release-signed APK** (`--export-release` with your keystore;
     keep the same key for every store update).
   - Not set → **debug-signed APK** for testing only (not usable for store updates).
6. Verifies the signature with `apksigner` and prints the certificate SHA-256.
7. Uploads the APK as the workflow artifact `velocity-apk` (30 days).
8. On a `v*` tag, or with the `release_tag` input set, attaches the APK to that GitHub Release.

Triggers: every push to `main`, and manual runs from **Actions → Signed Android APK → Run
workflow** (optional `source_ref` to build another branch/tag/SHA of the source, optional
`release_tag`).

## Signing secrets (add in the GitHub UI, never in chat or files)

Repository → **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | `base64 -w0 release.keystore` (base64 of your release keystore) |
| `ANDROID_KEYSTORE_PASSWORD` | keystore password |
| `ANDROID_KEY_ALIAS` | key alias inside the keystore |
| `ANDROID_KEY_PASSWORD` | key password |

Optional: `SOURCE_REPO_TOKEN` — only if `SOURCE_REPO` points at a private repository.

The workflow decodes the keystore into `$RUNNER_TEMP` for the life of the job; the keystore
file itself is never committed to this repository.

### Creating a release keystore (on your own machine, once)

```bash
keytool -genkeypair -v -keystore release.keystore -alias velocity \
  -keyalg RSA -keysize 2048 -validity 10000 -storetype PKCS12
base64 -w0 release.keystore > release.keystore.b64   # paste into ANDROID_KEYSTORE_BASE64
```

Keep `release.keystore` and its passwords backed up somewhere safe: Android only accepts
updates signed with the same key.

You can also upload the secrets from your machine:

```bash
gh secret set ANDROID_KEYSTORE_BASE64 < release.keystore.b64
gh secret set ANDROID_KEYSTORE_PASSWORD
gh secret set ANDROID_KEY_ALIAS
gh secret set ANDROID_KEY_PASSWORD
```

## Notes

- `data/` is validated by the schemas in `data/schemas/`; keep it JSON-only and data-driven
  (no code in this repository).
- The workflow builds the source repo's `main` unless `source_ref` says otherwise, so it
  always uses the current engine code; only the data comes from here.
- The repository is spelled `velocity-andriod` as requested — rename it under Settings if it
  was meant to be `velocity-android` (GitHub keeps redirects for the old name).
