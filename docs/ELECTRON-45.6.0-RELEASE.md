# Electron 45.6.0 for macOS 12 — Intel, Metal and OpenGL

Electron **45.6.0**, Chromium **156.0.8078.114**, Node **24.23.0**. Intel x86_64, minimum macOS **12.0**.

## Download

- `electron-v45.6.0-macos12-darwin-x64.zip` — 125,320,499 bytes.
- SHA-256: `2ba1aeb6a66533870934391e080dd51e6466072d48931e83365009be179a4e1d`.
- A matching `.sha256` file is attached.

## Build and compatibility

Official Release with Electron-pinned PGO and optimized ThinLTO. Metal-capable Macs retain Metal; Macs without a Metal device automatically select ANGLE OpenGL unless graphics switches are supplied explicitly. Existing macOS 12 compatibility changes are retained.

Independent compatibility build, without Developer ID signing or notarization. ScreenCaptureKit system-audio loopback requires macOS 13. OpenGL support does not imply WebGL2 or WebGPU capability on old hardware.

[Source changes and build instructions](https://github.com/amstel8/legacy-brave-electron-opengl/tree/main/electron). Previous releases remain available. Brave remains the repository's Latest release.
