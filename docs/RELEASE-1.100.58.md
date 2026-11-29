# Brave 1.100.58 / Chromium 158 — macOS 12 Intel

Brave Core **v1.100.58**, Chromium **158.0.8127.42**. Intel x86_64, minimum macOS **12.0**. Supports Metal and automatic OpenGL selection on non-Metal Macs. Official Release build with PGO and optimized ThinLTO.

## Download

- `brave-v1.100.58-macos12-x64-metal-opengl.tar.gz` — 328,365,945 bytes.
- SHA-256: `59482257a0b371ec4583225593dfbff059bd50cdacd9eff50561c9903d28e56c`.
- A matching `.sha256` file is attached.

The app bundle reports **158.1.100.0**; the Brave source tag is **v1.100.58**. This is an independent compatibility build, without Developer ID signing or notarization.

## Validation

The build completed successfully: 53,862 steps in 12h 18m 48.77s. Build-host checks passed for x86_64 architecture, minimum OS 12.0, and headless startup with a local page. The same framework was subsequently installed and launched on macOS 12.7.6 with Radeon RX 6800 XT; the browser and GPU process started successfully.

Archive integrity and SHA-256 were verified. Framework SHA-256: `f243b1374d7a5f523890fb88d10fd909eedc398c14030823943f8f6c44c92710`.

Dedicated GPU/WebGL readback checks, automatic OpenGL 3.3/GLES2 on GeForce 320M, fullscreen input, partial-image loading, performance, media and extended stability remain unverified for this exact package. A running GPU process alone does not establish hardware acceleration or feature support. OpenGL support does not imply WebGL2 or WebGPU capability on old hardware.

## Installation

Quit Brave before replacing `Brave Browser.app` in Applications. Keep the existing Brave user profile to retain settings, bookmarks and site data. Previous releases remain available.

[Source recipe and compatibility changes](../recipes/brave-1.100.58/README.md).
