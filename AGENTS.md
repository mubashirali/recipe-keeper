# AGENTS.md

Guide for AI coding agents working on **Recipe Keeper** (`com.mobiapps.recipekeep`): an offline-first Android recipe app with typed fields, photos and voice notes, supported in 9 languages, monetised with AdMob banners.

## Stack

- Kotlin 2.1, Android Views + ViewBinding (no Compose), Material 3, Navigation component with Safe Args
- Hilt (DI), Room 2.7 (DB), Coroutines/StateFlow, kotlinx-serialization, Coil
- AdMob banners + Google UMP consent
- `minSdk 24`, `targetSdk 36`, Java 11, Gradle Kotlin DSL with a version catalog (`gradle/libs.versions.toml`)

## Commands

```bash
./gradlew :app:assembleDebug            # debug APK
./gradlew :app:testDebugUnitTest        # JVM unit tests
./gradlew :app:connectedDebugAndroidTest  # instrumented tests (needs a device/emulator)
./gradlew :app:assembleRelease          # R8-minified release (needs signing, see below)
```

Run the unit tests after any change to `util/` or the data layer.

## Layout

`app/src/main/java/com/mobiapps/recipekeep/`

| Path | Purpose |
|---|---|
| `data/local/` | Room: `RecipeDatabase`, DAOs, entities, type converters |
| `data/repository/` | `RecipeRepositoryImpl` (also deletes audio files on recipe delete) |
| `domain/model/` | `Recipe` and friends (plain Kotlin models) |
| `di/` | Hilt modules (`DatabaseModule` registers the Room migrations) |
| `ui/dashboard`, `ui/creator`, `ui/viewer` | Screens: Fragment + ViewModel each |
| `ui/common/` | Shared UI, e.g. `AudioClipList` |
| `util/` | `AudioRecorder`, `AudioPlayer`, `AudioFiles`, `RecipeDraftRules`, `Difficulty` |

Specs and plans live in `docs/superpowers/` (voice-recording design is the reference for audio behaviour). `projectRoadmap.md` holds planned features.

## Conventions

- **Pure logic goes in `util/` with a JVM unit test** (see `RecipeDraftRules`, `AudioFiles.sweepOrphans`). Keep Android types out of it.
- **No hardcoded user-facing text.** Add strings to `res/values/strings.xml`, use `getString`/`str(R.string.*)`. Use `tools:text` for design-time samples in layouts.
- **ViewBinding only**; null `_binding` in `onDestroyView` and guard async callbacks with `_binding?`.
- Fragments collect flows inside `repeatOnLifecycle(STARTED)`.
- Layouts must work in RTL (use `start`/`end`, `autoMirrored` icons) and respect system bar insets (edge-to-edge is enforced; `MainActivity.applySystemBarInsets()` pads the root).
- Toolbar action views ignore layout margins; use wrapper padding (see `action_save_button.xml`).

## Localization

Supported: en (default), es, ar, pt-BR, de, fr, zh-CN, fil, id.

When adding or changing a string:
1. Add it to `values/strings.xml` and **every** `values-*` folder (folders: `es`, `ar`, `pt-rBR`, `de`, `fr`, `zh-rCN`, `fil`, `in`; Indonesian uses the legacy `in` folder).
2. Keep format args identical (`%1$d`, `%1$s`).
3. Escape apostrophes (`\'`) and double quotes in values.
4. A new language also needs an entry in `res/xml/locales_config.xml`.

Translations are AI-written and unreviewed by native speakers.

Do not localize: `app_name`, units (g, tsp), user content, tags. Difficulty is **stored as English keys** (`Easy`/`Medium`/`Hard`); only the label is localized via `difficultyLabel()`. Never change the stored values.

## Data and migrations (high risk)

- DB is at **version 3**. Migrations are registered in `DatabaseModule`.
- `fallbackToDestructiveMigration()` is still enabled, so **a schema change without a registered `Migration` silently wipes all user recipes.** Always add and register a migration and bump the version together.
- Recipe audio paths are stored in `recipes.audioPaths` (JSON list).

## Voice notes

- Audio is AAC `.m4a`, stored under `getExternalFilesDir()/audio` (`AudioFiles.dir`), one file per clip, 10-minute cap per take.
- The `audio/` folder is **excluded from Auto Backup** (`backup_rules.xml`, `data_extraction_rules.xml`) for privacy. Keep it excluded.
- `RecipeKeeperApp` sweeps orphaned clips at start (24h grace). Clip lifecycle bookkeeping lives in `RecipeCreatorViewModel`; read it before changing save/delete/record flows.
- Mic permission is requested at runtime; the app declares the microphone as optional hardware.

## Ads

- Banner `AdView` on the dashboard and viewer; consent via UMP; ad unit IDs are real production IDs.
- **Never tap live ads or add code that does.** Use Google's test IDs (`ca-app-pub-3940256099942544/...`) for any experiment, and don't commit changes to the production IDs.
- Do not comment out or remove ad code without being asked.

## Release and signing

- Version lives in `app/build.gradle.kts` (`versionCode`, `versionName`). **Bump both for every upload**; Play rejects a reused `versionCode`.
- R8 is on for release (`isMinifyEnabled`, `isShrinkResources`); keep rules go in `app/proguard-rules.pro`. After changing dependencies, smoke-test a release build.
- **Signing config is currently broken**: it points to a keystore filename that doesn't exist and contains a hardcoded password (also present in git history). Do not copy, print or commit credentials. Build release bundles through Android Studio's Generate Signed App Bundle.
- Never commit `*.jks`/keystores (`1recipeKeep2026.jks` is untracked on purpose) or `local.properties`.

## Testing on an emulator

- The emulator may be shared with other tools/sessions; check the foreground app before changing density, locale, night mode or airplane mode, and restore anything you change.
- Release builds are not debuggable, so `run-as` only works with debug builds.
- Per-app locale for testing: `adb shell cmd locale set-app-locales com.mobiapps.recipekeep --locales <tag>`.
- Store screenshots (`store-screenshots/`, 1344x2992, dark mode) are generated by seeding demo recipes into the app DB; don't commit screenshots of real user data.

## Git

- Conventional commit prefixes (`feat:`, `fix:`, `docs:`, `refactor:`). One logical change per commit.
- Commits are GPG-signed (`commit.gpgsign`). If Android Studio can't find `gpg`, set `git config --global gpg.program /opt/homebrew/bin/gpg`.
- Keep `.DS_Store`, keystores and build output out of commits.

## Data privacy

Do not put real recipes tied to a person, user audio, or any PII in tests, fixtures, screenshots or logs. Use clearly fake demo data.
