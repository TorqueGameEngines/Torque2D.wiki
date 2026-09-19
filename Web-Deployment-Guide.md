Torque2D can be compiled to **WebAssembly** with [Emscripten](https://emscripten.org/), so a game (or the in-engine editor) runs in any browser with WebGL — no plugin, no install. This page covers building the Web target, running it locally, deploying it, and the current limitations.

For the overall build system and the other platforms, see **[Building from Source](Building)**.

> **Status:** the Web target is part of the single CMake build and is runtime-verified — the Project Manager and toys render in-browser (text, sprites, and blended/lit draws). Verified with **emsdk 6.0.1**. The old hand-maintained `engine/compilers/emscripten` scripts predate the CMake migration and are no longer the build path.

## How it works (the short version)

Emscripten compiles the engine's C/C++ through LLVM to a `.wasm` module plus a `.js` loader. The browser owns the event loop, so instead of a blocking `while` loop the engine is driven once per animation frame (`emscripten_set_main_loop` → `Game->mainLoop()`), the same model as iOS/Android. Rendering goes through **WebGL 1.0** via Emscripten's `LEGACY_GL_EMULATION`. The canvas, its WebGL context and all keyboard, mouse and wheel input come from Emscripten's port of **SDL 2** — version 2.32.10, the same SDL the Linux build uses, so the two share their keyboard and text handling. The game's scripts and assets are packed at build time into a single `.data` image that is mounted as an in-memory filesystem — there is no live disk in the browser.

A finished build is four files:

| File | What it is |
|------|------------|
| `Torque2D_DEBUG.html` | the page shell (canvas + the JS that boots the module) |
| `Torque2D_DEBUG.js`   | the loader / runtime glue |
| `Torque2D_DEBUG.wasm` | the compiled engine |
| `Torque2D_DEBUG.data` | the packed script + asset tree (`main.cs`, `editor/`, `library/`, `toybox/`) |

## Prerequisites

- **The Emscripten SDK (emsdk).** Install it once:
  ```
  git clone https://github.com/emscripten-core/emsdk
  cd emsdk && ./emsdk install latest && ./emsdk activate latest
  ```
  Then activate it in the shell you'll build from:
  ```
  source ./emsdk_env.sh        # emsdk_env.bat on Windows cmd
  ```
- **A `make` program on your PATH** (the Web build uses the "Unix Makefiles" generator). On Windows, `mingw32-make`, MSYS `make`, or the Chocolatey `make` package all work.
- **CMake 3.21+** and **Python 3** (only for the tiny local web server below).

> **Windows / Git-Bash gotcha.** `emsdk_env.sh` shells out to `python`, which on Windows often hits the Microsoft-Store `python` stub and silently fails to export `EMSDK`/PATH. If `emcc` isn't found afterward, drive the tools directly instead: set `export EM_CONFIG=/c/Users/<you>/emsdk/.emscripten` and prepend `…/emsdk/upstream/emscripten` and `…/emsdk/node/<version>/bin` to your `PATH`. Then `emcc` and `emcmake` work.

## Building

From the repository root, with emsdk active:

```
./generate-emscripten.sh            # configures build/emscripten via emcmake
cmake --build build/emscripten -j   # compiles + links + packages the .data
```

`generate-emscripten.sh` is just a wrapper for `emcmake cmake -S . -B build/emscripten -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug`. `emcmake` points CMake at the Emscripten toolchain and defines `EMSCRIPTEN=1`, which selects the `platformEmscripten` back-end. Pass `Release` or `Shipping` to the script for an optimized build.

The output lands in `build/emscripten/` (not at the repo root — it's a web bundle, not run from the working directory like the desktop builds).

> **Changing scripts or assets? You must repackage.** The `--preload-file` asset trees are **not** tracked as CMake dependencies, so editing a `.cs` file or an asset does **not** trigger a rebuild of the `.data` on its own. After a script/asset edit, force it:
> ```
> rm build/emscripten/Torque2D_DEBUG.{html,js,wasm,data}
> cmake --build build/emscripten -j
> ```

## Running locally

A browser will not load a wasm app from a `file://` URL — you must serve it over **HTTP**. The simplest way:

```
cd build/emscripten
python -m http.server 8000
```

Then open **`http://localhost:8000/Torque2D_DEBUG.html`**. The Project Manager appears; pick the Toy Box (or your project) to run it. Bring up the in-engine console any time with **Ctrl + ~** (tilde).

## Deploying to a web server

Upload the four `Torque2D_DEBUG.*` files (keep them together) to any static host. Two things to get right:

- **MIME type for `.wasm`.** The server should send `application/wasm` for the `.wasm` file so the browser can stream-compile it. Most modern hosts do this already; if the page fails to start, this is the first thing to check.
- **The `.data` file is large.** The full editor bundle is about 136 MB (it ships the editor's prebaked fonts and all the toys). A game-only build — your module plus `library/`, without the editor — is far smaller. Trim what you preload to keep the download reasonable.

For your own game you'll typically boot straight into a module instead of the Project Manager; see `main.cs` for the `ModuleDatabase` scan/load lines, and rebuild so the `.data` reflects your content.

## Sizing the canvas

How big the game is depends on your page.

**If your page sizes the canvas with CSS, the page decides.** The game draws at whatever size the canvas is on the page, and follows it as the player resizes the browser window — the same way a desktop game follows its window being dragged bigger. For a deployed game this is usually what you want. Here's a complete page that gives the game the whole browser window; put it next to the four `Torque2D_DEBUG.*` files:

```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>My Game</title>
<style>
  html, body { margin: 0; height: 100%; overflow: hidden; background: #000; }
  #canvas { display: block; width: 100vw; height: 100vh; }
</style>
</head>
<body>
<canvas id="canvas" oncontextmenu="event.preventDefault()" tabindex="-1"></canvas>
<script>
  var Module = { canvas: document.getElementById('canvas') };
</script>
<script async src="Torque2D_DEBUG.js"></script>
</body>
</html>
```

The canvas must keep the id `canvas` — that's the element SDL draws into and reads input from. The engine replaces the page's title with its own window title once it starts.

**If your page leaves the canvas's size alone, the game decides.** That's how the `Torque2D_DEBUG.html` page that Emscripten generates behaves. The canvas opens at `$pref::Video::windowedRes`, or at `$pref::Video::defaultResolution` when `windowedRes` is empty, and changes size whenever the game asks for a new resolution. Resizing the browser window doesn't change it.

## Input in the browser

- **Typing** works on any keyboard layout. Accented letters, dead keys and input methods type what they should, into any text box whose font can draw them.
- **The mouse wheel** works: each notch is worth `$pref::Input::MouseWheelSpeed` (120 by default), and a trackpad's small movements add up to notches.
- **The mouse cursor.** While the game draws its own cursor, the browser's pointer is hidden over the canvas, so you only ever see one.
- **Fullscreen needs the player's say-so.** Browsers only let a page go fullscreen in answer to a click or a key press, so `$pref::Video::fullScreen` is *not* applied when the page loads. Call `toggleFullScreen()` from a button or a key binding instead, and the canvas goes fullscreen on that press. When the player leaves fullscreen with Esc, the game follows.
- **Locking the mouse** works the same way: the browser grants it on the player's next click.
- **`getDesktopResolution()`** reports the size of the player's screen.

## Current limitations

- **Scrollers don't render.** The `Scroller` object clips with OpenGL clip planes, which WebGL 1.0 doesn't have. A WebGL-friendly clipping path would be needed; until then scroller layers won't draw on the web.
- **No networking.** Browsers can't open raw TCP/UDP sockets, so the engine's `platformNet` is stubbed on the Web target — the TorqueScript networking APIs are present but non-functional.
- **Content is baked in.** As noted above, scripts and assets live in the packed `.data` image, so changing them means a recompile/repackage, not a live reload.
- **The clipboard stays inside the game.** Copy and paste work between the game's own text boxes, but not with other programs or other tabs.
- **Some keys also scroll the page.** While a text box has the keyboard, Home, End, Page Up and Page Down also scroll the web page, if the page is taller than the browser window — Home and End move the text cursor *and* jump the page. A page whose canvas fills the window, like the one in [Sizing the canvas](#sizing-the-canvas), can't scroll, so it doesn't happen there.

## Fonts on the web

The Web build has no system font service, so text is handled two ways, automatically: the engine's self-contained `.uft` glyph caches (shipped with the editor) render directly, and anything not in that cache is rasterized at runtime by **FreeType** (compiled to wasm) from a bundled **Roboto** face. The net effect is that web text behaves like the desktop — see the **[FontAsset Guide](FontAsset-Guide)** for the font system in general.

## Browser support

Runs on any WebGL-capable browser. Chrome and Firefox have historically given the best performance.

---

*Maintainer reference: the authoritative build recipe, the runtime fixes behind this round, and the known-issue list live in the engine repo at `cmake/BUILD-PLATFORM-NOTES.md` (the "Emscripten / Web round" section).*
