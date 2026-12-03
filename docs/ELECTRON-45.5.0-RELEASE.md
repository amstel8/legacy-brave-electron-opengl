# Electron 45.5.0 for macOS 12 — Intel, Metal and OpenGL

Electron **45.5.0**, Chromium **156.0.8078.109**, Node **24.22.3**. Minimum macOS 12.0, x86_64. Independent compatibility build, unsigned and not notarized.

## Download

`electron-v45.5.0-macos12-darwin-x64.zip` — 125,160,936 bytes.

SHA-256: `c614df84523f341a648fb997fed435b88cf3757185cb20067ccc4dfc21a8f29d`. Matching checksum file attached.

## Build

Electron v45.5.0 at `432a0b266147fa71bca3bbc1300746c9ace2340b`, Chromium at `f8ec2e9b4054b80e455132faba2ce1a3548be61b`. Built on November 26, 2026, with Official Release settings, Electron-pinned PGO and optimized ThinLTO. The existing macOS 12, Metal and automatic OpenGL compatibility patches are included.

## Validation of this exact ZIP

On macOS 12.7.6 with NVIDIA GeForce 320M, Electron opened a test window and automatically selected ANGLE OpenGL 3.3 with Skia Ganesh. Hardware compositing and rasterization were enabled. WebGL1 returned pixels `[51,102,204,255]` with GL error 0 and no child-process exits during the check. As expected, WebGL2 was unavailable on this GPU. ZIP integrity, SHA-256, runtime versions and bundle minimum OS 12.0 were verified.

Metal and forced OpenGL checks on an AMD FirePro D300 Mac Pro timed out in an SSH session without a logged-in desktop user. Those checks are inconclusive for this ZIP. Extended stability and media use were not tested.

ScreenCaptureKit system audio requires macOS 13. Automatic OpenGL selection detects absence of a Metal device; later Metal driver failures are not covered.

[Source patches and build instructions](https://github.com/amstel8/legacy-brave-electron-opengl/tree/electron-v45.5.0-macos12-x64/electron) · [Validation results](https://github.com/amstel8/legacy-brave-electron-opengl/blob/electron-v45.5.0-macos12-x64/electron/validation/45.5.0.json)
