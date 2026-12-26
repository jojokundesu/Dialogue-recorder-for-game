# Voice-to-Code Studio — Project Handoff

**Date:** 2026-12-25 (UTC)

**Current branch:** `arena/844602c0-dialogue-recorder-for-game`

**Base commit:** `035a025077373578e530061db64c71799cc08095`

**Project:** Offline, phone-first voice recording, character-voice shaping, dialogue CSV import, and game-dialogue code export

**Primary audience:** The next AI model or developer receiving this project

## 1. Read this first

This is a **source-complete offline web app plus a Capacitor Android wrapper that has not been compiled or tested on a phone**. It is not yet a verified installable APK.

The most important facts are:

- The canonical application is the single file `index.html` at the repository root. It is intended to work entirely offline, with no runtime CDN, remote script, remote font, account, or server dependency.
- The Capacitor wrapper sources exist locally, including the Android manifest, Gradle files, native activity, plugin configuration, backup rules, and FileProvider configuration.
- `index.html` was committed and pushed to the current branch as commit `acc4cf8f2c75395ded84f8e47349e802755a5f93` (`Add complete offline voice recorder`).
- **The Android wrapper and several other project files were not included in that upload.** They remain local modified/untracked files unless a later upload is performed. Do not assume that a fresh clone of the remote branch contains them.
- `npm run build:android` was attempted. Capacitor sync completed, but Gradle stopped before compilation because Java was unavailable:

  ```text
  ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.
  ```

- No APK or AAB was produced. No physical Realme 9i test was performed. Microphone behavior, Android share-sheet behavior, scoped storage, backup restore, battery management, audio-focus loss, predictive Back, and in-place updates remain device-unverified.
- The passing tests described below are source, DOM, mocked-bridge, configuration, and syntax checks. They are not evidence that an APK compiled or that Android device behavior works.

## 2. Repository state and upload status

### Branch and commits

- Current branch: `arena/844602c0-dialogue-recorder-for-game`.
- Base commit: `035a025077373578e530061db64c71799cc08095` (`Initial commit`).
- Main HTML upload: `acc4cf8f2c75395ded84f8e47349e802755a5f93` (`Add complete offline voice recorder`).
- That commit added only `index.html` (10,482 lines at that commit). The tracked tree at that commit also contained the pre-existing `LICENSE` and `README.md`.
- The remote is `https://github.com/jojokundesu/Dialogue-recorder-for-game.git`.

### Local workspace state when this handoff was prepared

The following local changes were present and had **not** been uploaded with the main HTML commit:

- Modified: `README.md`.
- Untracked: `.gitignore`.
- Untracked: `ANDROID_BUILD_GUIDE.md`.
- Untracked: `android/` (the complete generated/customized Android project).
- Untracked: `capacitor.config.json`.
- Untracked: `package.json` and `package-lock.json`.
- Untracked: `scripts/`.
- Untracked: `www/`.

This `HANDOFF.md` is a separate documentation addition. Adding or committing it does **not** upload the remaining wrapper files. Before handing off a fresh GitHub clone, upload and commit those remaining source files or provide the complete local workspace.

`node_modules/` was installed locally for development but is excluded from source control. `/tmp/qa-tools/` contains temporary test harnesses and test dependencies; it is not part of the repository and may not exist for the next model.

## 3. Product and target

The app is called **Voice-to-Code Studio** in the Capacitor configuration. It is designed for indie game creators recording horror/narrative dialogue on an Android phone, with a phone-first layout intended for a Realme 9i.

Important identifiers:

- Android application ID: `com.gravehead.voicetocode`.
- Capacitor web directory: `www`.
- Android WebView origin: secure `https://localhost` through Capacitor's local server.
- Offline IndexedDB database: `VoiceToCodeStudioDB`.
- Canonical backup identifier: `VoiceToCodeStudio`.
- Accepted legacy backup identifier: `Voice-to-Code Studio`.
- Initial Android version: `versionCode 1`, `versionName 1.0`.
- Minimum SDK: 24.
- Target SDK: 34 (Android 14).
- Compile SDK: 36.
- Intended Android range for final QA: Android 12–14, with the Realme 9i as the physical target.

The permanent application ID must not be changed between updates. The same signing keystore and key alias must also be retained. `allowBackup="true"` is not a substitute for an in-place update procedure or a manual library backup.

## 4. File map

