# Brave 1.101.63 for Intel macOS 12

Brave Core `c144fb58e523f3bc40fc4c79ab9b306fc0416063`, Chromium 159.0.8154.59 at `feb46ee808abee961e9321277b70b55697d3f8ad`. Bundle metadata `159.1.101.0`.

Use the [previous recipe](../brave-1.100.58/README.md) for SDK, GN, PGO, ThinLTO and cached synchronization settings. Use pnpm 11.28.11 and [Node 26.13.1 for Monterey](../../node/README.md). Put its bin directory first on PATH and, after sync hooks, copy its Node binary to `brave/third_party/node/node-mac-x64/bin/node`. Export `PYTHONPATH` with Brave Core's script directory before hooks and compilation. Keep the upstream Node version requirement.

After upstream Brave patches, apply SDK compatibility, stable profile directory, OpenGL compatibility, New Tab backdrop, automatic OpenGL selection, static-image loading, fullscreen input and OpenGL page compositing, in that order. Apply the New Tab backdrop patch from Brave Core and the remaining compatibility patches from Chromium. The page compositing workaround gates full Core Animation layer promotion on the active ANGLE backend, excluding OpenGL from that path.

Use Python 3.14 to run `install-wasm-stdlib.py` with the exact macOS auxiliary Rust archive pinned by this Brave tag's EXTRA_DEPS. The helper verifies the compiler revision and checksum and extracts the WebAssembly target libraries. Use the pinned Rust compiler in PATH. Prepare an Official Release with macOS 12.0 deployment and plist minimum, SDK 15.5, Chrome/V8 PGO, optimized ThinLTO, and four ThinLTO backend jobs. Run `autoninja -C out/ReleaseOfficial -j12 brave` from Chromium.
