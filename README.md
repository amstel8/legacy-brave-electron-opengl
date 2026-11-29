# Legacy Brave, Electron and OpenGL for macOS 12

Independent Brave **1.100.58 / Chromium 158.0.8127.42** and Electron **45.4.1** builds for Intel Macs on macOS 12. Release assets contain binaries; this repository contains the compatibility patches, SDK declarations and build instructions. Full Chromium/Brave/Electron sources are fetched from their pinned upstream revisions.

Website: [Stay on Monterey](https://stayonmonterey.fyi/).

## Current Brave release

[**Download Brave 1.100.58 / Chromium 158 — Metal and automatic OpenGL**](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.100.58-macos12-metal-opengl).

Intel x86_64, minimum macOS 12.0, Official Release with PGO and optimized ThinLTO. Brave Core **1.100.58**, Chromium **158.0.8127.42**; bundle metadata **158.1.100.0**. The stable profile directory and macOS 12/Metal/OpenGL compatibility workarounds are retained.

Build-host architecture, minimum OS and isolated headless page checks passed. The same framework was installed and launched on macOS 12.7.6 / Radeon RX 6800 XT; the browser and GPU process started. Dedicated GPU/WebGL readback checks and automatic OpenGL 3.3/GLES2 on GeForce 320M remain pending for this exact package. Fullscreen/Avito/performance, media and extended stability were not revalidated. Older results apply only to their original binaries.

[Release notes](docs/RELEASE-1.100.58.md), [source patches/build recipe](recipes/brave-1.100.58/README.md), [validation record](tests/macos12/brave-1.100.58-validation.json). Independent unsigned third-party build; proprietary service credentials are placeholders and associated services may not work.

## Electron

[**Electron 45.4.1 / Chromium 156, macOS 12 x64**](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/electron-v45.4.1-macos12-x64) includes Node 24.22.3 and retains Metal plus automatic OpenGL selection on non-Metal Macs. This ZIP passed macOS 12.7.6 checks on RX 6800 XT with default Metal and explicit OpenGL, accelerated compositing/rasterization and WebGL1 pixel readback. **Automatic OpenGL 3.3/GLES2 on GeForce 320M remains pending for 45.4.1**; older release results do not validate this ZIP. Exact patches, build instructions and current validation coverage are in [electron/](electron/) and [release notes](electron/RELEASE.md). Earlier releases remain available.

## Earlier Brave releases

- [1.99.56](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.99.56-macos12-metal-opengl) — previous Chromium 157 build.

- [1.99.55](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.99.55-macos12-metal-opengl) — previous Chromium 157 build, validated with Metal and automatic OpenGL on GeForce 320M.

- [1.98.60-r2](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.98.60-r2-macos12-metal-opengl) — Chromium 156 with the native fullscreen input fix.

- [v1.98.60-macos12-metal-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.98.60-macos12-metal-opengl) — first Chromium 156 package, before the fullscreen input fix.

- [v1.97.59-macos12-metal-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.97.59-macos12-metal-opengl) — Chromium 155, previous Metal/automatic OpenGL build with detailed GPU and synthetic performance validation.

- [v155.1.97.0-macos12-metal](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-metal) — v1.97.56 / Chromium 155.0.8059.40, original Metal baseline.
- [v155.1.97.0-macos12-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-opengl) — v1.97.56 with opt-in OpenGL and the New Tab backdrop fix. This older release requires selecting OpenGL manually on non-Metal Macs.

## Source changes and build recipe

[Brave 1.100.58 / Chromium 158 source recipe](recipes/brave-1.100.58/README.md) records the macOS 12 build, SDK and Rust/WebAssembly fixes.

The previous Chromium 156 patches, application order, pinned revisions and image-loading workaround are in [recipes/brave-1.98.60/](recipes/brave-1.98.60/README.md). Top-level `patches/` and [BUILD.md](docs/BUILD.md) retain the earlier Chromium 155 recipe; use [the Chromium 158 recipe](recipes/brave-1.100.58/README.md) for the current release. Large upstream repositories are fetched from their pinned revisions. Electron has its own compatibility patches and SDK preparation recipe.

See the [previous Chromium 156 build details](docs/UNIFIED-1.98.60.md), [previous build validation](docs/UNIFIED-1.97.59.md) and [OpenGL validation history](docs/OPENGL.md). Upstream licenses continue to apply to all derived code and bundled resources.
