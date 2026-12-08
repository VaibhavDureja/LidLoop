# Contributing to LidLoop

LidLoop is an early-stage native macOS wallpaper utility. Reproducible bug reports, compatibility feedback and documentation suggestions are welcome.

## Getting started

1. Check existing [issues](https://github.com/VaibhavDureja/LidLoop/issues).
2. Build on macOS 13 or later with Xcode or Apple Command Line Tools: `bash "Build and Open.command"`.
3. For code changes, discuss the proposed change in an issue first. Keep changes small and avoid unrelated dependencies.
4. Describe the problem, your approach, the macOS version and hardware used, and which checks you actually ran.

## Testing

Run `bash -n "Build and Open.command"` and `plutil -lint Info.plist`. Follow [the manual test plan](docs/TESTING.md) on a real Mac. A successful compile does not establish wallpaper or sleep/wake functionality.

## Design principles

- Local video files; no account, analytics or network service required.
- Keep native Apple frameworks and minimise dependencies.
- Prefer accessible menu controls, predictable playback and low resource consumption.
- Never attach private video files, personal paths or credentials to reports.

## Source rights

The repository contains recovered application source. An open-source licence has not yet been established. Please do not submit third-party code or redistribute the source until its licensing status is clarified. Issues and feedback are welcome in the meantime.