| Path | Purpose and status |
| --- | --- |
| `index.html` | Canonical single-file offline app. This is the file to edit for application changes. It was uploaded in commit `acc4cf8`. |
| `www/index.html` | Capacitor web asset copy. Generated from `index.html` by `scripts/prepare-web.mjs`; local/untracked at handoff time. |
| `android/app/src/main/assets/public/index.html` | Packaged Capacitor copy of the canonical HTML. Generated by `npm run sync`; local/untracked at handoff time. |
| `package.json` | npm scripts and exact Capacitor dependency versions; local/untracked at handoff time. |
| `package-lock.json` | Locked npm dependency tree; local/untracked at handoff time. |
| `capacitor.config.json` | Permanent app ID, secure origin, web directory, navigation allowlist, and SystemBars configuration; local/untracked at handoff time. |
| `android/app/build.gradle` | Android namespace, application ID, SDK settings, versionCode/versionName, and dependencies. |
| `android/variables.gradle` | `minSdkVersion 24`, `compileSdkVersion 36`, `targetSdkVersion 34`, and AndroidX versions. |
| `android/build.gradle` | Android Gradle Plugin 8.13.0 and Google services classpath configuration. |
| `android/gradle/wrapper/gradle-wrapper.properties` | Gradle 8.14.3 wrapper configuration. |
| `android/app/src/main/AndroidManifest.xml` | Permissions, backup/extraction configuration, hardware acceleration, predictive Back, keyboard resize, activity, and FileProvider. |
| `android/app/src/main/java/com/gravehead/voicetocode/MainActivity.java` | Complete native activity source: microphone permission flow, WebView audio grant, system bars, cutout/insets, and Back handling. |
| `android/app/src/main/res/xml/file_paths.xml` | FileProvider paths for app-owned export staging and optional public Documents fallback. |
| `android/app/src/main/res/xml/backup_rules.xml` | Android backup rules, including WebView storage paths. |
| `android/app/src/main/res/xml/data_extraction_rules.xml` | Android 12+ cloud-backup and device-transfer rules. |
| `android/app/src/main/res/values/styles.xml` and `colors.xml` | Obsidian `#09090B` theme, dark bars, cutout, splash, and launch styling. |
| `scripts/prepare-web.mjs` | Copies and checks the canonical HTML before Capacitor sync. |
| `scripts/verify-web.mjs` | Repository static/configuration verifier, including offline constraints, asset identity, permissions, native markers, and literal DOM IDs. |
| `ANDROID_BUILD_GUIDE.md` | Beginner build instructions, prerequisites, troubleshooting, exact four-line update procedure, Realme UI guidance, and eight-step phone checklist. |
| `HANDOFF.md` | This project-status and next-model document. |
| `/tmp/qa-tools/` | Temporary external test harnesses and npm test tools. Not shipped and not guaranteed to persist. |

Generated Capacitor files under `android/app/src/main/assets/`, `android/app/capacitor.build.gradle`, `android/capacitor.settings.gradle`, and `android/capacitor-cordova-android-plugins/` are refreshed with `npm run sync`/`npx cap sync android`. Do not treat generated copies as independent source of truth.

## 5. What was implemented in the web app

The following features are present in the source of `index.html`:

- A multi-project history library using versioned IndexedDB storage for projects, takes, and custom presets.
- Full JSON library backup and restore, including validation of the canonical backup ID and compatibility with the legacy ID.
- A messy-CSV importer with header/column detection, quoted-field handling, junk-row cleanup, scene/divider handling, duplicate-ID handling, discrepancy review, and cleaned CSV export.
- Plain-text script import and script workspace editing.
- Microphone capture with device selection, recording stop/save, playback, and take management.
- Acting/noisy-room capture options, wake-lock handling, automatic saving on app/background interruptions, and microphone-release handling.
- Guided character presets and a custom mixer for voice shaping.
- A full-screen Booth Mode with teleprompter-style dialogue, countdown, live level display, recording controls, take switching, and navigation.
- Individual and ordered bulk exports, including audio sprite/timestamp data, embedded audio/code exports, WAV/Opus options, JavaScript, Godot GDScript, Unity C#, JSON, and cleaned CSV output.
- A clipboard-size guard for large code exports.
- In-app self-diagnostics covering storage, CSV, DSP, export, security, and viewport behavior.
- Browser fallbacks for file sharing/downloads and guarded Capacitor integration when the app runs inside Android.
- In-app dialogs instead of native `alert()`, `confirm()`, or `prompt()` calls.

These are source implementations, not claims that every audio/DSP feature has been validated on a physical phone.

