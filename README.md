# Ditto

Company of Heroes 2 screen overlay with monitor switching and ON/OFF controls.

## Download and run

[Download Ditto.exe — v2.27, Windows 64-bit](https://github.com/noxpax0/Ditto/releases/download/v2.27/Ditto.exe)

Close the previous overlay with **Ctrl+Alt+Q**, then double-click **Ditto.exe**. No Python installation, setup wizard, or administrator rights are needed. Do not run the old Python overlay alongside Ditto.

## Bottom-centre controls

- **Blue Switch monitor:** move the overlay to the next monitor.
- **Green Overlay: ON:** click to turn the overlay off.
- **Grey Overlay: OFF:** click to turn it back on.

The controls stay visible while the overlay is off. Screen analysis pauses while off, and your ON/OFF preference is remembered. The game stays on its current monitor.

Keyboard: **F8** toggles ON/OFF; **Ctrl+Alt+M** switches monitor; **Ctrl+Alt+G** follows the game; **Ctrl+Alt+Q** quits. Right-click Switch monitor for Follow game.

Settings and logs are saved in `%LOCALAPPDATA%\Ditto`. Existing CoH2Overlay settings are copied on first launch when available. Settings survive replacing the EXE. The bundled runtime extracts to a temporary directory while running.

## Fullscreen status

v2.27 leaves the game's display mode, window style, size, and cursor confinement unchanged. It raises its own windows when returning to the game. **Visibility in true exclusive fullscreen is not verified and is not claimed as supported.** Ditto remains a desktop overlay, not a DirectX game hook.

Restart Ditto after connecting/disconnecting monitors. If the game traps the pointer on another screen, Alt+Tab or use the keyboard shortcut. The control bar occupies a small area of the bottom-centre HUD.

Optional: `Ditto.exe --game` also launches CoH2 through Steam.

## Build and validation

[Source and build instructions](https://github.com/noxpax0/Ditto/releases/download/v2.27/Ditto-v2.27-source.zip) · [SHA-256 checksum](https://github.com/noxpax0/Ditto/releases/download/v2.27/Ditto.exe.sha256) · [All releases](https://github.com/noxpax0/Ditto/releases)

Tests passed for bottom-centre positioning, negative screen coordinates, ON/OFF callbacks, controls remaining usable while off, saved state, bundled startup, screen capture, and rendering. Game configuration remained unchanged during tests. Recognition remains designed primarily for Ostheer at 1920x1080.
