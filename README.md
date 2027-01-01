# Velocity — game + signed Android APK

This repository holds the **Velocity game** (Godot project, `src/`, `data/`, `assets/`, `tools/`,
docs) plus GitHub Actions workflows that keep it in sync with the source repository and build +
**sign** the Android APK.

- Upstream source: `EA790/Data-of-velocity`
- This repository: a mirror of that game plus the signing/APK pipeline

The APK workflow builds whatever is in this repository, so pushing a change here (a JSON file
under `data/`, a script under `src/`) produces a fresh signed APK on the next push to `main`.

## Enabling the workflows (one time, ~30 seconds)

The GitHub app connected to this workspace can write normal files but not
`.github/workflows/**`, so both workflows are staged in `ci/` and must be moved once:

| Staged file | Move to |
|---|---|
| `ci/sync-game-source.yml` | `.github/workflows/sync-game-source.yml` |
| `ci/android-signed-apk.yml` | `.github/workflows/android-signed-apk.yml` |

On github.com: open the file → **pencil (Edit)** → put the full new path in the file-name
field → **Commit changes**. Do `sync-game-source.yml` first: it runs immediately and mirrors
the whole game (including the 4 `.glb` car models and 18 `.blend` sources, ~68 MB) into this
repository as `github-actions[bot]`.

(Alternative: give the connected GitHub app the *workflows* permission and ask Freecode to
push straight into `.github/workflows/`.)

## Repository layout

```
project.godot, export_presets.cfg   Godot project (mirrored)
src/                                GDScript gameplay code
data/                               Game data (JSON: cars, brands, races, tuning, store, ...)
assets/models, assets/blender       Car models (.glb) and Blender sources (.blend)
tools/                              Asset pipeline and pinned tool bootstraps
ci/                                 Staged workflow files (move to .github/workflows/ to enable)
  sync-game-source.yml              Mirrors the whole game from the source repository
  android-signed-apk.yml            Builds + signs the APK, uploads it, optional Release asset
```

## Keeping the game up to date

`Sync game source` clones `SOURCE_REPO` (default `EA790/Data-of-velocity`) at `SOURCE_REF`
(default `main`) and mirrors it here, excluding `.git`, `.github` and `ci/` so this
repository's own workflows survive. Run it again from **Actions → Sync game source → Run
workflow** after the upstream game changes — it is a true mirror, so upstream deletions are
applied too.

## How the APK workflow works

`android-signed-apk.yml` (name: **Signed Android APK**):

1. Checks out this repository and the game source repository (`SOURCE_REPO`, default
   `EA790/Data-of-velocity`).
2. Assembles the build tree: this repository's files if `project.godot` is here, otherwise the
   source repository with this repository's `data/` overlaid on top.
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
workflow** (optional `source_ref`, optional `release_tag`).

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

- `data/` is validated by the schemas in `data/schemas/`; keep it JSON-only and data-driven.
- Large binaries are fine in git here (largest file is an 18 MB `.glb`), but a full clone is
  ~120 MB, so prefer shallow clones in CI.
- The repository is spelled `velocity-andriod` as requested — rename it under Settings if it
  was meant to be `velocity-android` (GitHub keeps redirects for the old name).
