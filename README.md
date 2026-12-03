<h1 align="center">MacShell Improved</h1>

<p align="center">
  A refined, easier-to-install fork of <a href="https://github.com/0-ss/MacShell">MacShell</a> —<br>
  a macOS Tahoe–style <b>menu bar, Dock and lock screen</b> for Hyprland, built on
  <a href="https://quickshell.org">Quickshell</a>, with a real-time <b>Liquid Glass</b> refraction shader.
</p>

<p align="center">
  <img width="128" height="128" alt="MacShell logo" src="MacShell/assets/macshell-logo.png" />
</p>

<p align="center">
  <b>0.5.3.4</b> · MIT · based on MacShell 0.5.3
  (<a href="https://github.com/0-ss/MacShell/commit/a4144b3db29f9c075545524efc268e6f66e77ba5">a4144b3</a>)
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#install">Install</a> ·
  <a href="#updating">Updating</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#hyprland-configuration-lua">Hyprland config</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

> **Unofficial fork.** MacShell Improved is a fork of
> [MacShell](https://github.com/0-ss/MacShell) by [Rickky](https://github.com/0-ss), based on upstream **0.5.3**
> ([a4144b3](https://github.com/0-ss/MacShell/commit/a4144b3db29f9c075545524efc268e6f66e77ba5)).
> It is maintained by [Lorenzo Ravaioli](https://github.com/lorenzoravaioli) and is **not** affiliated with or
> endorsed by the upstream project. The original code is MIT-licensed; the fork keeps the same license and credits.

---

MacShell Improved is a full desktop shell for Hyprland in one Quickshell process: menu bar, Dock, Control Center,
Spotlight, clipboard and emoji picker, notifications, window previews, screenshots, screen recording, desktop widgets
(weather, calendar, clock, music), a wallpaper picker, an Alt+Tab switcher and a matching lock screen (**MacLock**).
It also ships the Liquid Glass shader that refracts your wallpaper and windows in real time.

Best icon pack for the shell: <https://github.com/Scrimas/MacOS-Like>

> **Heads up:** this targets **Hyprland 0.55+ with a Lua config** (`hyprland.lua`) and a recent
> **Quickshell (0.3.x)**. See [Requirements](#requirements) and [Known issues](#known-issues).

## Why MacShell Improved

This fork focuses on the details that make the shell feel finished and on an install that does not require reading
the source.

| What | Change |
|---|---|
| **Volume and brightness OSD** | The hardware keys show a top-right OSD that uses the *same* Liquid Glass, border and slider as the bar's Output menu — same size language, same colours, same fade. One continuous track, 21 static 5 % markers, static icons, proper mute state, and an automatic **Speaker / Headphones** label. |
| **Light and Dark** | The menu bar, Control Center and the OSD follow the selected appearance instead of staying dark. |
| **Performance readout** | CPU %, memory %, CPU speed and temperature in the bar, with a Liquid Glass detail popover. Can be turned off in Settings. |
| **Control Center** | Uses the same glass palette as the Wi-Fi and Bluetooth menus. |
| **Clock widget** | Cached and refreshed once per second instead of doing per-frame work (fixes the GPU usage). |
| **Guided install** | Dependency check, `--doctor`, backups and a graphical installer. The README below is a step-by-step guide. |
| **Bundled wallpaper** | The mountain wallpaper used in the screenshots is included in [`wallpapers/`](wallpapers/), ready to install. |

Every change is listed in the [changelog](CHANGELOG.md) and in the GitHub release notes.

## Screenshots

**The whole desktop** — widgets, menu bar and Dock, with the bundled wallpaper.

<p align="center">
  <img width="100%" alt="MacShell Improved desktop: widgets, menu bar and Dock" src="docs/screenshots/home.jpg" />
</p>

**Volume and brightness OSD**, drawn with the same glass as the bar menus.

<p align="center">
  <img width="48%" alt="Volume OSD" src="docs/screenshots/volume-osd.png" />
  <img width="48%" alt="Brightness OSD" src="docs/screenshots/brightness-osd.png" />
</p>

**The Output popover and the Control Center**, the same glass family.

<p align="center">
  <img width="42%" alt="Output popover" src="docs/screenshots/volume-popover.png" />
  <img width="46%" alt="Control Center" src="docs/screenshots/control-center.png" />
</p>

## Install

### 1. Check the requirements

On Arch you do not need to install anything by hand: the installer checks every tool, library, font and service and
offers to install what is missing. If you prefer to install the packages yourself first, this is the full set:

```sh
sudo pacman -Syu

sudo pacman -S --needed \
  hyprland quickshell hyprlock awww \
  qt6-base qt6-declarative qt6-wayland qt6-shadertools qt6-svg \
  grim slurp wl-clipboard wf-recorder cliphist \
  libnotify brightnessctl \
  networkmanager bluez bluez-utils \
  inotify-tools \
  inter-font noto-fonts noto-fonts-emoji \
  xdg-desktop-portal-hyprland \
  xdg-utils polkit \
  pipewire wireplumber pipewire-pulse \
  kitty
```

The two essential pieces are **Hyprland 0.55+ with a Lua config** and **Quickshell 0.3.x**; everything else only
enables a feature. Not on Arch? Fedora has a Quickshell COPR, Nix has `pkgs.quickshell`, and Debian/Ubuntu need
Hyprland and Quickshell built from source. The [Requirements](#requirements) section explains every dependency and
what it enables.

### 2. Clone the repository

```sh
git clone https://github.com/lorenzoravaioli/MacShell
cd MacShell
```

### 3. Run the installer

```sh
bash install.sh
```

Choose **6 (Graphical Installer)** — recommended — and follow the window. The installer:

- checks the dependencies and installs what is missing, after asking once;
- backs up your previous install (the last 3 are kept in `~/.local/share/macshell/backups/`);
- installs **MacShell** and **MacLock**;
- adds the autostart and keybinds to `~/.config/hypr/macshell.lua`;
- **never touches your settings** in `~/.config/macbar`, `~/.config/macdock` or `~/.config/macwidgets`.

### 4. Start it

Log out and back in, or run:

```sh
sh ~/.local/bin/macshell-start
```

The bar appears at the top and the Dock at the bottom. `SUPER + Space` opens Spotlight, `CTRL + ALT + W` opens the
wallpaper picker.

If something looks wrong, run the built-in doctor — it checks the environment, services, wallpaper, shaders,
Hyprland and GPU, and explains each problem:

```sh
bash install.sh --doctor
```

## Updating

The installer is also the updater, so updating is the same two commands:

```sh
cd ~/MacShell
git pull
bash install.sh
```

Then choose **2 (Check for updates)** and answer **y**. Or do it in one line, without the menu:

```sh
macshell-update update
```

- `macshell-update check` only checks: exit `0` = up to date, `10` = update available.
- Backups are automatic; your settings are kept.
- Want the shell to update itself every day? `bash install.sh --auto-update` (or the switch in Settings).

## What's new in 0.5.3.4

- **Fixed:** `SUPER + Space` (Spotlight) and the other MacShell shortcuts could fire twice when an old MacShell
  keybind block was still loaded from `~/.config/hypr/custom/keybinds.lua`, so Spotlight opened and closed in the same
  keypress and only flashed on repeated presses. The installed `macshell.lua` now removes any earlier bind on the same
  keys before adding its own.
- **0.5.3.3** contained the same fix only in the installer's fallback template; the installer actually copies the
  shipped `MacShell/macshell.lua`, which still had the old binds. This release fixes the file that is used.
- **0.5.3.2:** volume and brightness OSD with the bar-popover glass, **Speaker / Headphones** label, rewritten README,
  bundled wallpaper.

Full history: [CHANGELOG.md](CHANGELOG.md).

## Files

```
MacShell/               (this repository)
├── install.sh          installer / updater
├── README.md
├── CHANGELOG.md
├── docs/screenshots/   images used by this README
├── wallpapers/         the bundled wallpaper
├── MacShell/           the shell       ->  ~/.config/quickshell/MacShell
└── MacLock/            the lock screen ->  ~/.config/quickshell/MacLock
```

The two are installed as **separate** Quickshell configs (neither lives inside the other).

**MacShell**

| File | Purpose |
|---|---|
| `shell.qml` | Entry point. Shared hub: window geometry, wallpaper lookup, capture gating. |
| `MacBar.qml` | Menu bar, Control Center, Spotlight, notifications, switcher, screenshots, wallpaper picker. |
| `MacDock.qml` | Dock, window previews, and the Settings window. |
| `ClockApp.qml` | The Clock app window (opened from the menu bar clock). |
| `MacWidgets.qml` | Desktop widgets layer (data, placement, editing). |
| `WidgetVisual.qml` | Draws one widget; shared by the desktop layer and the Liquid Glass backdrop, so menus refract the widgets too. |
| `WeatherWidget.qml`, `WeatherIcon.qml`, `WeatherHourCol.qml`, `CalendarWidget.qml`, `ClockWidget.qml`, `PlayerWidget.qml`, `PlayerArt.qml`, `PlayerBtn.qml`, `PlayerGlyph.qml`, `ImageWidget.qml`, `MarqueeText.qml` | The widgets and their helpers (`ImageWidget.qml` shows a picture of your choice). |
| `SPopUp.qml`, `Dissolve.qml`, `MorphText.qml`, `MorphGlyph.qml`, `WGlyph.qml`, `ClockGlyph.qml`, `Wheel.qml` | Shared UI pieces and effects. |
| `liquidglass.frag` (+ `contourglow`, `tintcard`, `dust`, `burn`, `fade`) | Shaders. Prebuilt `.frag.qsb` files ship next to them; `liquidglass.frag` is recompiled with `qsb` on first run. |
| `EmojiData.js` | Emoji fallback data for Spotlight (from [gemoji](https://github.com/github/gemoji), MIT). |
| `macshell-update` | Update tool (installed to `~/.local/bin`, see [Updating](#updating)). The installer also writes `macshell-start`, the script the Hyprland autostart runs. |
| `apple-logo-black.svg`, `apple-logo-white.svg` | Menu bar logo. |
| `assets/` | Icons and the credits pictures. |

**MacLock**

| File | Purpose |
|---|---|
| `shell.qml` | Entry point: session lock, IPC (`lockscreen`), preview mode. |
| `LockScreen.qml` | The lock screen UI and PAM password check. |
| `lock-via-ipc.sh` | Helper for your keybind: starts MacLock if needed, then locks. |
| `Glass.qml`, `Glyph.qml`, `MorphGlyph.qml`, `MorphText.qml`, `ClockGlyph.qml`, `ContourGlow.qml` and the `*.frag` / `*.qsb` shaders | Visuals. |
| `hyprland.lua` | Snippet with the keybind (copy it into your config). |

and more files...

## Requirements

### Required

| What | Why |
|---|---|
| **Hyprland ≥ 0.55, running a Lua config** (`~/.config/hypr/hyprland.lua`) | Window actions, the Alt+Tab focus, "paste after picking", Log Out and the floating Settings window use Lua dispatches (`hyprctl dispatch 'hl.dsp…'`, `hyprctl eval`). On older versions or a `.conf` session these actions fail; the bar, Dock, glass and previews still work. Quick test: `hyprctl dispatch 'hl.dsp.no_op()'` must not error. |
| **Quickshell ≥ 0.3.0** (0.3.2 recommended) | Needs the Hyprland module (`HyprlandToplevel`, `lastIpcObject`, Lua-config support), `ScreencopyView`, `IpcHandler`, and the UPower / Pipewire / Mpris / SystemTray / Notifications services. |
| Quickshell built with **Wayland**, **Hyprland**, **Screencopy → Hyprland Toplevel Export**, **Pipewire**, **UPower**, **Mpris**, **System Tray** | Distro packages normally enable all of these. Check the build info that `qs` prints in its logs. |
| **Qt 6.5+** with `qt6-declarative`, `qt6-wayland`, **`qt6-shadertools`** (provides `qsb`) | `QtQuick.Effects` (MultiEffect) needs 6.5+. `qsb` compiles `liquidglass.frag` on first run. Without it (and without a prebuilt `liquidglass.frag.qsb`) the glass falls back to "Normal Blur". |
| `qt6-svg` (recommended) | SVG app icons. |
| `hyprctl`, `sh`, `xdg-open` | Core. |
| An **icon theme** (Papirus, Adwaita, …) set for Qt apps | App icons in the Dock and Spotlight come from the system theme. If icons are blank, set one with `qt6ct` or `QS_ICON_THEME`. |
| `curl`, `tar` | Used by the installer and the updater, and by the Weather widget. |
| Font **Inter** (default) | Falls back to the system font; "Noto Sans" / "System" can be chosen in Settings. |

### MacLock (only if you use the lock screen)

| What | Why |
|---|---|
| A PAM stack at `/etc/pam.d/hyprlock` (installed by the `hyprlock` package) | MacLock checks passwords with it. The installer warns if the file is missing. |
| Quickshell with the **Pam** and **session-lock** modules | Distro packages normally include them. |
| Hyprland `misc:allow_session_lock_restore` (recommended) | Lets a restarted MacLock take over a lock if it ever dies. |

### Optional (missing tools just disable that feature)

| Feature | Tool(s) |
|---|---|
| Screenshots (Print key) | `grim`, `wl-clipboard` (clipboard copy), `libnotify` (`notify-send`) |
| Clipboard history + Emoji (Spotlight) | `wl-clipboard`, `cliphist` (the shell starts the `wl-paste --watch cliphist store` watchers itself) |
| Screen recording | `wf-recorder` |
| Color picker | `hyprpicker` |
| Night Shift | `hyprsunset` |
| Brightness | `brightnessctl` |
| Wi-Fi / VPN / Ethernet | NetworkManager (`nmcli`); fallback editor `nm-connection-editor` or `nmtui` |
| Bluetooth | `bluez` (`bluetoothctl`) **and the `bluetooth` service running** (`sudo systemctl enable --now bluetooth`; the installer offers to do this), `rfkill` (util-linux) to un-block the adapter |
| Audio device routing | `wpctl` (WirePlumber) or `pactl` |
| Privacy indicators | PipeWire (`pw-dump`) |
| Keep Awake | `systemd-inhibit` |
| Lock / Sleep / Restart / Shut Down | `loginctl`, `systemctl` (UWSM sessions are stopped via `uwsm`) |
| Trash watching / emptying | `inotify-tools` (`inotifywait`), `ktrash6`/`ktrash5`, or a file manager (`dolphin`, `nautilus`, `thunar`, `nemo`, `pcmanfm-qt`) |
| Folder pickers in Settings, picking a picture for an Image widget | `zenity`, `kdialog` or `yad` |
| "About This Linux" | `fastfetch` or `neofetch` |
| Do Not Disturb (Focus) | `dunstctl`, `makoctl` or `swaync-client` (only if you keep one of those) |
| Emoji search keywords | `emoji-test.txt` from the `unicode-emoji` package (otherwise `EmojiData.js` is used) |
| Setting the wallpaper | `awww` (recommended; its daemon is started for you). Fallbacks: `swww`, Noctalia, `hyprpaper`, `swaybg` — or set a command yourself (see [Wallpaper](#wallpaper)) |
| Animated (video) wallpapers | `mpvpaper`, `ffmpeg` (thumbnails and previews) |
| Installer extras | `rsync` (faster file sync), `systemd` (daily automatic updates) |
| Default apps | terminal `kitty`, file opener `xdg-open` — change `terminal`, `launcher`, `filesCmd`, `clipboardCmd` in `~/.config/macbar/settings.json` |

### Conflicts

This shell **replaces** your bar, dock and notification daemon. Stop anything that overlaps:

- Other bars/shells (waybar, hyprpanel, ags, Noctalia, Caelestia, …) and docks (nwg-dock, …).
- Notification daemons (`dunst`, `mako`, `swaync`): the bar owns `org.freedesktop.Notifications`.
  `systemctl --user disable --now dunst` (or `mako` / `swaync`).

## Installer options

| Option | Effect |
|---|---|
| `-y`, `--yes` | Don't ask questions (answer yes). |
| `--no-deps` | Skip the dependency check and package installation. |
| `--deps-only` | Only check / install dependencies (and enable the services below), then stop. |
| `--doctor` | Check the whole setup (environment, services, wallpaper, shaders, Hyprland, GPU) and explain each problem. |
| `--low-power` | Settings for older computers: no live window capture, no magnification, plain blur, no real-time glass. |
| `--no-services` | Don't enable system services (bluetooth, NetworkManager, power-profiles-daemon, PipeWire). |
| `--no-autostart` | Don't touch the Hyprland config. |
| `--no-rules` | Don't add the Liquid Glass layer rules to the Hyprland config. |
| `--channel release\|main` | `release` (default): latest release, or the newest commit if there are none. `main`: always the newest commit. |
| `--no-lock` | Install MacShell only, without MacLock. |
| `--check` | Only check for a newer version (exit 0 = up to date, 10 = update available). |
| `--local` | Install the local clone as it is, don't look for a newer version on GitHub. |
| `--auto-update` / `--no-auto-update` | Set up / remove a daily systemd user timer that installs updates by itself. |
| `--ref REF` | Install a specific tag or commit. |
| `--from-dir DIR` | Install from a local folder instead of downloading. |
| `--uninstall` | Remove MacShell and MacLock (settings are kept). |

Environment: `MACSHELL_REPO`, `MACSHELL_BRANCH`, `MACSHELL_CHANNEL`, `MACSHELL_DEST`, `MACLOCK_DEST`, `GITHUB_TOKEN`.

## Hyprland configuration (Lua)

```lua
-- autostart (remove other bars / docks / notification daemons first).
-- install.sh adds this for you; macshell-start waits for the compositor and restarts the shell if it crashes.
hl.on("hyprland.start", function()
    hl.exec_cmd("sh ~/.local/bin/macshell-start")
end)

-- layer rules: blur for the glass surfaces
hl.layer_rule({ name = "macdock",  match = { namespace = "macdock"  }, blur = true, ignore_alpha = 0.2,  no_anim = true })
hl.layer_rule({ name = "macspot",  match = { namespace = "macspot"  }, blur = true, ignore_alpha = 0.05, no_anim = true })
hl.layer_rule({ name = "macbarbg", match = { namespace = "macbarbg" }, blur = true, ignore_alpha = 0.05, no_anim = true })
hl.layer_rule({ name = "macshot",  match = { namespace = "macshot"  }, no_anim = true })   -- optional: no fade on the screenshot picker

-- The Settings window floats and centres itself when it opens, so it needs no window rule.

-- keybinds (the name after -c is the config folder name, case-sensitive)
local qs = "qs -c MacShell ipc call "

hl.bind("SUPER + V",          hl.dsp.exec_cmd(qs .. "spotlight clipboard"))
hl.bind("SUPER + period",     hl.dsp.exec_cmd(qs .. "spotlight emoji"))
hl.bind("SUPER + Space",      hl.dsp.exec_cmd(qs .. "spotlight toggle"))
hl.bind("ALT + TAB",          hl.dsp.exec_cmd(qs .. "switcher next"))
hl.bind("CTRL + ALT + W",     hl.dsp.exec_cmd(qs .. "wallpapers toggle"))
hl.bind("PRINT",              hl.dsp.exec_cmd(qs .. "screenshot region"))

-- MacLock (lock screen)
hl.bind("SUPER + L",          hl.dsp.exec_cmd("sh ~/.config/quickshell/MacLock/lock-via-ipc.sh"))
```

Change `SUPER + L` if that key is already used. On a classic `hyprland.conf` the same bind is
`bind = SUPER, L, exec, sh ~/.config/quickshell/MacLock/lock-via-ipc.sh`.

Also make sure **blur is enabled** in your Hyprland `decoration` settings, or the "Normal Blur" style won't blur.

### IPC reference

`qs -c MacShell ipc call <target> <function>`

| Target | Functions |
|---|---|
| `spotlight` | `toggle`, `clipboard`, `emoji`, `apps` |
| `screenshot` | `region`, `screen`, `window` |
| `wallpapers` | `toggle`, `open`, `close` |
| `switcher` | `next`, `prev`, `commit`, `cancel` |
| `settings` | `open` (works even if both the bar and the Dock are disabled) |
| `widgets` | `refresh` (re-fetch the weather), `edit true\|false` (move / remove desktop widgets) |
| `glass` | `captures true\|false` (window previews on/off, same as Settings → Dock Behavior → *Live window capture*) |
| `hardware` | `volumeUp`, `volumeDown`, `mute`, `micMute`, `brightnessUp`, `brightnessDown` |
| `controlcenter` | `open`, `close`, `toggle` |

## MacLock

A macOS-style lock screen using the same Liquid Glass look. Each lock runs in its own process (a Wayland session lock
is used once), and `lock-via-ipc.sh` starts a fresh one for every lock, so the keybind above is all you need.

```sh
sh ~/.config/quickshell/MacLock/lock-via-ipc.sh        # lock now (what the keybind runs)
qs -c MacLock ipc call lockscreen lock                 # same, if an IPC-ready MacLock is already running
qs -c MacLock                                          # lock immediately, one-shot (e.g. from hypridle)
MACLOCK_PREVIEW=1 qs -c MacLock                        # preview the design as a window, no real lock
```

Passwords are checked with PAM (`/etc/pam.d/hyprlock`). To lock on idle or before sleep with `hypridle`, set
`lock_cmd = sh ~/.config/quickshell/MacLock/lock-via-ipc.sh`.

## Dock icon tint

Settings → Desktop & Dock → Icon Tint re-colours every Dock icon with one colour (pick a swatch or type a hex
colour) and works with any icon pack: each icon is desaturated and colourised with your colour, with a small
brightness lift so light colours (green, yellow...) stay vivid and black stays dark. **Strength** keeps some of the
original colours. It needs no shader build and no extra packages.

## Desktop widgets

Settings → General → Desktop Widgets. Weather, Calendar, Clock, Player and **Image** widgets, each in Small, Medium
and Large. **Widget size** scales every widget and the grid together (60 % to 150 %); widgets snap back onto the
grid when you let go of the slider.

An Image widget shows a picture you choose: press **+ S / M / L** on the Image row and pick a file (needs `zenity`,
`kdialog` or `yad`). The picture is copied to `~/.config/macwidgets/images`, so it keeps working if the original
moves. To change it later use **Edit on Desktop** and press **Choose Image…** on the widget.

## Wallpaper

The wallpaper used in the screenshots is included in this repository:

```sh
mkdir -p ~/Pictures/Wallpapers
cp wallpapers/wallhaven-d8ojdm.jpg ~/Pictures/Wallpapers/
awww img ~/Pictures/Wallpapers/wallhaven-d8ojdm.jpg
```

Or copy it there and pick it with `CTRL + ALT + W` (the wallpaper picker reads `~/Pictures/Wallpapers` by default).
See [`wallpapers/README.md`](wallpapers/README.md) for the source and credit.

Changing the wallpaper from Settings, the wallpaper picker (Ctrl+Alt+W) or `ipc call wallpapers` sets the real desktop
wallpaper with **`awww`** (its daemon is started automatically if needed), and the widgets, menus and Liquid Glass follow.
Light/Dark wallpaper pairs (`name-Light.png` / `name-Dark.png`) are applied the same way. Only if `awww` is missing or
fails are the other tools tried: `swww`, Noctalia, `hyprpaper`, `swaybg`. To use your own command, set
`"wallpaperCmd": "your-command {}"` (`{}` is the image path) in `~/.config/macbar/settings.json`. Animated (video)
wallpapers need `mpvpaper` and `ffmpeg`.

The Liquid Glass refracts your wallpaper, so the shell also needs its file path. It looks, in order, at: the
`wallpaperPath` override in `settings.json`, Noctalia's `settings.toml`, `awww`/`swww query`,
`hyprctl hyprpaper listactive`, and `~/.config/hypr/hyprpaper.conf`. If yours isn't detected (swaybg, wpaperd, a custom
script), either pick a wallpaper in the built-in picker (it remembers the path), or set
`"wallpaperPath": "/path/to/image.png"` in `~/.config/macdock/settings.json`. The picker reads `~/Pictures/Wallpapers`
by default (`wallpaperDir`).

## Where things are stored

| Path | Content |
|---|---|
| `~/.config/macbar/settings.json` | Menu bar settings |
| `~/.config/macdock/settings.json`, `pinned.json` | Dock settings and pinned apps |
| `~/.config/macdock/liquidglass.frag.qsb` | Compiled shader cache |
| `~/.config/macwidgets/settings.json` | Desktop widgets, their placement and the widget size |
| `~/.config/macwidgets/images/` | Pictures used by Image widgets |
| `~/.local/share/macshell/` | Installer state, `macshell-update`, backups |
| `~/.cache/macbar/` | Clipboard history helper files (images, timestamps) |
| `~/Pictures/Screenshots` | Default screenshot folder |

Clipboard history is kept on disk (cliphist's database plus `~/.cache/macbar/clip`). Turn it off with `clipHistory: false`
in `~/.config/macbar/settings.json` if you don't want that.

## Fresh Arch install: recommended route

1. `sudo pacman -Syu`, then reboot if the kernel was updated.
2. Install Hyprland **0.55 or newer** and make sure you have a `hyprland.lua` (`hyprctl version` shows the version).
3. `git clone https://github.com/lorenzoravaioli/MacShell && cd MacShell && bash install.sh` and answer yes. It installs every
   dependency (on Arch it can build `yay` for `awww` / `mpvpaper`), starts the Bluetooth, Wi-Fi, power-profile and
   audio services, adds the autostart to `hyprland.lua`, and creates `~/.config/macshell/env`.
4. Log out and back in (or run `sh ~/.local/bin/macshell-start`), then run `bash install.sh --doctor` if anything
   looks wrong. On older hardware add `--low-power`.

**Environment variables** (`QS_ICON_THEME`, `QT_QPA_PLATFORM`, `XDG_CURRENT_DESKTOP`, ...): `macshell-start` sets
sensible ones before it starts the shell, so it works whether it was started by Hyprland, a terminal or a keybind.
Your own go in `~/.config/macshell/env` (the installer creates it with commented examples, including
`QSG_RHI_BACKEND=opengl`, `QSG_RENDER_LOOP=basic` and `QT_QUICK_BACKEND=software` for old graphics).

**Wallpaper after a reboot:** `awww` forgets its image at every shutdown. MacShell remembers the wallpaper you picked
in the picker and puts it back at login (and `macshell-start` runs `awww restore` first). Pick a wallpaper once after
updating and it stays.

## Troubleshooting

| Symptom | Check |
|---|---|
| Glass looks flat / "Normal Blur" | `qsb` missing (install `qt6-shadertools`) — the log shows `[macbar-glass] state: failed`. Or ship a prebuilt `liquidglass.frag.qsb` next to `liquidglass.frag`; it is used as a fallback. |
| Glass shows no wallpaper | Wallpaper not detected: see [Wallpaper](#wallpaper). |
| Changing the wallpaper only changes the widgets and menus | `awww` is not installed or its daemon can't start. Install it, or set `wallpaperCmd` (see [Wallpaper](#wallpaper)); the log shows `[wallpaper] error:`. |
| Blank app icons | No Qt icon theme: `macshell-start` picks your GTK theme or Papirus / WhiteSur / Tela / Adwaita if installed. Otherwise install one (`sudo pacman -S papirus-icon-theme`) or set `QS_ICON_THEME` in `~/.config/macshell/env`. |
| Wallpaper is gone after a reboot | See [Fresh Arch install](#fresh-arch-install-recommended-route). Check `awww` is installed (`bash install.sh --doctor`) and pick the wallpaper once in the picker. |
| Slow or choppy on an old laptop | `bash install.sh --low-power`, and try `QSG_RHI_BACKEND=opengl` in `~/.config/macshell/env`. |
| No notifications | Another daemon owns the D-Bus name. Disable it and restart the shell. |
| Window menu actions, Alt+Tab focus, paste-after-pick, Log Out or the floating Settings window do nothing | Not on a Lua-config Hyprland 0.55+: run `hyprctl dispatch 'hl.dsp.no_op()'`. |
| No window previews / glass behind windows | Quickshell built without Hyprland Toplevel Export, or Settings → Dock Behavior → *Live window capture* is off. |
| Bluetooth shows nothing / won't power on | `systemctl status bluetooth` must be active (`sudo systemctl enable --now bluetooth`), `bluetoothctl show` must list a controller, and `rfkill list bluetooth` must not say *Soft blocked: yes* (the switch in Control Center un-blocks it). Pairing a new device: put it in pairing mode, open Control Center → Bluetooth (it scans for 10 s) and click it. |
| MacShell does not start with Hyprland | Hyprland 0.55+ with `hyprland.lua` ignores `hyprland.conf`: the autostart must be in the Lua file (`bash install.sh` puts it there). Test it by hand with `sh ~/.local/bin/macshell-start`. |
| Log | `qs log` (see `qs --help` for selecting the config). |

## Known issues

**Shell crash with `wl_display#1: error 0: invalid object NNN`** when many windows open/close quickly (a game launching,
spamming terminals) while live window capture runs. A window closes while a capture frame for it is still pending; Hyprland
does not answer that frame, the shell then destroys it, and the compositor drops the Wayland connection. Mitigations:

- Settings → Menu Bar → turn **Real-time glass** off (far fewer captures; the biggest win).
- Settings → Dock Behavior → turn **Live window capture** off.
- The shell already pauses glass captures while windows open/close.
- Auto-restart: the autostart the installer adds (`macshell-start`) already restarts the shell after a crash.

**Glitchy window capture** (previews or glass showing a wrong or stale frame): turn off Settings → Dock Behavior →
**Live window capture**.

Reproduced on Hyprland 0.56.2 / Quickshell 0.3.2.

## Credits

- **Original MacShell** by [Rickky](https://github.com/0-ss), with
  [vSuol](https://github.com/vsoultann) (collaborator). MIT License.
- **MacShell Improved** (this fork) maintained by
  [Lorenzo Ravaioli](https://github.com/lorenzoravaioli). MIT License.
- Emoji data from [GitHub gemoji](https://github.com/github/gemoji) (MIT).
- Bundled wallpaper: see [`wallpapers/README.md`](wallpapers/README.md).

See [LICENSE](LICENSE) for the full text. The original copyright notice is kept, as the MIT License requires.
