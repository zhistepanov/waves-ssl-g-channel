<h1 align="center">Waves SSL G Channel - Console Strip Plugin on Windows 10/11</h1>

<p align="center"><i>A channel strip plugin that emulates the SSL 4000 G series console for mixing and mastering inside a Windows DAW. This page documents requirements, settings files, parameter behaviors, and troubleshooting for mixing engineers, producers, and studio admins running it on Windows 10 and 11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves SSL G Channel on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zhistepanov.github.io/waves-ssl-g-channel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Waves SSL G Channel packages the SSL 4000 G console signal path into a single plugin instance: input trim, a four-band EQ, a dynamics section (compressor and gate), and output level control. It runs as VST3, VST2, and AAX inside a host DAW on Windows.

### What It Does

Processes a mono or stereo track through an emulated G series channel: high-pass filter, low and high shelving, two parametric mid bands, a VCA-style compressor with auto or manual attack and release, an expander/gate, and a final output fader. The EQ and dynamics can be reordered with a phase-invert and bypass on the output stage.

### Who It Is For

Mix engineers tracking vocals, drums, bass, and full sessions who want console-style color and control per channel. Useful for those already familiar with SSL routing conventions and for producers who want one plugin to cover EQ and dynamics without chaining separate processors.

### What Ships in the Build

A single installer that registers the VST3, VST2, and AAX plugin builds, plus the shared Waves license manager component. Presets, plugin settings, and cached graphics are written to the user app data folders documented below.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core x86-64, SSE4.2 | Quad-core or higher, AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x800, 100% scaling | 1920x1080, 125% scaling |
| Storage | 500 MB free on system drive | 1 GB free, SSD |
| Host | VST3, VST2, or AAX 64-bit host | 64-bit DAW with VST3 support, buffer 128-512 |

## Key Features

* **G Series EQ** , shapes low, mid, and high bands with shelf and parametric curves modeled on the SSL 4000 G console.
* **Dynamics Section** , applies VCA-style compression and expansion/gating with adjustable threshold, ratio, attack, and release.
* **Channel Routing** , reorders the EQ and dynamics blocks and includes output phase invert and bypass.
* **Stereo and Mono Modes** , processes mono or linked stereo tracks inside the DAW with independent gain staging.
* **Preset Manager** , stores and recalls channel strip settings through the host preset system or the built-in browser.
* **DAW Automation** , exposes every parameter to host automation for recall across sessions.
* **Low-Latency Mode** , runs with minimal added latency to support tracking through the plugin.
* **HiDPI Scaling** , renders the GUI at Windows display scaling without pixelation on 4K monitors.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Waves\SSL G Channel\` | Per-user plugin settings, window size, and recent preset list |
| `%APPDATA%\Waves\SSL G Channel\Presets\` | User preset files saved from the plugin browser |
| `%PROGRAMDATA%\Waves\SSL G Channel\` | Shared machine-wide preset banks and factory content |
| `%LOCALAPPDATA%\Waves\Caches\SSL G Channel\` | GUI bitmap and shader cache, safe to delete |
| `%PROGRAMDATA%\Waves\LicenseManager\` | License state and activation records |
| `%LOCALAPPDATA%\Waves\Logs\SSL G Channel\` | Runtime and crash logs used for diagnostics |

| Setting | Default | Notes |
|---------|---------|-------|
| `ui.scale` | `auto` | `auto`, `100`, `125`, `150`, `200` percent |
| `latency.mode` | `low` | `low` or `high` precision; low is for tracking |
| `dynamics.order` | `eq_first` | `eq_first` or `dynamics_first` |
| `automation.smoothing` | `on` | Smooths parameter zipper noise during automation |
| `update.channel` | `stable` | `stable` or `beta` |
| `log.level` | `info` | `error`, `warn`, `info`, `debug`, `trace` |
| `telemetry.enabled` | `off` | Local-only usage counters, no network send |

## Engine Comparison

| Processing Mode | Added Latency (samples) | CPU Load (single core, %) | Oversampling | When to Pick |
|-----------------|-------------------------|---------------------------|--------------|--------------|
| Low-Latency | 0 | 4 to 7 | Off | Tracking through the plugin |
| Standard | 64 | 6 to 10 | 2x | General mixing |
| High-Precision | 256 | 12 to 20 | 4x | Mastering and offline render |
| Offline Render | n/a | 15 to 25 | 4x | Bounce and stem export only |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Bypass plugin | `Ctrl+B` |
| A/B compare settings | `Ctrl+Alt+A` |
| Toggle EQ section | `Ctrl+E` |
| Toggle dynamics section | `Ctrl+D` |
| Reset hovered parameter | `Alt+Click` on knob |
| Fine adjust knob | `Shift+Drag` |
| Save preset | `Ctrl+S` |
| Save preset as new | `Ctrl+Shift+S` |
| Open preset browser | `Ctrl+P` |
| Toggle phase invert | `Ctrl+I` |
| Copy settings to clipboard | `Ctrl+C` (in host focus) |
| Paste settings from clipboard | `Ctrl+V` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--install` | none | Register plugin builds with the host |
| `--uninstall` | none | Remove plugin registrations and caches |
| `--preset-dir` | path | Point the plugin at a custom preset folder |
| `--reset-config` | none | Restore default settings files |
| `--log-level` | `error\|warn\|info\|debug` | Set runtime verbosity |
| `--scan` | none | Verify VST3/VST2/AAX registration |
| `--export-presets` | path | Dump factory presets to a folder |

