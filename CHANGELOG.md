# Changelog

All notable changes to LidStay are documented in this file.

## [1.1.3] - 2026-12-25

### Fixed
- Restored dragging the widget on macOS 27, where the system no longer moves the panel by its background. The widget now follows the cursor itself in both Desktop and Float modes.

### Added
- Runtime `--self-test` coverage verifying that the widget can be dragged and its new position is saved.

## [1.1.2] - 2026-11-26

### Added
- Native macOS `Language` / `Ngôn ngữ` submenu (`Auto (System)`, `English`, `Tiếng Việt`) with checkmark state in the menu bar dropdown.
- Runtime `--self-test` coverage verifying menu bar language switching and submenu checkmarks.

### Fixed
- Localized all menu bar item titles and `PowerManager` error messages via `L10n` instead of hardcoded Vietnamese strings.
- Synced menu bar state immediately via `NSMenuDelegate.menuWillOpen` so language changes made in the desktop widget reflect right away.

## [1.1.1] - 2026-11-24

### Fixed
- Replaced clipped SwiftUI drop shadow and `14pt` panel padding with native macOS window shadow (`hasShadow = true`) and continuous `22pt` rounded clipping (`296×138`), eliminating the dark rectangular shadow box around the widget.
- Fixed menu bar status icon rendering solid black when awake mode is active by always using a monochrome template image (`isTemplate = true`) that adapts to light and dark/colored menu bars.

### Added
- Built-in `--self-test` runtime verification mode and macOS Intel (`x86_64`) CI verification workflow (`scripts/verify_runtime.sh`).

## [1.1.0] - 2026-11-21

### Added
- Bilingual UI (`Auto` / `EN` / `VI`) with language switcher in widget settings (`Localization.swift`).
- `LaunchAgent` startup option (`~/Library/LaunchAgents/com.nightwalker89.LidStay.plist`) in both widget settings and menu bar.
- Single-instance enforcement via `flock`, `NSRunningApplication`, and `LSMultipleInstancesProhibited`, revealing the existing widget on relaunch.
- Bilingual `README.md` and `README.vi.md` with localized widget preview images.

## [1.0.0] - 2026-11-21

### Added
- Native SwiftUI desktop widget and menu bar utility for toggling `pmset -a disablesleep`.
- Live kernel `SleepDisabled` and battery/AC status polling via IOKit.
- Optional 1-click passwordless mode with `visudo`-validated `/etc/sudoers.d/lidstay-pmset` rule.
- Desktop vs. Float window layer pin toggle, low-battery (`<= 15%`) auto-restore, and Universal macOS GitHub Actions release workflow.
