# Changelog

Changelog for the **MacShell Custom Edition** fork.
Upstream release notes: <https://github.com/0-ss/MacShell/releases>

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
