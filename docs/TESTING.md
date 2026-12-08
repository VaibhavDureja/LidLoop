# Verification plan

This is a test checklist, not a report of passing tests. Record the commit, macOS version, hardware, video type and actual outcome when running it.

## Automated checks

The macOS build workflow is intended to check shell syntax, validate Info.plist, compile Swift for macOS 13+, verify the ad-hoc signature and package the resulting app as a CI artifact. A runner's SDK and architecture do not represent every supported Mac. Check the Actions tab for actual results.

## Manual checks on macOS

| Case | Expected result |
| --- | --- |
| Launch | Menu-bar icon appears; no Dock icon |
| Choose a playable local MP4/MOV | Video appears behind desktop icons and loops |
| Pause/resume | Wallpaper hides when paused and resumes on request |
| Remove | Wallpaper disappears and saved selection is cleared |
| Restart | Saved video and pause state are restored |
| Move/delete selected file | App reports the missing video or prompts for selection |
| Invalid or audio-only file | App rejects input without crashing |
| Connect/disconnect external monitor | Wallpaper rebuilds for available displays |
| Sleep and wake | Playback pauses and attempts to recover on wake |
| Switch Spaces | Check desktop icon and wallpaper placement |
| Quit | Wallpaper windows close |
| Activity Monitor | Record CPU, memory and energy impact during idle and playback |

Test on Apple silicon and Intel if available. Compare at least two resolutions and video lengths. Do not publish benchmark numbers without describing the measurement setup.

## Release gate

Require a successful build, recorded manual smoke tests, a confirmed source licence, release notes and a known-issues list before presenting an app as a tested public release. Ad-hoc signing is not Developer ID signing or notarisation.
