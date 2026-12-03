# Reverse Engineer Websites

A practical, production-tested methodology for recording, unpacking, reverse-engineering, and reconstructing interactive 3D WebGL websites into clean, modular TypeScript, React, and Three.js codebases using **[Gravity Browser](https://apps.microsoft.com/detail/9P5544LLWQMZ?hl=en-us&gl=MA&ocid=pdpshare)** and **Google AI Studio (Gemini 4 Hydrogen)**.

---

## Workflow Overview

1. **Record & Archive**: Capture a live browsing session of the target website using **[Gravity Browser](https://apps.microsoft.com/detail/9P5544LLWQMZ?hl=en-us&gl=MA&ocid=pdpshare)** so every network response, script, stylesheet, font, texture, audio file, and binary geometry asset is preserved.
2. **Hand Off to AI**: Provide the unpacked archive to **Google AI Studio (Gemini 4 Hydrogen)** to reconstruct the application into clean, maintainable source code.
3. **Verify & Deploy**: Validate the reconstructed build in a real headless browser and deploy to production.

---

## The 5-Step Reconstruction Methodology

### 1. Unpack & Inventory Every Asset First
- Inspect the archive directory/bundle and map all HTML, CSS, JS bundles, fonts, textures, videos, audio, and custom binary files (`.buf`, `.bin`, `.glb`, `.ktx2`, `.json`, etc.).
- Copy raw static media (`woff2`, `webp`/`png`/`jpg`, `mp4`, `mp3`, `.buf`, `.bin`) directly into `public/assets/...` instead of recreating media from scratch.

### 2. Reverse-Engineer Custom Binary Formats
- Never guess binary layouts. Search the archived JS for loader/parser functions (`DataView`, `TextDecoder`, `ArrayBuffer`, attribute names).
- Write a dedicated typed decoder (for example, a parser reading `[headerLen][JSON header][packed TypedArrays]` and unpacking quantized `Int`/`Uint` attributes back into `THREE.BufferGeometry`).

### 3. Extract Exact Values from Minified JS & CSS (Don't Eyeball)
Instead of rewriting animations by feel, search the archived JS/CSS strings for key selectors and uniform names to pull exact values:
- **Design tokens & layout**: `--color-*` variables, grid column spans, breakpoints, `z-index` layering (`#canvas` vs `#ui`), and padding/aspect ratios.
- **Shaders & materials**: Copy the exact GLSL vertex/fragment math (`u_showRatio`, `u_margin`, `u_radius`, `placementWeight`, HSV color interpolation, SDF rounded masks, bone skinning).
- **Constants & state machines**: Extract configuration tables (`LINES_DATA_LIST`, sticker atlas UV rects, bone frame ranges like float vs. transition vs. wave, camera FOV/positions, and scroll trigger formulas).
- **Coordinate-space nuance**: Watch how CSS vs. WebGL coordinate spaces interact. Three.js textures (`flipY = true`) + top-down screen CSS (`+Y` down) require flipping `uv.y` (`1.0 - v`), and Three.js converts CSS hex colors to linear space internally—so raw `ShaderMaterial` passes need explicit linear/sRGB handling to avoid color seams.

### 4. Reconstruct Cleanly in Modular Components (Respect Layering & GPU Budgets)
- Separate DOM UI sections from 3D/WebGL layers cleanly, preserving full-viewport (`fixed inset-0`) stacking for cross-section curves, portals, and fluid cursor wakes so ribbons and portals aren't clipped by individual section bounds.
- Match section background tokens seamlessly across boundaries (only placing solid contrast boards where the original site changes surface).
- Keep active WebGL contexts minimal (combine passes like line + video into one renderer per stage where possible), pause offscreen render loops, and snap smooth-damping variables on large programmatic scroll jumps.

### 5. Verify Visually & Programmatically in a Real Headless Browser
Never rely on `tsc`/build success alone—interactive WebGL sites fail silently at runtime:
- Run headless Chromium against the live dev server and capture console errors, uncaught exceptions, and WebGL context-loss events.
- Programmatically scroll to key milestones (hero, thumb slot, mid-transition stretch, section seams, portal entry/exit, tunnel, end screen, footer) and inspect DOM rects, inline transforms, shader progress, and PNG screenshots.
- Compare screenshots side-by-side against the archived site at matching viewports and scroll offsets, fixing visual regressions (seams, clipped curves, black/empty textures, inverted UVs, hover flashes) in tight inspect -> fix -> re-capture loops.

> *"Extract exact shaders, binary decoders, constants, CSS rules, and animation curves directly from the archive bundle—never approximate them from memory."*
> *"After building, verify in headless Chromium across key scroll positions with console-error logging and screenshot inspection until there are zero runtime errors and zero visual seams."*

---

## Reconstructed Sites Showcase

All projects below were recorded using **[Gravity Browser](https://apps.microsoft.com/detail/9P5544LLWQMZ?hl=en-us&gl=MA&ocid=pdpshare)** and reconstructed with **Google AI Studio (Gemini 4 Hydrogen)**.

### 1. Portfolio (LN4 Interactive Experience)
- **Live Demo**: [https://portfolio-mehdi-pi.vercel.app](https://portfolio-mehdi-pi.vercel.app)
- **GitHub Repository**: [https://github.com/elmehdi-khalda/portfolio-mehdi](https://github.com/elmehdi-khalda/portfolio-mehdi)

![Portfolio](docs/images/portfolio.jpg)

---

### 2. Lusion
- **Live Demo**: [https://lusionco.vercel.app](https://lusionco.vercel.app)
- **GitHub Repository**: [https://github.com/elmehdi-khalda/lusion-co](https://github.com/elmehdi-khalda/lusion-co)

![Lusion](docs/images/lusion.png)

---

### 3. Rayan Oram
- **Live Demo**: [https://rayan-oram.vercel.app](https://rayan-oram.vercel.app)
- **GitHub Repository**: [https://github.com/elmehdi-khalda/rayan-oram](https://github.com/elmehdi-khalda/rayan-oram)

![Rayan Oram](docs/images/rayan-oram.png)

---

### 4. Summer Afternoon v2
- **Live Demo**: [https://summer-afternoon-v2.vercel.app](https://summer-afternoon-v2.vercel.app)
- **GitHub Repository**: [https://github.com/elmehdi-khalda/summer-afternoon-v2](https://github.com/elmehdi-khalda/summer-afternoon-v2)

![Summer Afternoon v2](docs/images/summer-afternoon.jpg)

---

### 5. OFPPT Messenger
- **Live Demo**: [https://ofppt-messanger.vercel.app](https://ofppt-messanger.vercel.app)
- **GitHub Repository**: [https://github.com/elmehdi-khalda/ofppt-messanger](https://github.com/elmehdi-khalda/ofppt-messanger)

![OFPPT Messenger](docs/images/ofppt-messanger.png)

---

## License

This repository is licensed under the Apache 2.0 License.
