# LidLoop

**Local video wallpapers for macOS.** A small native Swift menu-bar application that turns an MP4 or MOV into an animated desktop background, without a cloud service or third-party runtime dependencies.

[![macOS build](https://github.com/VaibhavDureja/LidLoop/actions/workflows/macos-build.yml/badge.svg)](https://github.com/VaibhavDureja/LidLoop/actions/workflows/macos-build.yml)

## Why LidLoop?

LidLoop explores a lightweight, privacy-conscious approach to desktop customisation using Apple's native frameworks. This repository contains the LidLoop 1.1 application source, originally developed by the maintainer with AI assistance and recovered from the project’s installer archive. It is an early-stage project; adoption metrics and broad hardware compatibility have not been established.

## Implemented in the source

- Local MP4/MOV playback using AppKit and AVFoundation
- Looping video behind desktop icons on connected displays
- Menu-bar controls to choose, pause, resume or remove a wallpaper
- Saved video selection and pause state
- Sleep/display-sleep handling and attempted playback recovery
- No account, analytics or server-side processing implemented

Audio is currently muted. No video assets are included.

## Build on a Mac

Requirements: macOS 13 or later and Xcode or Apple Command Line Tools.

Download the repository using GitHub's **Code → Download ZIP**, extract it, then open Terminal in the extracted folder:

```bash
bash "Build and Open.command"
```

The script compiles, ad-hoc signs and launches LidLoop.app. Choose a video from the play-rectangle icon in the menu bar. To compile without launching:

```bash
bash "Build and Open.command" --build-only
```

Keep the selected video at its original location. You can move the resulting app to Applications. The app is not Developer ID signed or notarised.

## Verification and limitations

The [macOS build workflow](https://github.com/VaibhavDureja/LidLoop/actions/workflows/macos-build.yml) is configured to validate the build inputs, compile the app, check its ad-hoc signature and retain a CI ZIP for testing. Consult the Actions tab for actual outcomes. CI artifacts are not tested public releases.

Real-device playback, multiple-display behaviour and sleep/wake recovery still require documented testing. See the [manual test checklist](docs/TESTING.md).

## Project documentation

- [Development roadmap](ROADMAP.md)
- [Contribution and feedback guide](CONTRIBUTING.md)
- [Testing checklist](docs/TESTING.md)
- [Security and privacy](SECURITY.md)
- [Report a bug or suggest a feature](https://github.com/VaibhavDureja/LidLoop/issues)

## Source and licensing

LidLoop is released under the [MIT License](LICENSE). You may use, modify and redistribute the software, including commercially, subject to preserving the copyright and licence notices. No warranty is provided.

## Project structure

- `LidLoop.swift` — native application source
- `Info.plist` — app metadata
- `Build and Open.command` — local build, signing and launch script
- `.github/workflows/macos-build.yml` — build verification
- `docs/TESTING.md` — real-device verification plan

Maintainer: [Vaibhav Dureja](https://github.com/VaibhavDureja).