## 6. What was implemented in the Android wrapper

### npm and Capacitor configuration

The installed project uses:

| Package | Version |
| --- | --- |
| `@capacitor/core` | 8.7.2 |
| `@capacitor/cli` | 8.7.2 |
| `@capacitor/android` | 8.7.2 |
| `@capacitor/app` | 8.1.3 |
| `@capacitor/filesystem` | 8.1.7 |
| `@capacitor/haptics` | 8.0.3 |
| `@capacitor/share` | 8.0.4 |

The project requires Node.js 22 or newer. The workspace used Node `v22.22.3` and npm `10.9.8`.

`capacitor.config.json` contains:

- `appId: "com.gravehead.voicetocode"`.
- `webDir: "www"`.
- `server.hostname: "localhost"`.
- `server.androidScheme: "https"`.
- `server.allowNavigation: []`.
- `android.allowMixedContent: false`.
- SystemBars style `DARK`, CSS inset handling, and an initial viewport-fit hint of `cover`.

The empty navigation allowlist was checked against the installed Capacitor `HostMask` implementation: an empty mask denies external hosts rather than allowing them.

### Manifest and Android resources

The manifest declares:

- `RECORD_AUDIO`.
- `MODIFY_AUDIO_SETTINGS`.
- `WAKE_LOCK`.
- `INTERNET` for Capacitor's local WebView server, not for a remote app dependency.
- `allowBackup="true"`.
- Hardware acceleration.
- `adjustResize`.
- Predictive Back via `android:enableOnBackInvokedCallback="true"`.
- A FileProvider using `${applicationId}.fileprovider`.
- Backup and data-extraction rule references.

The FileProvider configuration covers internal files, internal cache, app-specific external files/cache, and an optional public Documents path. Broad storage permissions such as `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, and `MANAGE_EXTERNAL_STORAGE` were deliberately not added.

The backup and extraction rules include shared preferences, databases, files, external app files, and WebView paths including `app_webview/IndexedDB`, `app_webview/Local Storage`, and `app_webview/databases`. Actual Android backup/restore behavior still requires device testing, especially for large libraries and Android 12+ extraction rules.

### Native activity

`MainActivity.java` extends Capacitor's `BridgeActivity` and extends `BridgeWebChromeClient` rather than replacing all WebView behavior.

Implemented native behavior includes:

- `EdgeToEdge.enable(this)` for Capacitor SystemBars/inset compatibility.
- Dark `#09090B` status and navigation bars.
- Light system-bar icons on the dark background.
- Display-cutout awareness and edge-to-edge window configuration.
- WebView DOM storage and database persistence enabled.
- Geolocation and automatic JavaScript windows disabled.
- A trusted-origin check for WebView permission requests.
- Audio-only permission granting with `PermissionRequest.RESOURCE_AUDIO_CAPTURE`; camera and mixed requests are denied.
- Runtime `RECORD_AUDIO` permission requests and result handling.
- A queue for rapid/repeated WebView microphone requests, with an in-flight guard to avoid duplicate Android permission prompts.
- Cleanup of stale queued requests without emitting a false permission-denied event when no request exists.
- Hardware/predictive Back dispatch to `window.VoiceToCodeHandleAndroidBack` so sheets, Booth Mode, and recording can be handled before the app exits.
- Realme UI system-bar reconfiguration on resume.

The Java file was parsed for syntax, but it has **not** been compiled against the Android SDK or Capacitor Java APIs. A parser pass is not a substitute for `./gradlew assembleDebug`.

### Export and sharing path

The web app attempts to use Capacitor Filesystem and Share for APK exports. It tries app-owned staging directories (`DATA`, `CACHE`, `EXTERNAL`, then `DOCUMENTS`) and passes a `file:` URI to Share. The installed Filesystem source was inspected: the `DATA` alias resolves to internal app files and produces a `file:` URI; Capacitor Share converts that path through FileProvider.

The optional public Documents path is less certain on modern scoped-storage Android versions. It must be tested on the phone. A `content://` URI is not accepted by the installed Share implementation's file-URL path, so do not assume that every Filesystem directory will work interchangeably.

Share cancellation and failure handling exists in the web code: abort/cancellation is recognized, an empty chosen activity is treated as cancellation, and other failures produce a toast/fallback path. This has only been mocked in tests; the actual Android chooser behavior remains unverified.

## 7. How the work was performed

