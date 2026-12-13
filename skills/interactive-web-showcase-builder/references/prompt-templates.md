# Prompt Templates & Acceptance Checks

Copy-ready prompts structured around the 5-stage section-by-section build loop. Replace bracketed placeholders before pasting.

## Template A: Master Brief (Step 0 — Project Shell Only)

```text
We are building "[Brand Name]", a one-page website for [describe business & narrative journey].

Stack:
- [Tier A]: Next.js (App Router, static export to /out), React, TypeScript, three.js (@react-three/fiber + @react-three/drei), GSAP + ScrollTrigger, Lenis, Zustand.
- [Tier B]: Vite, three.js, GSAP + ScrollTrigger, Lenis, plain JS and CSS.
- [Tier C]: Plain HTML, CSS, and vanilla JS (no framework, no build step) + GSAP/Lenis if needed.

Architecture rules:
- [If 3D]: ONE fixed, transparent, full-screen WebGL canvas (pointer-events: none) sandwiched between sticky 100svh "back" panels (giant type) and "front" panels (copy/UI) inside tall Stage sections (240-320vh).
- One unified clock: GSAP ticker drives Lenis, ScrollTrigger, and renderer.advance() in order. Zero extra requestAnimationFrame loops.
- Cache { scrollY, viewportHeight } on scroll/resize events; NEVER read window.scrollY or innerHeight inside animation frames. Ignore pure height changes on touch devices (URL bar).
- Plain mutable "rig" holds viewport-unit pose + 0..1 progress values; one paused GSAP timeline (1 time unit = 1 document px) scrubs into the rig; render loop damps toward it.
- Keep ALL products/dishes, prices, descriptions, notes, palettes, and hours in ONE central data file.
- Mobile is first-class: define DESKTOP, MOBILE, and MOBILE_SHORT (height/width < 1.95) pose sets.

Brand feel: [e.g. warm, tactile, editorial].
Palette: paper [#hex], ink [#hex], accent [#hex], gold/secondary [#hex].
Typography: Display [Font], Italic accents [Font], UI/Body [Font].

Set up the project, central data schema, font loading, CSS tokens, and empty shell now. Do not build sections yet.
```

## Template B: Reference-Anchored Section Prompt (Step 2 — Repeat Per Section)

```text
Build Section [N]: "[Section Name]" inside a [260vh] Stage (or native document section).

Reference behavior:
Attach/match the reference frame's exact layout, section order, and transition mechanics. Do not invent an unrelated layout.

Desktop layout (1440x900):
- [Describe left/center/right composition, giant backdrop type, interactive controls, and copy].
- Motion & feel: [Exact easing e.g. cubic-bezier(0.16, 1, 0.3, 1), duration, scrub/drag behavior].

Mobile layout (390x844):
- [Explicit adaptation: e.g. stacked vertical layout, 2x3 grid, tap replaces drag, fits one screen with zero horizontal overflow].

Constraints & Layering:
- Z-order: [e.g. Photos < DOM Text < 3D Hero Object; never cover body copy].
- Negative rules: [e.g. no extra badges, no ribbons on this arc, pause auto-drift on hover].

Check:
Verify in browser at 1440x900 and 390x844. Test reverse scrolling, keyboard Tab/Enter/Escape focus restoration, touch tap-vs-scroll behavior, and confirm zero layout reads inside animation frames.
```

## Template C: Dedicated Performance & Safari Hardening Prompt

```text
Profile the live site in Chrome Performance (including 4x CPU throttle) and WebKit/Safari. Do not degrade visual quality; optimize execution:

1. Layout & CSS: Cache viewport dimensions and section tops on resize only. Never transition inherited CSS custom properties on :root; cross-fade backdrops by opacity only. Scope per-frame CSS variables to minimal subtrees.
2. Safari SVG Filter Baking: Bake any animated SVG turbulence/displacement filters into 2x/1x transparent WebP sprites (keep SVG only as fallback).
3. WebGL Warm-Up (if 3D): Pre-compile materials via compileAsync (~10ms batches) and PMREM shaders behind the preloader, upload large textures 1 per frame after linking, and cap preloader wait at ~2.5s. Skip <link rel="preload"> for GLBs on WebKit to avoid double downloads.
4. Sleep & Tiering: Pause off-screen WebGL frameloops (frameloop="never"), lazy-load videos within 600px (540p mobile encodes), play videos only when >=15% visible, and use adaptive DPR (1.25-2.0).

Measure and report frame time (ms), FPS, and payload savings before and after each change.
```

## Template D: Single-Chat Consistent AI Product Flat-Lay Batch Prompt

```text
I'm building a premium [restaurant/brand] website. I place every [dish/product] separately in code, so I need [N] SEPARATE images, one after another, all in the exact same studio style. Generate Image 1 now, then continue with the next each time I say "next".

Strict rules for EVERY image:
- Camera exactly 90° straight down from above (flat lay). No perspective, no tilt, no angle.
- Soft warm daylight from top-left, short soft shadow toward bottom-right. Identical lighting in every image.
- Tableware: [e.g. round, handmade matte off-white speckled stoneware with a thin dark-brown rim — identical set in every image].
- Images 2..(N-1): transparent PNG background (only the object and its own soft shadow; no tablecloth, hands, text, logos, or utensils crossing the edge). If transparent alpha is unavailable, use pure flat #000000 background.
- Plate/object perfectly centered, filling ~90% of a 1024x1024 square.

The [N] images:
1. [Background texture, e.g. seamless tileable cream woven linen, evenly lit, no folds or shadows].
2..N-1. [List each dish/product with exact ingredients, garnish, and finish].
N. [Sprite sheet: one 1024x1024 image with 14 loose garnish items arranged in a clean 4x4 grid, none touching].
```

## Template E: Dual-Viewport Visual QA Fix Prompt

```text
Inspect screenshots at 1440x900, 390x844, 360x740, and a short 16:9 mobile viewport. Fix:
1. [Exact visual defect observed, e.g. "On mobile, tapping a strip opens it then jumps back on scroll" -> pause scroll-auto-open after tap until user scrolls ~1/3 viewport height].
2. [Exact clipping/blur defect, e.g. "Menu text looks soft" -> force flat resting pages to 0 depth and snap container to whole pixels].
Re-capture desktop and mobile screenshots and confirm zero horizontal overflow.
```
