# Asset Pipelines & Performance Hardening

Offline build tooling, WebGL warm-up logic, Safari/iOS fixes, and pre-ship verification gates.

## 1. Offline Asset Pipelines

### 3D Model Decimation (`gltf-transform` + `meshoptimizer`)
- Isolate only required meshes; strip source branding.
- Weld vertices and simplify dense scans down to `3.5k–9k` triangles.
- Re-encode PBR textures to `512px` WebP (`60–510 KB` per model target).
- Split hero objects into shader-targeted sub-meshes (e.g., `label`, `shoulder`, `metal`) with clean cylindrical `0..1` UVs (`u = 0.5` facing `+Z`).

### Playwright Headless Bakers
- **3D-to-2D Badge Baker:** Render each optimized GLB once off-screen into a `480px` transparent WebP for 2D labels/cards.
- **Typography & Brush-Swipe Baker:** Render CSS/SVG-filtered brushed display text (`feTurbulence` + `feDisplacementMap`) on a running browser page and screenshot into `2×` and `1×` transparent WebPs (`srcset`) with cache-busted version query params.

### Python Packaging Texture Unwarper (`Pillow`)
For curved product photos (chips/pouches):
1. Strip white studio backdrops automatically (`shot`) or crop tightly (`photo`).
2. Unwarp the pillow outline so printed artwork lies flat.
3. Lay out top/bottom crimped seals to match 3D bag geometry UVs.
4. Export `1024×1536` edge-to-edge JPG/WebP textures.

### Web Worker Procedural Map Synthesis
Move heavy deterministic texture generation (e.g., seeded droplet condensation normal, refraction, and mist maps) into a Web Worker so initial boot remains interactive.

## 2. Video, Preloader & Hosting Infrastructure

- **Greenscreen MP4 Preloader:** Render liquid/smoke transitions on flat green MP4. Prime playback (`muted play → pause → rewind to 0`) while assets load, then key green out live in a WebGL fragment shader when ready. Always provide an animated WebP or procedural shader fallback.
- **Dual-Resolution Lazy Video:** Encode desktop HD + `540p` mobile MP4s (`35–55%` smaller) with poster frames. Attach `src` from `data-src` only when within `600px` of viewport; play when `≥15%` visible and pause off-screen.
- **Cloudflare Static + iOS Safari `Range` Worker:** Export static assets (`/out`), configure `_headers` (`max-age=31536000, immutable` for hashed chunks; 7-day cache for versioned models/labels/hero images), and ensure HTTP `Range` requests work properly so iOS Safari plays MP4 streams.
- **Progressive 2-Stage Image Swap:** Paint a lightweight preview image for immediate first paint, fetch full-resolution photography in the background, and swap only after `await img.decode()`.

## 3. WebGL Warm-Up Behind the Preloader

1. Request the 3D bundle immediately on module load.
2. Tick the preloader logo/counter by **wall-clock time** so shader compilation never stalls the intro animation.
3. Behind the preloader gate, throttle the 3D scene to `~4 fps` and skip GPU draws until warm-up completes:
   - Run `renderer.compileAsync` on pooled material/prop kits (`~10ms` slices, visible meshes first).
   - Pre-compile environment PMREM shaders asynchronously.
   - Upload large textures (`>= 512K` pixels) **one per frame** after program linking.
   - Perform one off-screen `primeDraw` with frustum culling disabled so geometry buffers upload before reveal.
4. **Hard Timeout Cap:** Never hold the preloader gate longer than `~2.5s` waiting for secondary warm-up.

## 4. Measured Cross-Browser Traps & Fixes

| Symptom | Root Cause | Production Fix |
| :--- | :--- | :--- |
| **iPhone swipe stutter (~160 ms/frame)** | WebKit executes SVG `feTurbulence` / `feDisplacementMap` on CPU every frame while moving | Bake filtered names & brush swipes to transparent WebP `srcset` (~45 ms/frame) |
| **Laptop swipe lag (~85 ms/frame)** | Transitioning an inherited CSS variable on `:root` restyles the whole DOM every frame | Cross-fade two backdrop layers by `opacity`; scope per-frame CSS vars to tiny subtrees (~30 ms/frame) |
| **Double GLB downloads on Safari** | WebKit ignores `<link rel="preload">` if cache/fetch keys mismatch | Skip head GLB `<link rel="preload">` on WebKit; match loader URLs identically |
| **Mobile ScrollTrigger jumps** | Mobile browser URL bar show/hide fires `resize` height changes | Cache `VIEW.height` from a `100vh` probe; ignore height-only resizes on touch devices |
| **Low mobile scroll FPS (19–43 fps)** | Hidden elements redrawing CSS drop-shadows or per-particle canvas blurs | Remove hidden shadow redraws; replace per-particle canvas blur with one pre-blurred glow sprite |
| **Blurry 3D CSS text** | Flat resting pages retain tiny non-zero Z/3D transform under CSS perspective | Set flat pages to exact zero 3D depth; round container centering to whole pixels |

## 5. Pre-Ship Verification Checklist

- [ ] Tested on Chrome (`4×` CPU throttle), real iOS Safari / WebKit, and Windows desktop.
- [ ] Zero `window.scrollY`, `innerWidth`, or layout measurements inside `requestAnimationFrame`.
- [ ] Off-screen 3D canvases sleep (`frameloop = "never"`) and off-screen videos pause.
- [ ] Chapter-owned GPU geometries/textures unmount and dispose when scrolling past distant chapters.
- [ ] Keyboard `Tab`, `Enter`, `Escape` focus-restoration, `prefers-reduced-motion`, and audio mute-by-default verified.
- [ ] Third-party 3D scan / photo / font attributions preserved in `CREDITS` / footer.
