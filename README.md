# Ditto

Company of Heroes 2 screen overlay with a clickable monitor switch.

## Download and install

[Download Ditto v2.25 for Windows](https://github.com/noxpax0/Ditto/releases/download/v2.25/Ditto_CoH2Overlay_Setup_v2.25.zip)

1. Extract the complete ZIP.
2. Run **Install CoH2 Overlay.bat**. It installs the overlay and its Python dependencies for your Windows user.
3. Start **CoH2 + Overlay** from your desktop. Set the game to Windowed mode.

The ZIP includes the Python source and installer. Existing settings are preserved on update.

## Change monitor

Click the red **Switch monitor** button at the bottom-left. Each click cycles to the next screen and saves your selection. The game stays on its current monitor.

- **Ctrl+Alt+M:** switch monitor.
- **Ctrl+Alt+G:** follow the game window automatically.
- Right-click the button for **Follow game**.
- **F8:** hide/show the overlay and button.
- **Ctrl+Alt+Q:** quit.

If the game traps the pointer on another screen, Alt+Tab first or use the shortcut. Restart the overlay after connecting/disconnecting monitors. The button covers a small part of the bottom-left HUD; F8 hides it when needed.

## v2.25 changes

Added the monitor button and keyboard switches, remembered selection, signed desktop coordinates, and 64-bit window-handle signatures. Borderless mode keeps the game on its current screen. MSS capture avoids mixing GPU output numbers and desktop monitor coordinates; performance may differ from the original capture path.

Python compilation, native button callbacks, negative window positions, hide/show, one-monitor behavior, cycling, and configuration persistence were tested. Live gameplay was not tested. Recognition remains designed primarily for Ostheer at 1920x1080.
