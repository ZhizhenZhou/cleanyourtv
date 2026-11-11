# Dangbei box, Android 7.1.2 (SDK 25)

The fork's DBH2 test unit runs Android 7.1.2 (SDK 25). The other target is an Android 10 TV that the
upstream launcher already runs on; the owner wanted the same home screen on both.

## Why the fork lowers minSdk

Upstream [`launcher/app/build.gradle`](../../launcher/app/build.gradle) sets `minSdk 26` (Android
8.0). On this box `pm install` answers `INSTALL_FAILED_OLDER_SDK`, so the launcher half cannot even
start. The fork sets `minSdk 25`, keeps one APK for both sets, and adds the compatibility work
below. This is a fork-only extension: upstream `main` still stops at 26, and `PROMPT.md` still sends
a set below the launcher's `minSdk` to the debloat half.

## The five API differences

| Where | API 26 call | What the fork does on SDK 25 |
|---|---|---|
| [`MainActivity.java`](../../launcher/app/src/main/java/com/gathin/tvhome/MainActivity.java), [`Sun.java`](../../launcher/app/src/main/java/com/gathin/tvhome/Sun.java), [`Festival.java`](../../launcher/app/src/main/java/com/gathin/tvhome/Festival.java), [`SkyView.java`](../../launcher/app/src/main/java/com/gathin/tvhome/SkyView.java), [`ClockScene.java`](../../launcher/app/src/main/java/com/gathin/tvhome/ClockScene.java) | `java.time` (`LocalDate`, `LocalTime`, ...) | Core library desugaring is on in [`build.gradle`](../../launcher/app/build.gradle), so `java.time` ships in the APK instead of being rewritten to `Calendar`. |
| [`UiFont.java`](../../launcher/app/src/main/java/com/gathin/tvhome/UiFont.java) | `Resources.getFont` | A version check: on SDK 25 the font lookup returns `null` and the default typeface is used. It does not call `Typeface.createFromAsset`. |
| [`WallpaperCaptions.java`](../../launcher/app/src/main/java/com/gathin/tvhome/WallpaperCaptions.java) | `Files.readAllLines(file.toPath())` | A plain `BufferedReader` over `FileInputStream`, so no `java.nio.file` call is reached on SDK 25. |
| [`WallpaperPlayer.java`](../../launcher/app/src/main/java/com/gathin/tvhome/WallpaperPlayer.java) | `Bitmap.Config.HARDWARE` | On SDK 25 the decoded software bitmap is returned as it is; the HARDWARE copy is only made on API 26 and newer. |
| [`MainActivity.java`](../../launcher/app/src/main/java/com/gathin/tvhome/MainActivity.java) | `TvInputManager` calls | `tvInputAnswers()` probes `getTvInputList()` once, catches `RuntimeException`, and skips callback registration and input listing when the `tv_input` service is absent. The box has the `TvInputManager` object but no service behind it, so every call used to throw NPE. |

## The touch-mode focus bug

Android 7 starts in touch mode. `View.requestFocus()` returns `false` for a view that is not
focusable in touch mode, so the `RecyclerView` took the focus in the first layout pass. Home then
started with no tile focused: the hero, the glass and the ambient light stayed hidden, the screen
looked empty, and it took a key press to leave touch mode before anything responded.

The fix in `5889ae18` has two parts, and one without the other is not enough:

- [`AppAdapter.java`](../../launcher/app/src/main/java/com/gathin/tvhome/AppAdapter.java) marks the
  tile card focusable in touch mode (`setFocusableInTouchMode(true)`);
- [`MainActivity.java`](../../launcher/app/src/main/java/com/gathin/tvhome/MainActivity.java) lays
  the content out once at the end of `onCreate()`, because the padding that parks the dock at the
  bottom is only worked out from that first layout pass; without it the tiles sit too high and the
  focus search finds nothing to move to.

Android 10 never showed the bug.

## Commit map

| Commit | What it does |
|---|---|
| `58d368cf` | Raises the fork's CI APK budget to 2 MB. |
| `8ff58778` | `minSdk 25`, core library desugaring, and the five API fixes above. |
| `5889ae18` | The touch-mode focus fix: focusable tile cards plus the early layout pass. |
| `9c57194e` | Merge of upstream `main`; temporarily uses upstream's `minSdk 26`, 576 KB gate and `WallpaperCaptions` so the upstream suite is green. |
| `9ed2c5ed` | Re-applies `minSdk 25`, desugaring, the 2 MB budget and the `BufferedReader` path, and updates the fork's docs and tests. |

`ac8fd4b1` (the fork's dock, inputs and settings defaults) is a separate personal change, not part of
the Android 7 work.

## Verification and limits

- The box boots into Home without a key press; the Android 10 TV still runs the same APK.
- After `9ed2c5ed`, `CLEANYOURTV_STRICT=1 tools/venv/bin/python -m unittest discover -s tests -v`
  reports 3,439 tests, 89 skipped, OK.
- The launcher build itself is the normal [`launcher/build-and-install.sh`](../../launcher/build-and-install.sh)
  (or its PowerShell twin); this note does not claim a build from this checkout.
- Upstream `main` still says `minSdk 26` and a 576 KB APK gate. The fork's `AGENTS.md`,
  `CONTRIBUTING.md` and `docs/workflows/translation.md` say 25 and 2 MB; keep them in sync with
  [`build.gradle`](../../launcher/app/build.gradle) and `.github/workflows/ci.yml`.

## Gotchas for the next merge

- Keep `minSdk 25` on its own line with no trailing comment. `build-and-install.sh` and
  `build-and-install.ps1` read the line with a strict end-of-line regex; a comment after the number
  silently skips the pre-flight SDK check, and the TV only answers `INSTALL_FAILED_OLDER_SDK` after
  the build and push.
- `WallpaperCaptions.java` has already replaced `Files.readAllLines(file.toPath())` with a
  `BufferedReader`. Upstream's `tests/test_mtek_android7_note.py` expects `toPath()` to still be in
  the file, because that note describes a fork that would replace it. The fork's test checks the
  three remaining API calls instead; do not restore `toPath()` just to satisfy the upstream test.
- The fork's APK budget is 2 MB. Upstream's 576 KB gate is not the fork's gate, and the fork's
  `AGENTS.md`/`CONTRIBUTING.md`/translation recipe carry the 2 MB number.
