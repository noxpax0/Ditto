# CoH2 TeamLink â€” LAN/VPN preview

A separate portable Windows x64 EXE for sharing Company of Heroes 2 HUD information with up to three friends. No Python installation, account, cloud service, or subscription is needed.

## First use

1. Close Ditto or the old CoH2 overlay. Restart CoH2 once if another injected overlay was used in this game session.
2. Everyone runs `CoH2TeamLink.exe` and chooses a player name.
3. One player clicks **Host room**. Share the displayed LAN/VPN address and room code with your team. The host keeps TeamLink open. If Windows Firewall asks, allow the host on **Private** networks. TCP port: **27828**.
4. Friends enter the host address (for example `192.168.1.10:27828`) and room code, then click **Join room**. For a VPN, use the host's VPN adapter address. Do not copy the host's own `127.0.0.1` field: that address is only for the host's local connection.
5. Enter a match. Alt+Tab to TeamLink, click **Select resource bar**, and drag tightly around your manpower, munitions and fuel icons/numbers. Then select your **top-right unit icons**. Save each crop. Coordinates are remembered.
6. Enable **Capture my selected HUD areas**, return to the game, and let your friends do the same. The panel appears beneath the selected top-right roster area. For very tall rosters the panel is moved upward to stay on screen.
7. Press **F9** to pause capture when entering menus or after a match. Capture starts paused each time TeamLink launches. Alt+Tab automatically pauses transmission of live images until the game is foreground again.

## Independent controls

Bottom-centre buttons remain available even while the overlay panels are hidden:

| Button | Action | Keyboard |
|---|---|---|
| Blue Mode | This PC only / Shared with friends | Settings |
| Green/grey Overlay | Show/hide the panels; OFF also pauses your capture | F8 |
| Gold Resources | Show/hide the resource panel | F6 |
| Purple Units | Show/hide friend unit icons | F7 |
| Capture checkbox | Start/pause your outgoing HUD capture | F9 |
| Settings | Open settings (Alt+Tab may be needed in exclusive fullscreen) | F10 |
| Quit | Stop TeamLink | Ctrl+Alt+Q |

Resources and Units control what **you see**. To stop sharing your HUD, turn Capture off, turn Overlay off, switch to Local mode, disconnect, or quit. A request already in flight can finish; old images are hidden after four seconds and disconnected peers removed after fifteen seconds. The host can remain available to friends in Local mode until Disconnect or Quit.

## What the information means

- **Shared mode** displays small live image tiles from each friend's own selected HUD areas, updated approximately once per second. Resource values, income figures and unit portraits are the original game pixels, not guessed statistics or an OCR estimate. Choose tight crops for readable text. TeamLink does not identify or count units beyond what those icons show.
- **This PC only** displays this PC's current HUD view. It cannot reveal hidden teammate resources or provide their complete army roster without their companion app.
- A player marked **PAUSED**, **STALE**, or unavailable has no current live images shown. Names are self-entered; the app does not verify Steam identities or automatically determine teams.
- Only two selected HUD crops are sent. Full frames stay in local memory. Room codes are session-only and are not saved to settings or logs. Traffic is authenticated using HMAC and replay nonces but is **not encrypted**; use a trusted private LAN or VPN. Do not port-forward this preview to the public internet.

## Fullscreen and compatibility

The app renders inside CoH2's DirectX 11 presentation path, so it is designed for exclusive fullscreen as well as windowed mode and follows the game onto its monitor. The renderer only attaches to `RelicCoH2.exe` (or its dedicated test program); it does not read gameplay-memory values. Supported captures are standard SDR RGBA/BGRA frames up to 3840Ã—2160. It is not a general overlay for other games.

The new renderer passed a separate DirectX test covering drawing, clean-frame capture, state restoration and resizing. Its predecessor was tested in CoH2 exclusive fullscreen. This TeamLink preview has **not yet completed a real two-PC CoH2 session test**, so verify it in a skirmish before relying on it. Do not run Ditto and TeamLink together during initial testing. Updating a renderer requires restarting the game because Windows keeps the previous DLL loaded until the game exits.

## Troubleshooting

- Friends cannot join: check the host's LAN/VPN address, room code and Private-network firewall permission. Host and friends must have a route to the same private network. No relay or internet matchmaking is included.
- Blank/wrong HUD: check both selected crops in a match, enable Capture, return the game to foreground, and check that the host room is connected.
- Small text: select a tighter crop around the resource numbers. Large rectangles shrink to fit the panel.
- No overlay after an update: close TeamLink, restart CoH2, then reopen TeamLink.
- Settings/logs: `%LOCALAPPDATA%\CoH2TeamLink`. Settings are created on first run; the EXE extracts its bundled runtime to a temporary directory, so no installer is needed.

## Build and tests

Build on Windows x64 with Python 3.12, Pillow 13 and PyInstaller 6.22. NumPy is needed only for the developer tests, not the app. Native renderer: C++17, llvm-mingw, MinHook 1.3.4 (included source and license).

```powershell
python -m pip install Pillow==13.0.0 pyinstaller==6.22.3
./native/build-native.ps1 -Toolchain C:/path/to/llvm-mingw
python -m PyInstaller --clean --noconfirm TeamLink.spec
python -m pip install numpy==2.2.6
python test_teamlink.py
python test_native.py
./dist/CoH2TeamLink.exe --smoke-test
```

Seven automated tests cover authenticated room exchange, four-player capacity, wrong-code rejection, replay rejection, oversized requests, invalid images/addresses, paused/expired data, background clients, HUD crops and visibility switches. `test_native.py` opens a separate DirectX test window for about twenty seconds; add `--exclusive` only when you are ready for a fullscreen test. `--smoke-test` opens the settings window briefly without attaching to CoH2.

Third-party licenses are in `licenses/` in the source package and bundled in the EXE. This is an unofficial companion, not a Relic or SEGA product.

