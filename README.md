# vibeup

English | [简体中文](docs/README.zh-CN.md)

**vibeup** is the host-side installer and configuration tool for the vibe family — [vibetty](https://github.com/second-state/vibetty), [vibekeys](https://github.com/second-state/vibekeys_app), and their companion hardware (VibeKeys keyboard / VibeWatch watch).

It does two things:

1. **Package management** — download and install prebuilt binaries from each project's GitHub Releases, following the same `<bin>-<version>` + symlink convention as the projects' `install.sh`.
2. **Device configuration** — talk to a VibeKeys keyboard or VibeWatch watch over BLE and manage its config: WiFi networks, MQTT server, ASR service, mic mode, key remapping, Tailscale binding, and more.

A built-in TUI ties both together in one panel.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/second-state/vibeup/main/install.sh | bash
```

or grab a prebuilt binary from the [latest release](https://github.com/second-state/vibeup/releases/latest) — `vibeup-linux-x64`, `vibeup-linux-arm64`, `vibeup-macos-x64` (Intel), `vibeup-macos-arm64`, `vibeup-windows-x64.exe` (each has a companion `.sha256sum`) — and put it on your `PATH`. Already installed? `vibeup update self` upgrades vibeup itself.

> **Windows note:** install.sh doesn't cover Windows yet — download `vibeup-windows-x64.exe` into `%USERPROFILE%\.cargo\bin`. If you don't have Rust installed, that directory is not on your `PATH` by default: add `%USERPROFILE%\.cargo\bin` to your user `PATH` (Settings → System → About → Advanced system settings → Environment Variables, or `setx PATH "%PATH%;%USERPROFILE%\.cargo\bin"`), then reopen the terminal.

## Usage

Run `vibeup` with no subcommand (or `vibeup status`) to see what's installed vs. the latest release:

```
package  installed  latest  latest-pre
vibetty  0.4.0      0.4.2   -
vibekeys 0.3.1      0.4.0   0.4.3-rc.1
```

### Guided setup (wizard)

New to the vibe family? `vibeup wizard` walks you through everything step by step: connecting a VibeKeys keyboard or VibeWatch over Bluetooth, picking your input method (or whisper ASR endpoint), installing vibekeys / vibetty, adding their agent plugins for Claude Code / Codex, configuring WiFi, and pointing the devices at your broker (LAN address, Tailscale, or EMQX):

```sh
vibeup wizard          # guided setup
vibeup wizard --demo   # same flow with fake devices (no BLE needed)
```

Every step can be skipped, and a summary at the end shows exactly what was installed and written.

### Packages

```sh
vibeup install vibetty              # latest stable release
vibeup install vibekeys v0.4.3-rc.1 # pin a specific tag
vibeup update                       # update everything
vibeup update vibetty --pre         # update one package to the latest prerelease
vibeup update self                  # update vibeup itself
vibeup uninstall vibekeys
```

Global flags:

| Flag | Effect |
|---|---|
| `--dir <PATH>` | Install directory (default `~/.cargo/bin`) |
| `--dry-run` | Print what would happen without downloading or writing |

Binaries are installed atomically as `<bin>-<version>` with a `<bin>` symlink (a copy on Windows) pointing at the active version; superseded versions are cleaned up automatically.

In the TUI's Packages tab, `vibeup` itself is listed on the first row — its updates show up there like any other package, so you can upgrade vibeup from within the TUI.

### Device configuration (BLE)

The `config` subcommands configure a VibeKeys keyboard or VibeWatch watch over Bluetooth LE. Both devices advertise the same service UUID, so the device type must be given explicitly (`vibekeys` or `watch`); vibeup connects to the first matching device it finds.

```sh
vibeup config show vibekeys                 # dump the full CONFIG snapshot

# WiFi — list order is connection priority, max 8 entries
vibeup config wifi watch show
vibeup config wifi watch add MySSID secret123
vibeup config wifi watch remove MySSID
vibeup config wifi vibekeys set '[{"ssid":"a","pass":"x"},{"ssid":"b","pass":""}]'

vibeup config server-url watch mqtt://broker.local:1883

# Whisper ASR service
vibeup config asr vibekeys --uri ws://asr.local:9000 --api-key KEY --model base.en
vibeup config asr vibekeys --clean          # clear ASR config

# Keyboard-only settings
vibeup config mic-model vibekeys ptt        # ptt (push-to-talk) | toggle
vibeup config prefer-asr vibekeys on

# Tailscale (watch reboots into the Tailscale page after this write)
vibeup config tailscale watch tskey-auth-...

# Key remapping (same binding syntax as `vibekeys keymap`)
vibeup config keymap vibekeys MIC '"hello\n"'   # quoted text = text macro
vibeup config keymap vibekeys CUSTOM CTRL+X     # single keys / combos

vibeup config reset watch                   # reboot the device to apply config
```

Many subcommands accept `--reset` to reboot the device after writing so the new config takes effect immediately.

#### Keymap binding syntax

`config keymap` rebinds one of the keyboard's physical keys — `MIC`, `CUSTOM`, `ESC`, `NEXT`, `BACKSPACE`, `SWITCH`, `ACCEPT`, `ROTATE` — to a new action. The binding argument takes one of these forms:

| Form | Meaning | Example |
|---|---|---|
| `"text"` | Text macro — typed verbatim when the key is pressed; escapes: `\n` `\r` `\t` `\\` `\"` `\0` `\xHH` | `'"/compact\n"'` types `/compact` then Enter |
| `A`, `5` | Single uppercase letter or digit | `Y` |
| key name | Any name from the table below | `delete`, `esc`, `f5` |
| `Mod+Key` | Key combo; modifiers: `ctrl` `alt` `shift` `option` `win` `cmd` `gui` `meta` | `Ctrl+C`, `Alt+Delete` |

Special key names (case-insensitive):

| Names | Key | Names | Key |
|---|---|---|---|
| `enter`, `return` | Enter | `space` | Space |
| `tab` | Tab | `escape`, `esc` | Escape |
| `backspace` | Backspace | `delete` | Delete |
| `insert` | Insert | `home`, `end` | Home / End |
| `pageup`, `pagedown` | Page Up / Page Down | `up`, `down`, `left`, `right` | Arrow keys |
| `f1` … `f12` | Function keys | `minus` | `-` |
| `equal`, `plus` | `=` key (for a literal `+` use `Shift+Equal`) | `semicolon`, `quote` | `;` `'` |
| `backquote`, `backslash` | `` ` `` `\` | `comma`, `period`, `slash` | `,` `.` `/` |
| `bracketleft`, `bracketright` | `[ ]` | `ctrl`, `shift`, `alt`, `gui`, `meta`, `win`, `cmd` | modifier keys pressed alone |

```sh
vibeup config keymap vibekeys CUSTOM delete       # CUSTOM acts as Delete
vibeup config keymap vibekeys MIC Ctrl+X          # MIC sends Ctrl+X
vibeup config keymap vibekeys ESC '"/compact\n"'  # ESC types /compact + Enter
```

### Autoshare daemon (macOS / Linux)

A background daemon that keeps every herdr agent pane shared to vibetty: on start it shares all current agents, subscribes to herdr's `pane.agent_detected` event, and shares new agents as they appear (share-only — closing an agent never unshares it). It also spawns `vibetty broker` (best-effort: if the port is taken or `~/.vibetty/config.toml` has no `[mqtt]` section, the daemon keeps running without it).

```sh
vibeup autoshare -d      # start detached (logs to ~/.vibetty/logs/vibeup-autoshare.log)
vibeup autoshare         # run in the foreground (logs to stderr)
vibeup autoshare status  # JSON: shared targets, broker state, herdr connection, uptime
vibeup autoshare stop    # stop the daemon (kills its `vibetty broker` child too)
```

Liveness and control go through a unix socket file at `~/.vibetty/autoshare.sock` — no HTTP. A leftover socket after a `kill -9` is detected and cleaned up on the next start. Requires herdr with the vibetty plugin installed; refuses to start otherwise. Not available on Windows.

### TUI

```sh
vibeup tui          # open the panel
vibeup tui --demo   # same flow with fake devices and data (no BLE)
```

Three tabs, switched with `Tab` or `1`/`2`/`3`:

- **Keyboard** / **Watch** — BLE device setup: entering the tab starts a background scan, discovered devices are listed for you to pick, and connecting opens a config screen grouped by feature (server / wifi / asr / …). Each row shows an action plus its current value; editable items turn into in-place input boxes, complex entries (adding WiFi) open a centered popup form, and the wifi list is dynamic (Enter to edit a password, `d` to delete, `add +` for a new entry). A resident BLE session keeps the connection alive and pops up a notice if the device disconnects.
- **Packages** — install, update, and uninstall vibetty / vibekeys (plus vibeup itself on the first row).

On a fresh machine (no vibe tools installed yet) the TUI offers to launch the wizard automatically.

Actions that need the terminal (scanning, installing) temporarily suspend the TUI and return when done.
