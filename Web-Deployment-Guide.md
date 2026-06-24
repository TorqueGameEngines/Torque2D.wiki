> **This guide has moved, and the Web build is being reworked.** Torque2D now uses a single CMake-based build for every platform.
>
> The Emscripten / WebAssembly target is currently being migrated to CMake and is **not yet available** from the current build. See **[Building from Source](Building)** for the overall build and platform status; this page will get up-to-date build steps when the Web target lands. The previous hand-maintained `engine/compilers/emscripten` scripts predate the CMake migration.

---

## About the Web target (background)

> ⚠️ The notes below describe the Emscripten target as it worked *before* the CMake rework and are kept for context. The exact build steps no longer apply; the platform limitations are likely still relevant.

**What it is:** Emscripten compiles the engine's C/C++ (via LLVM) to JavaScript/WebAssembly, so a Torque2D game can run in any browser with WebGL. Output is a `Torque2D.html` + `.js` + `.data` set served from a web server.

**Known platform limitations (to re-confirm when the build returns):**

- **Scrollers do not render.** WebGL has no clipping planes, which the scroller path relied on; a WebGL-compliant rendering path would be needed.
- **Changing scripts or assets requires a recompile** with Emscripten — the engine runs from a packed `.data` image, not a live filesystem.

**Browser support:** runs on any WebGL-capable browser; Chrome and Firefox historically gave the best performance.
