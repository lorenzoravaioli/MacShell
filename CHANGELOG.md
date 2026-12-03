# Changelog

Changelog for **MacShell Improved**, the fork of MacShell maintained by Lorenzo Ravaioli.
Upstream release notes: <https://github.com/0-ss/MacShell/releases>

## [0.5.3.4] - 2026-12-03

### Fixed

- **The Spotlight keybind fix from 0.5.3.3 never reached the installed file.** `install.sh` copies the shipped
  `MacShell/macshell.lua` when it is present, and 0.5.3.3 only added the duplicate-bind cleanup to the installer's
  fallback template. The shipped module now drops any earlier bind on `SUPER + Space`, `SUPER + Z`, `SUPER + V`,
  `SUPER + period`, `ALT + TAB`, `CTRL + ALT + W`, `PRINT` and `SUPER + L` before binding its own, so a shortcut can
  never fire twice and Spotlight stays open.

## [0.5.3.3] - 2026-12-03

### Fixed

- **Spotlight on `SUPER + Space` (and the other MacShell shortcuts) could fire twice** when an old MacShell keybind
  block was still loaded from `~/.config/hypr/custom/keybinds.lua`: Spotlight opened and closed in the same keypress,
  so it only flashed on repeated presses. The generated `macshell.lua` now removes any earlier bind on the same keys
  before adding its own. *(Installer fallback template only; see 0.5.3.4.)*

## [0.5.3.2] - 2026-12-03

### Added

- Volume and brightness OSD for the hardware keys: top-right panel (330 × 82, radius 26, the same gap as the bar
  popovers) built with the exact same `PopGlassCtx` + `GGlass` + `MenuBorder` recipe as the Output popover, so it
  matches the other bar menus. One continuous track, 21 static 5 % markers, static icons, mute state, brightness mode.
- The OSD names the current output: **Speaker** for speakers, **Headphones** (with the headphone glyph) when the
  default sink is a pair of headphones.
- The wallpaper used in the README screenshots is now shipped in `wallpapers/`.

### Changed

- The OSD fades in over 300 ms (closing stays at 140 ms), so the glass backdrop is warm before the panel reaches full
  opacity; the cold first frame is no longer visible.
- README rewritten for MacShell Improved: screenshots, a guided install, a guided update, requirements, the bundled
  wallpaper and the fork's credits.

### Fixed

- The plain speaker glyph (`level: -1`) no longer draws the mute X; only level 0 does.

## [0.5.3.1] - 2026-12-01

First release of the fork, based on upstream MacShell 0.5.3 (`a4144b3`).

### Added

- Menu-bar performance readout: CPU %, memory %, current CPU speed and CPU temperature, with macOS-style
  typography and fixed-width cells.
- Clicking the readout opens a Liquid Glass popover with per-thread usage, memory used, CPU speed,
  temperature and load average.
- "Performance stats" switch in Settings to show or hide the readout.
- One `awk` pass every 2 seconds collects all values from `/proc` and the hardware sensors; no continuous
  animation is added.

### Changed

- The top bar text and background follow the selected Light/Dark appearance instead of being forced dark.
- The Control Center follows Light/Dark and uses the same glass palette as the Bluetooth and Wi-Fi menus.

### Fixed

- Clock widget GPU usage: the clock is cached in a layer and refreshed once per second instead of doing
  per-frame work.
