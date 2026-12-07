# Ditto

Company of Heroes 2 overlay with **DirectX 11 exclusive-fullscreen support**.

## Download

[Download Ditto.exe — v2.28, Windows x64, 56.9 MB](https://github.com/noxpax0/Ditto/releases/download/v2.28/Ditto.exe)

Close previous Ditto/CoH2Overlay instances, then run **Ditto.exe**. No Python installation or setup wizard is needed. Keep CoH2 in Fullscreen. Ditto waits for the game and hides its launcher after native drawing is confirmed.

When upgrading an already attached native build, restart CoH2 once to load the new component.

## In-game controls

Controls are at the bottom centre and are drawn inside the game frame:

- **Blue Game monitor:** indicates that the overlay automatically follows the game's monitor.
- **Green Overlay: ON / grey Overlay: OFF:** click to toggle analysis and overlay graphics.
- **F8:** toggle ON/OFF.
- **Ctrl+Alt+Q:** quit Ditto.
- **F6 / F7 / F9:** voice, sound, snapshot.

The control bar remains visible while analysis is off. Manual monitor selection is unnecessary in DirectX mode because the overlay is part of the game's frame. The previous desktop renderer and manual monitor switch are available with `Ditto.exe --desktop`.

Optional: `Ditto.exe --game` also launches CoH2 through Steam.

## How fullscreen support works

Ditto loads a bundled native DLL into CoH2 and hooks DirectX Present. It copies completed frame pixels for analysis and composites an RGBA overlay before presentation. It does not inspect gameplay-memory structures or change game files or display settings. Graphics context state is restored after drawing.

The component remains resident but stops drawing when Ditto exits or its heartbeat stops. Restart the game when updating the native component. Settings, logs and the cached native component are under `%LOCALAPPDATA%\Ditto`.

## Validation and limits

Verified in CoH2: DXGI reported exclusive fullscreen, the ON/OFF control was clickable, and the overlay survived an Alt+Enter round trip back to fullscreen. The integration check used a completed-match screen; prolonged match performance has not been stress-tested.

Isolated tests passed for exclusive-fullscreen pixel rendering, clean-frame capture, render-target restoration, swap-chain buffer resizing, and shutdown. The standalone EXE passed its packaged self-test.

Supports x64 DirectX 11 SDR RGBA/BGRA frames up to 3840x2160. Analysis and layout remain based on 1920x1080 and the original faction recognition. HDR and other graphics APIs are not supported.

[Source and build instructions](https://github.com/noxpax0/Ditto/releases/download/v2.28/Ditto-v2.28-source.zip) · [SHA-256 checksum](https://github.com/noxpax0/Ditto/releases/download/v2.28/Ditto.exe.sha256) · [All releases](https://github.com/noxpax0/Ditto/releases)

## CoH2 TeamLink — separate friends HUD app

[Download CoH2TeamLink.exe — 20.5 MB preview](https://github.com/noxpax0/Ditto/releases/download/teamlink-v1.0-preview/CoH2TeamLink.exe) · [Setup guide](TeamLink.md) · [Source and release](https://github.com/noxpax0/Ditto/releases/tag/teamlink-v1.0-preview)

Share your resource bar and top-right unit icons with up to three friends on a LAN or VPN. Includes separate Resources and Units switches, a Local/Shared mode switch, and an Overlay ON/OFF switch at the bottom centre. Everyone runs the same standalone EXE; one player hosts a room and friends enter the host address and room code.

Shared mode uses real cropped HUD pixels. Local mode shows only this PC’s current HUD, not hidden teammate data. Set the two crops in a match, then enable Capture. This new app has passed automated LAN and isolated DirectX tests; a real two-PC CoH2 session is still unverified. Close Ditto before testing TeamLink.