```
"WavesSSLChannel.exe" --log-level debug --preset-dir "D:\Audio\Presets\SSL G"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | Invalid argument |
| 2 | Plugin scan failed |
| 3 | Path not writable |
| 4 | License not found |

## Troubleshooting

### Plugin not listed in the DAW

The plugin installs but does not appear in the DAW's plugin browser.

1. Run the DAW's plugin rescan, or clear its VST cache in preferences.
2. Verify registration with `--scan` and confirm the VST3 path under `%PROGRAMFILES%\Common Files\VST3`.
3. Make sure the DAW is 64-bit and set to scan the Common Files VST3 folder.
4. Reboot the DAW after rescan to refresh the browser.

### GUI clipped or blurry on 4K display

The plugin window is cut off or rendered at the wrong scale after moving between monitors.

1. Set `ui.scale` to a fixed value in the settings file.
2. Restart the DAW so the plugin reloads with the new scale.
3. Delete `%LOCALAPPDATA%\Waves\Caches\SSL G Channel\` and reopen the plugin.
4. Log out of Windows and back in if scaling was changed at the OS level.

### High CPU in a busy session

The session spikes to 100% CPU with several plugin instances.

1. Switch instance `latency.mode` to `low`.
2. Freeze or bounce tracks that do not need live adjustment.
3. Reduce the DAW buffer to 128 samples or less while tracking.
4. Check that High-Precision mode is not enabled on mix-only channels.

### Preset not loading or saving

Presets fail to load, or newly saved presets do not appear.

1. Confirm the preset folder exists and is writable by the current user.
2. Close the plugin, then reopen it to refresh the browser.
3. Check `%LOCALAPPDATA%\Waves\Logs\SSL G Channel\` for read or write errors.
4. Restore factory content by running `--reset-config` and rescanning.

## FAQ

### Can I run the same license on two Windows machines?

Activation follows the Waves license manager. One machine at a time is typical per license; use the license manager to move activation between computers.

### Does the plugin support offline and stem renders?

Yes. Use High-Precision or Offline Render mode for bounce and stem export to get the full oversampling path.

### Will settings survive a DAW project reload?

Yes. All parameters are exposed to host automation and saved in the project, and user presets in the preset folder persist across sessions.

## Notes

Waves SSL G Channel and SSL are trademarks of their respective owners, including Waves Audio and Solid State Logic. This documentation describes the product as supplied on Windows 10/11; plugin behavior depends on the host DAW and installed version.