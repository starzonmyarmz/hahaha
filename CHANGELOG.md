# Changelog

What changed for people using Ha Ha Ha, newest first. Code-only work stays in the git history. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [SemVer](https://semver.org).

## [Unreleased]

## [0.3.0] - 2026-12-17

### Changed

- The Mix knob is now called Blend, to match the wet/dry knob on the rest of the plugins. It works the same, and saved projects keep their setting.

### Added

- Install it on macOS with Homebrew: `brew install --cask starzonmyarmz/tap/hahaha`, or every plugin at once with the `starzonmyarmz/tap/audio-plugins` cask. The cask clears the quarantine flag, so your DAW loads it without the Terminal step.

## [0.2.0] - 2026-11-23

### Added
- Ha Ha Ha, a tempo-synced stutter and beat repeat, as a VST3 and CLAP plugin for macOS and Windows.
- A treadle that grabs the last slice on your host's grid and repeats it in time, held down or latched, with Rate from 1 bar to 1/32 (triplets included) and a Mix knob.
- Fade, Bend and Roll, to let the repeats die away, slow into a tape stop or speed up into a riser, and get shorter as they go.
- Eight presets, from Stutter to Big loop, stepped through in a window on the pedal.
- The version is printed on the pedal, so you can tell which build your host loaded.
