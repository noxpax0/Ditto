# Ditto

Company of Heroes 2 screen overlay with a clickable monitor switch.

## Download and run

[Download Ditto.exe — v2.26, Windows 64-bit, 49.1 MB](https://github.com/noxpax0/Ditto/releases/download/v2.26/Ditto.exe)

Double-click **Ditto.exe**. No Python installation, setup wizard, or administrator rights are needed. Start Company of Heroes 2 normally and use Windowed mode. Close the older overlay first with **Ctrl+Alt+Q**.

Settings and logs are saved in `%LOCALAPPDATA%\Ditto`. Existing CoH2Overlay settings are copied on first launch when available. Settings survive replacing the EXE. The bundled runtime extracts to a temporary directory while running.

## Change monitor

Click the red **Switch monitor** button at the bottom-left. Each click cycles to the next screen and saves your selection. The game stays on its current monitor.

- **Ctrl+Alt+M:** switch monitor.
- **Ctrl+Alt+G:** follow the game window automatically.
- Right-click the button for **Follow game**.
- **F8:** hide/show the overlay and button.
- **Ctrl+Alt+Q:** quit.

If the game traps the pointer on another screen, Alt+Tab first or use the shortcut. Restart after connecting/disconnecting monitors. The button covers a small part of the bottom-left HUD; F8 hides it when needed.

Optional: `Ditto.exe --game` also launches CoH2 through Steam.

## Standalone build

Unused video codecs, GPU capture libraries, preview libraries, and development modules are excluded. OpenCV uses one worker thread. The screen-analysis engine and monitor switch are retained. Supports 64-bit Windows 10/11.

[Source and build instructions](https://github.com/noxpax0/Ditto/releases/download/v2.26/Ditto-v2.26-source.zip) · [SHA-256 checksum](https://github.com/noxpax0/Ditto/releases/download/v2.26/Ditto.exe.sha256) · [All releases](https://github.com/noxpax0/Ditto/releases)

The packaged EXE passed engine/assets, screen capture, Tk button, bounded capture/render, and saved-monitor checks. Live gameplay has not been tested. Recognition remains designed primarily for Ostheer at 1920x1080.
