# WordCraft — Personal Android Edition

This repository contains my personal, unofficial Android-focused customization of **WordCraft**, an open-source word processor written in Rust. The project is adapted to make WordCraft usable on Android phones and tablets, with particular attention to Arabic-script display and touchscreen input.

> This is a community/personal build, not an official release supported by the upstream WordCraft team. A successful CI build confirms that the APK was compiled, packaged, and signed; it does not replace testing the app on a physical device.

## Download the Android app

Download the latest ARM64 APK from the project's [GitHub Releases](https://github.com/eng-raedthabet/CraftWord/releases/latest). The release page contains the APK asset and its version-specific notes.

- **Package:** `WordCraft-<version>-android-arm64-v8a.apk`
- **Device requirement:** ARM64 Android device; Android 9 or later. The target device for this customization is the Samsung Galaxy Tab S7+ (SM-T970, Android 13).
- **Install:** Download the APK, open it from the device's Downloads or file manager, and allow that app to install apps from this source if Android asks.
- **Files:** WordCraft can use Android's document picker. Some built-in file-browser and document-folder features require Android's “All files access” permission; grant it only if you choose to use those features.

Android APKs are distributed through GitHub Releases, not the Google Play Store. If Android refuses to update an existing installation, check the release notes and signing-key compatibility before uninstalling; uninstalling may remove app-private data.

## What this project adds

The Android adaptation integrates a native Android activity with WordCraft's shared Rust/egui interface and adds Android-specific services and input handling.

- **Android ARM64 application:** a `wordcraft-android` NativeActivity host that runs the shared WordCraft interface.
- **On-screen keyboard bridge:** connects Android's input connection to the editor, forwards text/composition and editing actions, and requests the software keyboard when the document editor has focus.
- **Arabic font fallback:** tries Android's installed Noto Naskh Arabic, Noto Sans Arabic, and Droid Sans Arabic fonts for Arabic interface text when available.
- **Touchscreen gestures:** separates document touch gestures from mouse input; taps are passed to the page, one-finger movement is translated into page scrolling, held touches can select text, and touch events are passed through for pinch zoom.
- **Android file and clipboard integration:** supports Android document picking, opening a document shared from another app, and clipboard operations through the Android host.
- **Android-friendly navigation and settings:** includes document tabs, file/document-folder options, system light/dark theme handling, and Android-specific welcome and permission flows from the integrated Android layer.
- **Release automation:** builds the `aarch64-linux-android` native library, packages and signs an APK, and publishes it to GitHub Releases.

These features describe the code and integration in this repository. Arabic editing, keyboard behavior, gesture feel, and compatibility should still be verified on the intended device and keyboard app; if you find a problem, please report the exact steps and a screenshot or short screen recording.

## WordCraft editor capabilities

The Android app uses WordCraft's shared editor rather than a separate document engine. Depending on the file and platform, the shared application includes:

- Rich-text editing with character and paragraph formatting, styles, lists, and tables.
- Page layout, headers and footers, page numbering, images, shapes, and text wrapping.
- Document navigation, search, undo and redo, and a familiar ribbon-style interface.
- WordCraft document formats and common interchange/export formats supported by the shared application. Format fidelity can vary; keep backups of important files and check converted documents.

Not every desktop capability is necessarily available or convenient on Android. This README describes the Android-focused fork and does not claim feature parity with desktop WordCraft.

## Android-specific feature notes

The release workflow also maintains the list below from the Android layer's change notes. The markers are intentionally kept so automated releases can refresh this section without replacing the project overview above.

<!-- android-features:start -->
- **Tabs.** More than one document can be open at once: tap a document tab to switch, its × to close it, or + to open WordCraft's start screen.
- **Document Folder.** Choose a folder for new documents, including a folder exposed by another app when Android makes it available.
- **Android system fonts.** The Android build can use installed system fonts, including fonts that provide Arabic and other writing systems.
- **Hardware mouse and keyboard.** Mouse wheel, selection, and common Ctrl/Shift shortcuts are supported by the Android layer.
- **Missing-font replacement.** Substitute available fonts for document fonts that are not installed on the device.
- **Welcome and file access.** An Android welcome flow explains the file-access permission; use Android's document picker where available or grant broader file access for built-in file browsing.
- **Documents and recent files.** The Android layer provides document storage and recent-file handling outside the app's private storage when permission is granted.
- **System theme.** The interface can follow Android's light or dark appearance setting.
- **Clipboard and external files.** Clipboard support and opening a document shared from a file manager or another app are integrated with Android.
- **Debug information.** The Android layer includes a way to share or save diagnostic log information.
<!-- android-features:end -->

## Build and project layout

The Android release workflow builds for `aarch64-linux-android`, then packages the Java activity, Android resources, and Rust native library into a signed APK.

Key project paths:

- `apps/wordcraft-android/` — Android Rust application host.
- `packaging/android/` — Android manifest and Java activity/input-method integration.
- `crates/ui-egui/` — shared user interface, canvas, and Android-aware font handling.
- `crates/fonts/` — document font lookup and font-name handling.
- `android-layer/wordcraft-android-layer.tar.gz` — Android integration layer applied by the release workflow to its selected WordCraft source checkout.
- `.github/workflows/wordcraft-android-release.yml` — Android build, signing, and release automation.

The automated build runs on GitHub Actions. To check a release, open the repository's [Actions page](https://github.com/eng-raedthabet/CraftWord/actions/workflows/wordcraft-android-release.yml), select a run, and review the build and APK-publishing steps. A successful workflow means packaging/signing completed; physical-device testing is separate.

## Reporting a problem

Please include:

1. Device model and Android version (for example, Galaxy Tab S7+ / SM-T970 / Android 13).
2. The APK release/tag you installed and the keyboard app (Samsung Keyboard, Gboard, or another IME).
3. Exact steps to reproduce the issue and what you expected versus what happened.
4. A screenshot of any error, or a short screen recording of the problem using a blank/sample document.

Do not include passwords, account credentials, or private document contents. If the app crashes, capture the complete Android error message; additional system logs can be collected later if needed.

## Credits and licenses

This repository is an unofficial customization based on the open-source WordCraft project. Upstream project notices and third-party asset attributions remain applicable. See [NOTICE](NOTICE), [ATTRIBUTION.md](ATTRIBUTION.md), [LICENSE-MIT](LICENSE-MIT), and [LICENSE-APACHE](LICENSE-APACHE) before redistributing this project or its assets.