1. The single-file web application was assembled and hardened in earlier work. It was kept as one canonical `index.html`, with no omitted code sections or runtime external dependencies.
2. Native Capacitor integration was added with browser guards so the same HTML can still run outside Android.
3. npm dependencies were installed with `npm install`; 97 packages were installed in the workspace.
4. The Android project was generated with `npx cap add android`.
5. The manifest, native activity, resources, backup rules, FileProvider paths, Gradle settings, and documentation were then written or customized.
6. `scripts/prepare-web.mjs` copies the canonical HTML into `www/`.
7. `npm run sync` runs the preparation script and `cap sync android`, copying assets and registering the four installed native plugins.
8. `scripts/verify-web.mjs` was added to make the important offline/configuration checks repeatable from the repository.
9. Temporary DOM/static/native test harnesses were installed and run under `/tmp/qa-tools` using Acorn, JSDOM/Happy-DOM/LinkeDOM, ESLint, Node VM, and `java-parser`.
10. The main HTML was committed and pushed separately. The remaining wrapper files were not included in that commit.

No runtime CDN or remote test dependency was added to `index.html`. Development/test tooling is separate from the shipped offline app.

## 8. Verification that actually passed

Run from `/home/user/Dialogue-recorder-for-game` unless noted otherwise.

| Check | Command or method | Result | Important limitation |
| --- | --- | --- | --- |
| npm installation | `npm install` | 97 packages installed successfully | Does not compile Android code. |
| Android generation/sync | `npx cap add android`; `npm run sync` | Completed; four Capacitor plugins registered | Generated assets must be refreshed after HTML/dependency changes. |
| Repository verifier | `npm run verify:web` | All checks passed | Static/configuration checks only. |
| Offline and DOM checks | `npm run verify:web` | Zero external HTTP(S) URLs in `index.html`; zero native popup calls; no duplicate static IDs; all 214 literal DOM ID references resolved | Does not execute every dynamic DOM path. |
| Asset identity | `cmp` / verifier | Root `index.html`, `www/index.html`, and Android packaged HTML were byte-identical after sync | Must be rechecked after every edit. |
| Java syntax | `java-parser` using `/tmp/qa-tools/node_modules/java-parser/src/index.js` | `MainActivity.java` and both Android example tests parsed successfully | Syntax only; no Android type checking or compilation. |
| XML/JSON parsing | Python XML/JSON parsers | Android XML and JSON configuration parsed successfully | Does not run AAPT or Gradle resource linking. |
| Static audit | `NODE_PATH=/tmp/qa-tools/node_modules node /tmp/qa-tools/audit_static.js` | Exit 0; ESLint reported 0 errors and 95 warnings; visible and JS user-facing jargon hit lists were empty | Warnings remain; this is not a clean-zero-warning claim. |
| Torture suite | `NODE_PATH=/tmp/qa-tools/node_modules node /tmp/qa-tools/torture_suite.js` | `0 FAILURE(S)` | Mocked DOM/environment, not a phone. |
| Full regression suite | `NODE_PATH=/tmp/qa-tools/node_modules node /tmp/qa-tools/full_12cat_verify.js` | `26 PASSED, 0 FAILED` | Source/DOM coverage, not APK coverage. |
| Mocked native bridge suite | `NODE_PATH=/tmp/qa-tools/node_modules node /tmp/qa-tools/part3_native_verify.js` | `27 PASSED, 0 FAILED` | Tests JS bridge calls/mocks, not real Android plugins or permission dialogs. |
| Backup round-trip | `NODE_PATH=/tmp/qa-tools/node_modules node /tmp/qa-tools/part3_backup_verify.js` | `0 FAILURE(S)`; canonical and legacy backup validation/restore passed | Not an Android Auto Backup or physical restore test. |
| HTTP preview | Local static server request | Returned `200 OK` at the time checked | Does not prove Capacitor WebView behavior. |

The temporary `/tmp/qa-tools` scripts are not in Git. If the next environment does not contain them, use the repository's `npm run verify:web` first and recreate any deeper harnesses needed rather than assuming those files exist.

## 9. Failed attempts and dead ends

These failures are recorded so they are not mistaken for successful build or test evidence.

### Java, Gradle, and Android SDK

- `./gradlew --version` failed because `JAVA_HOME` was unset and no `java` executable was available.
- `npm run build:android` ran sync successfully, then failed before compilation with the same Java error.
- No JDK, compatible Gradle distribution, or Android SDK was installed in the sandbox.
- No APK/AAB was generated; a final artifact search found zero APK/AAB files.

### Download attempts

