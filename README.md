# Legacy Brave, Electron and OpenGL for macOS 12

> [!IMPORTANT]
> Brave, Electron, and Node.js builds now have separate repositories under [Legacy macOS 12 Builds](https://github.com/legacy-macos12-builds). Find downloads and build instructions there.
>
> | Project | Repository | Downloads |
> | --- | --- | --- |
> | Brave | [brave](https://github.com/legacy-macos12-builds/brave) | [Brave releases](https://github.com/legacy-macos12-builds/brave/releases) |
> | Electron | [electron](https://github.com/legacy-macos12-builds/electron) | [Electron releases](https://github.com/legacy-macos12-builds/electron/releases) |
> | Node.js | [node](https://github.com/legacy-macos12-builds/node) | [Node.js releases](https://github.com/legacy-macos12-builds/node/releases) |
>
> Existing releases and download links in this repository remain available.

Independent Brave **1.101.63 / Chromium 159.0.8154.59**, Electron **45.6.1**, and Node.js **26.13.1** builds for Intel Macs on macOS 12. Release assets contain binaries; this repository contains the compatibility patches, SDK declarations and build instructions. Full Chromium/Brave/Electron sources are fetched from their pinned upstream revisions.

Website: [Stay on Monterey](https://stayonmonterey.fyi/).

## Current Brave release

[**Download Brave 1.101.63 / Chromium 159 — Metal and automatic OpenGL**](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.101.63-macos12-metal-opengl).

Intel x86_64, minimum macOS 12.0, Official Release with PGO and optimized ThinLTO. Bundle metadata is **159.1.101.0**. Includes the OpenGL page compositing workaround. [Build recipe](recipes/brave-1.101.63/README.md).

## Electron

[**Electron 45.6.1 / Chromium 156, macOS 12 x64**](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/electron-v45.6.1-macos12-x64) includes Chromium 156.0.8078.129 and Node 24.23.0, with Metal and automatic OpenGL selection on non-Metal Macs. See [build instructions](electron/) and [release notes](electron/RELEASE.md).

## Node.js

[**Node.js 26.13.1 for Intel macOS 12**](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/node-v26.13.1-macos12-x64) includes npm and npx. Temporal is disabled. [Build recipe](node/README.md).

## Earlier Brave releases

- [1.100.58](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.100.58-macos12-metal-opengl) — Chromium 158.

- [1.99.56](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.99.56-macos12-metal-opengl) — previous Chromium 157 build.

- [1.99.55](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.99.55-macos12-metal-opengl) — previous Chromium 157 build, validated with Metal and automatic OpenGL on GeForce 320M.

- [1.98.60-r2](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.98.60-r2-macos12-metal-opengl) — Chromium 156 with the native fullscreen input fix.

- [v1.98.60-macos12-metal-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.98.60-macos12-metal-opengl) — first Chromium 156 package, before the fullscreen input fix.

- [v1.97.59-macos12-metal-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v1.97.59-macos12-metal-opengl) — Chromium 155, previous Metal/automatic OpenGL build with detailed GPU and synthetic performance validation.

- [v155.1.97.0-macos12-metal](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-metal) — v1.97.56 / Chromium 155.0.8059.40, original Metal baseline.
- [v155.1.97.0-macos12-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-opengl) — v1.97.56 with opt-in OpenGL and the New Tab backdrop fix. This older release requires selecting OpenGL manually on non-Metal Macs.

## Source changes and build recipe

[Brave 1.100.58 / Chromium 158 source recipe](recipes/brave-1.100.58/README.md) records the macOS 12 build, SDK and Rust/WebAssembly fixes.

The previous Chromium 156 patches, application order, pinned revisions and image-loading workaround are in [recipes/brave-1.98.60/](recipes/brave-1.98.60/README.md). Top-level `patches/` and [BUILD.md](docs/BUILD.md) retain the earlier Chromium 155 recipe; use [the Chromium 159 recipe](recipes/brave-1.101.63/README.md) for the current release. Large upstream repositories are fetched from their pinned revisions. Electron has its own compatibility patches and SDK preparation recipe.

See the [previous Chromium 156 build details](docs/UNIFIED-1.98.60.md), [previous build validation](docs/UNIFIED-1.97.59.md) and [OpenGL validation history](docs/OPENGL.md). Upstream licenses continue to apply to all derived code and bundled resources.
