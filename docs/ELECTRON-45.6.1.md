# Electron 45.6.1 for macOS 12 — Intel, Metal and OpenGL

Electron **45.6.1**, Chromium **156.0.8078.129**, Node **24.23.0**. Intel x86_64, minimum macOS **12.0**.

## Download

- `electron-v45.6.1-macos12-darwin-x64.zip` — 125,362,595 bytes.
- SHA-256: `1c05ebbd44db00358e74c64e4ee0e3d2806e742baaf8d6c76a73252e4bf43b59`.
- A matching `.sha256` file is attached.

## Build and compatibility

Official Release with Electron-pinned PGO and optimized ThinLTO. Metal-capable Macs retain Metal; Macs without a Metal device automatically select ANGLE OpenGL unless graphics switches are supplied explicitly. Existing macOS 12 compatibility changes are retained.

Independent compatibility build, without Developer ID signing or notarization. ScreenCaptureKit system-audio loopback requires macOS 13. OpenGL support does not imply WebGL2 or WebGPU capability on old hardware.

[Source changes and build instructions](https://github.com/amstel8/legacy-brave-electron-opengl/tree/main/electron). Previous releases remain available. Brave remains the repository's Latest release.