- Official Temurin 21 and Gradle release metadata was found through GitHub API, but the actual archives were not downloaded.
- Direct archive downloads failed with:

  ```text
  curl: (35) OpenSSL SSL_connect: SSL_ERROR_SYSCALL
  ```

  The connection failure involved `release-assets.githubusercontent.com:443`.
- Earlier direct requests to `services.gradle.org` and `dl.google.com` also failed with an OpenSSL connection error.
- `sudo apt-get update` could not fetch the Debian bookworm indexes because of HTTP connection failures.
- `apt-get download openjdk-17-jdk-headless` returned `E: Unable to locate package`.
- Do not treat the release metadata as a downloaded JDK or Gradle installation.

### Browser automation

- Playwright Chromium download previously failed with `ECONNRESET` to `cdn.playwright.dev:443`.
- The work continued with JSDOM, Happy-DOM, LinkeDOM, Acorn, ESLint, Node VM, and binary/DSP verifiers instead.
- Do not repeat the same Playwright download attempt expecting a different result without changing the environment/network approach.

### Tooling/path mistakes already diagnosed

- The Bash tool rejected `cwd: "/tmp/qa-tools"`; run harnesses from the workspace with `NODE_PATH=/tmp/qa-tools/node_modules`.
- The `java-parser` import through `dist/index.mjs` failed with `ERR_MODULE_NOT_FOUND`; the working import was `src/index.js`.
- A verifier run initially failed because `www/index.html` was stale. `npm run sync` refreshed the copies and the verifier then passed.
- An earlier torture failure, `TypeError: window.addEventListener is not a function`, was fixed by guarding listener registration in the HTML.

These are historical/tooling issues, not evidence of a current Android build failure beyond the missing Java/SDK environment.

## 10. What has not been achieved

The following remain unfinished or unverified:

- Compiling the Android project with Gradle.
- Resolving Android/Gradle dependencies through an actual Android build.
- Running Android lint, AAPT resource linking, or Java type checking against the Android SDK.
- Producing or installing `app-debug.apk`.
- Testing on a physical Realme 9i or another Android phone.
- Verifying real microphone permission prompts, retry behavior, recording, playback, and microphone release on Android WebView.
- Verifying actual Filesystem writes and FileProvider/Share grants on Android 12–14.
- Verifying share-sheet cancellation, failure, destination selection, and exported-file opening on a phone.
- Verifying scoped-storage behavior for real CSV imports and exports from Realme Downloads.
- Verifying Android backup/restore on a phone, including large libraries and Android 12+ extraction rules.
- Verifying that projects, takes, and custom presets survive an actual in-place APK update.
- Verifying Realme UI/ColorOS battery killing and background restrictions.
- Verifying audio-focus loss during phone calls or another audio app taking the audio route.
- Verifying hardware Back and predictive Back behavior on the physical device.
- Verifying punch-hole/cutout layout, keyboard resize, and system-bar behavior on the device.
- Verifying a release signing keystore, release APK, or signature-compatible update.
- Uploading the remaining Android wrapper, package, script, generated asset, and documentation files to the remote branch.

Do not mark any of these complete based only on the passing source tests.

## 11. Exact update-safety procedure

The requested four-line checklist is:

1. Keep `com.gravehead.voicetocode` unchanged in both `capacitor.config.json` and `android/app/build.gradle`.
2. Keep the exact same signing keystore, key alias, and passwords used for the previous APK (debug with debug; release with release).
3. Bump `versionCode` by **+1** in `android/app/build.gradle` (for example, 1 to 2; optionally increment `versionName` too).
4. Sync, rebuild, and install the new APK **over** the existing app without uninstalling, clearing data, or changing the application ID.

Before a reinstall, phone change, or uncertain update, use **Backup Entire History Library** and keep a separate JSON copy. Android backup rules are additional protection, not a replacement for that manual backup.

## 12. Required on-phone verification checklist

The full instructions and pass criteria are in `ANDROID_BUILD_GUIDE.md`. The eight required areas are:

