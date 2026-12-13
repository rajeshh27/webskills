---
name: interactive-web-showcase-builder
description: >-
  End-to-end blueprint for building flagship, scroll-driven 3D and tactile DOM/CSS websites
  (restaurants, consumer brands, cosmetics, luxury products, fashion, and interactive events).
  Use when asked to design, architect, prompt, or optimize a high-craft interactive showcase site
  using Three.js / React Three Fiber, GSAP ScrollTrigger, Lenis, or zero-WebGL CSS 3D motion,
  or when preparing consistent AI product photography, optimized 3D assets, and Safari-safe 60fps animations.
---

# Interactive Web Showcase Builder

Build flagship, story-driven websites using a disciplined **single-data, section-by-section, performance-hardened workflow** distilled from seven production showcase playbooks (Kilnhouse, Lay's Crunch, Roselle Lip Lab, ÉCORCE, Vikram & Nila, NOOLAM, and The Wok).

## 1. Select the Architectural Tier

Choose the lightest tier that delivers the required visual story:

| Tier | Best For | Core Stack | Signature Patterns |
| :--- | :--- | :--- | :--- |
| **Tier C: Zero-WebGL DOM** *(Fastest ROI)* | Restaurants, hospitality, fashion, editorial e-commerce | Plain HTML/CSS/JS or Next.js + CSS 3D + SVG + GSAP/Lenis | Rotating top-down table, 3D CSS `rotateY` menu book, dual-video wipe slider, SVG jelly ribbon, interactive clothes rail |
| **Tier B: Lean Vanilla 3D** | Single-product launches & D2C drops with procedural packaging | Vite + raw `three` + GSAP ScrollTrigger + Lenis | Concentric-ring arc carousel, lathed/pillow procedural meshes, `drawRange` ribbon swirl, photoreal SVG shade/flavor finder |
| **Tier A: Full R3F Flagship** | Multi-chapter brand worlds where one 3D hero travels across sections | Next.js (App Router/static) + `@react-three/fiber` + `drei` + GSAP + Lenis + Zustand | One Clock + `RIG` + pixel-timed `Director`, liquid dive shaders, DOM-box landing, 3D carrier builder, chapter GPU disposal |

Read [Architecture & Rendering Patterns](./references/architecture-patterns.md) before scaffolding 3D or CSS 3D mechanics.

## 2. Centralize the Data Schema First

Before creating any visual section:
1. Create a single typed data file (`src/data/catalog.ts` or `data.js`) holding **every** product/dish, price, description, tasting/ritual note, ingredient list, color palette (`accent`, `deep`, `ink`), opening hours, and schedule.
2. Require every section (Hero, Story, Menu Book, Cart/Pre-Order, Footer status) to read from this single file.
3. For theme switching in React/Next.js, update root CSS custom properties (`--accent`, `--deep`) via a Zustand subscription—never re-render the React root on active-item changes.

## 3. Prepare Cohesive Media Offline

Never rely on heavy unoptimized runtime assets:
- **3D Models (GLB):** Simplify with `gltf-transform` + `meshoptimizer` to `3.5k–9k` triangles and `512px` WebP textures (`60–510 KB` target). Split hero objects into shader-ready sub-meshes (`label`, `shoulder`, `metal`).
- **AI Product / Food Flat-Lays:** Generate the entire product set inside **one single image-model chat** with locked camera angle (`90°` straight down), locked lighting vector, identical tableware/props, and transparent or pure `#000000` background. Pack loose garnishes onto one `4×4` sprite sheet.
- **Video:** Encode desktop HD plus a `540p` mobile MP4 (`35–55%` smaller) with WebP posters. Serve behind HTTP `Range` support for iOS Safari.
- **Safari Filter Baking:** Never animate live SVG `<feTurbulence>` / `<feDisplacementMap>` filters—bake brushed typography and paint swipes into `2×`/`1×` transparent WebP sprites via Playwright.

See [Asset Pipelines & Performance Hardening](./references/asset-and-performance.md) for scripts and budgets.

## 4. Scaffold with Hard Architectural Invariants

Enforce these rules in the initial setup prompt before building any section:
1. **One Canvas, One Clock:** Run `lenis.update(time)` → `ScrollTrigger.update()` → `renderer.advance(time)` inside one `GSAP.ticker` callback. Never spawn competing `requestAnimationFrame` loops.
2. **Cached `VIEW` Object:** Store `{ scrollY, viewportHeight }` on resize/scroll events; **never** read `window.scrollY` or `window.innerHeight` inside animation frames (prevents layout thrashing). Ignore height-only resizes on touch devices (mobile URL bar).
3. **Viewport-Relative Poses:** Define three pose sets (`DESKTOP`, `MOBILE`, `MOBILE_SHORT` where `height/width < 1.95`) in viewport units (`100svh`, `cqw`).
4. **Explicit Z-Layering:** Enforce strict stacking (e.g., `Fixed Backdrops < Back Giant Type < WebGL Canvas < Front Copy/UI`, or `Photos < DOM Text < 3D Hero`).

## 5. Build & Visually Verify Section-by-Section

1. Use the copy-ready templates in [Prompt Templates & Acceptance Checks](./references/prompt-templates.md).
2. Build **one section per prompt** in scroll order, anchored to a visual reference or layout spec and negative constraints (e.g., *"never cover text"*, *"no ribbons on this arc"*).
3. After **every** section, inspect real browser captures at desktop (`1440×900` / `1600×900`) and mobile (`390×844`) and run 2–4 targeted fix iterations.
4. Pair every section with functional checks: reverse scrolling, keyboard `Tab`/`Enter`/`Escape` focus restoration, `prefers-reduced-motion`, and mobile tap-vs-scroll conflict resolution.

## 6. Run Dedicated Performance & Mobile Passes (Pre-Ship Gate)

Execute a final profiling pass under **Chrome `4×` CPU throttling** and **WebKit/Safari**, verifying:
- [ ] Zero per-frame layout reads (`innerWidth`, `scrollY`, `getBoundingClientRect` inside `raf`).
- [ ] No transitions on inherited `:root` CSS custom properties; cross-fade backdrops via `opacity` only.
- [ ] WebGL materials/PMREM pre-compiled via `compileAsync` + staggered texture uploads behind preloader (`≤2.5s` timeout cap); head `<link rel="preload">` for GLBs skipped on WebKit.
- [ ] Off-screen WebGL canvases sleep (`frameloop = "never"`); videos load lazily (`600px` margin) and pause off-screen.
- [ ] Mobile fits every stage on one screen without horizontal overflow at `390×844`, `360×740`, and short `16:9`.