1. **Airplane Mode, cutout, and diagnostics:** open offline, inspect the punch-hole/status/navigation/thumb-zone layout, and require diagnostics A–I to pass.
2. **Real CSV import:** import a messy CSV from Realme Downloads without a broad storage-permission popup; verify valid rows and discrepancy handling.
3. **Recording and presets:** record a whisper and a normal line, play both back, and compare Female Voice and Grave Entity presets without unnatural speedup or missing audio.
4. **Back, app switching, and microphone release:** Back closes the current sheet/Booth Mode rather than the whole app; switching apps stops and saves a take; permission denial/retry gives a usable path.
5. **Close and reopen:** confirm imported rows, takes, and custom presets survive a normal close/reopen.
6. **Individual and bulk export/share:** export CSV/JSON/code and audio, choose a destination in Android's share sheet, and verify text/order/audio and cancellation behavior.
7. **Library backup:** create a non-empty JSON backup, save it outside private app storage, and retain a separate copy.
8. **In-place update:** increment only `versionCode`, retain the application ID and signing keystore, install over the existing app without uninstalling, and verify all prior data remains.

## 13. Recommended next steps for the next AI model

1. **Inspect the actual state first:** run `git status --short`, `git log --oneline`, and check whether the Android/package files exist locally. Do not assume the remote branch contains them.
2. **Resolve repository synchronization deliberately:** if the next handoff is supposed to be a complete GitHub project, review and upload the remaining intended source files. Do not commit credentials, keystores, `node_modules`, or local build output.
3. **Use a suitable build machine:** install Node.js 22+, JDK 21, Android SDK Platform 36/Build-Tools/Platform-Tools, and allow the included Gradle 8.14.3/AGP 8.13.0 wrapper to resolve normally.
4. **Run the reproducible source checks:** `npm install`, `npm run sync`, and `npm run verify:web`.
5. **Attempt a real build:** `npm run build:android`, or `cd android && ./gradlew assembleDebug`. Inspect any compiler errors; do not lower JDK/source settings just to hide a compatibility problem.
6. **Confirm the artifact exists:** only after a successful build, verify `android/app/build/outputs/apk/debug/app-debug.apk` and install it on the phone.
7. **Perform all eight phone checks above** and record actual results. Keep the app in the foreground for recording; the current design intentionally stops/saves on background interruption rather than claiming continuous background recording.
8. **For updates:** make a manual backup, retain the permanent app ID and exact signing key, increment `versionCode` by one, and install over the existing app without uninstalling.
9. **When editing the app:** edit only the canonical root `index.html`, then run `npm run sync` and `npm run verify:web` so all generated copies remain identical.

If uploading the remaining local files is the intended next action, review the exact paths and run a deliberate commit/push on the current branch. The previously used upload command for the HTML alone was not sufficient to publish the wrapper.

## 14. Standing constraints to preserve

- Keep the web app as a complete single `index.html`; do not insert omitted-function markers, placeholders, or skipped code.
- Keep `index.html` free of external HTTP(S) URLs/CDNs at runtime.
- Keep every JavaScript-referenced static DOM ID present in the HTML and avoid duplicate IDs.
- Never introduce native `alert()`, `confirm()`, or `prompt()` calls into the app.
- Keep user-facing controls free of intimidating audio jargon, except the explicitly requested export labels `44.1 kHz Mono` and `24 kHz Mono`.
- Development/test tools may be installed, but the shipped web app must remain offline with zero runtime CDNs.
- Supply native/wrapper/documentation files completely; do not leave placeholder sections.
- Preserve `com.gravehead.voicetocode`, the offline database identity, and update-safe signing/version procedures.
- Do not treat `allowBackup="true"` alone as proof that projects, takes, or presets will survive updates.
- Do not claim APK compilation, physical-device testing, share-sheet testing, backup restoration, or update testing without actual evidence.

## 15. Evidence used during implementation

- Installed Capacitor source was inspected for `BridgeActivity`, `BridgeWebChromeClient`, navigation allowlists, App, Filesystem, Share, SystemBars, and FileProvider behavior.
- Android Auto Backup documentation was consulted for the normal backup domains and exclusions; device behavior still needs testing.
- The Ionic `ion-android-filesystem` source was inspected for scoped-storage and `content://` limitations. No Ionic dependency was added to this project.
- GitHub API release metadata was consulted for Temurin 21 and Gradle, but the corresponding binaries were not downloaded because of the network failures described above.

## 16. Bottom line

The next model should treat this project as:

- A substantial, source-tested offline HTML application.
- A complete-looking but **uncompiled and not fully uploaded** Capacitor Android wrapper.
- A project with no APK and no physical-device verification yet.
- A repository whose main HTML is uploaded, while the remaining wrapper files still require an explicit synchronization/upload decision.

The safest continuation is to synchronize the remaining source files, perform a real JDK 21/Android SDK build, and then complete the eight phone checks before calling the project finished.
