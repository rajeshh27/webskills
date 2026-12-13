# Architecture & Rendering Patterns

Core implementation patterns extracted across all seven flagship builds.

## 1. One Clock, One Rig, One Scroll Director (Tier A & B)

### Unified Tick Loop
Run smooth scroll, ScrollTrigger, and WebGL rendering in strict sequence inside a single `GSAP.ticker` callback so DOM text and 3D meshes never drift by a frame:

```text
ON START:
    VIEW = { y: 0, height: probe100vh.offsetHeight }
    smooth = Lenis(lerp: 0.085, wheelMultiplier: 0.95, smoothTouch: false)
    gsap.ticker.lagSmoothing(0)
    gsap.ticker.add((time) => {
        smooth.raf(time * 1000)
        ScrollTrigger.update()
        renderer.advance(time)
    }, true) // first callback
```

### Mutable `RIG` + Pixel-Timed `Director`
Store all 3D choreography in a plain mutable object (viewport-unit coordinates + `0..1` effect flags). One paused GSAP timeline whose time unit equals **1 document pixel** writes to `RIG`; the render loop exponentially damps toward `RIG`:

```text
RIG = {
    pose: { x, y, s, rx, ry, rz },   // viewport fractions (s = objectHeight / vh)
    progress: { story, dive, spot, read, burst, orbit, frost, pour, range },
    vel: 0, pointerX: 0, pointerY: 0
}

EVERY FRAME (dt):
    target = blend(heroPose, RIG.pose, rangePose)
    canPose = damp(canPose, target, rate=7, dt)   // 1 - exp(-rate * dt)
    if visibility < 0.04: snap(canPose, target)   // avoid streaking across screen
```

### Sticky Stage Sandwiches
Wrap scroll-driven chapters in tall `Stage` sections (`230vh–320vh`) containing sticky `100svh` panels:
1. Fixed colour backdrops (cross-faded via `opacity` only)
2. Sticky `back` panel (giant variable-width typography behind the hero)
3. Fixed transparent WebGL canvas (`pointer-events: none`)
4. Sticky `front` panel (body copy, hotspots, CTAs in front of the hero)
5. Floating nav pill, cart badges, film grain (disabled on mobile), preloader gate

## 2. DOM-to-WebGL Synchronization

### Landing 3D Objects Into HTML Product Cards
- Measure each card's placeholder `<div>` with `ResizeObserver` (on layout change only, never per-frame).
- Convert `rect.center` to world space at `z = 0` and offset `y` by `(VIEW.y - stageTop) / VIEW.height`.
- Skip measuring off-screen placeholders via `IntersectionObserver`.

### Zero-Jump Route Transitions
When clicking an item in a 3D carousel opens a product detail page:
- Ensure the carousel's selected pose is **mathematically identical** to the product hero's start pose.
- Trigger `router.push(productRoute)` early while the fly-in tween finishes over the persistent WebGL canvas.

### State & Re-Render Isolation
- Update global theme CSS variables (`--accent`, `--deep`) via a Zustand store subscription directly on `document.documentElement.style`.
- Wrap off-screen sections in `useDeferredValue(activeItem)` so hero swipe animations stay jank-free.

## 3. Procedural Geometry & Shaders

- **Lathed Hero Products (Lipsticks, Bottles, Pint Glass):** Define 2D profile curves in code so silhouettes stay perfectly smooth at any zoom with zero external licensing issues; expose animation uniforms/params (`open`, `twist`, `fill`).
- **Runtime `CanvasTexture` Labels:** Paint `2048×1316` labels asynchronously (`1` label per animation frame, never all at once). Record line `y` coordinates during painting so a spotlight shader can illuminate the back panel line-by-line in sync with DOM word highlighting.
- **Two-Sheet Liquid Sandwich:** Render a near-opaque shader sheet behind the 3D object (`alpha ~0.94`) and a translucent surface/foam sheet in front (`alpha ~0.26`, `0.96` at foam head) so the product sits *inside* the liquid.
- **Ballistic Pour Tube:** Deform a `32×160` unit tube in the vertex shader along a gravity parabola from container lip to rising liquid surface, adding varicose ripples and dynamic `smoothstep` front/tail end-caps.
- **Arcsine Fly-to-Cart Token:** Sample the front strip of a cylindrical label with `u = 0.5 + asin(x) / PI * k` to render lightweight 2D foreshortened flying tokens without extra WebGL draw calls.
- **Photoreal SVG Try-On:** Stack SVG layers (base skin tone, noise pores, lip shading, crease lines, specular gloss highlight) and tween hex values in JS for instant zero-asset shade switching.

## 4. Zero-WebGL Tactile DOM & CSS 3D Mechanics (Tier C)

- **Top-Down Rotating Table:** Place dishes around a circle (`i * 360 / N`); rotate the table `-current * stepDeg` and counter-rotate every dish `+tableRotation` so plates stay upright.
- **Scroll-Driven 3D CSS Menu Book:** Map scroll progress across `N` page leaves (`rotateY(-180 * t)` with `sin(PI * t)` lift and dynamic darkening). **Crucial sharpness rule:** when a page lies flat (`t === 0` or `t === 1`), set its 3D depth to exactly `0`, render only the top sheet of each pile, and round book centering to whole pixels so text never blurs under CSS perspective.
- **Mobile Tap-vs-Scroll Conflict Guard (Expanding Photo Strips):** On phones, auto-opening strips via scroll must pause after a user tap until `scrollY` moves by `~1/3` viewport height—otherwise scroll immediately overrides the tap.
- **Velocity-Reactive SVG Jelly Ribbons & Marquees:** Drive SVG `<textPath>` control points with damped sine sway + pointer repulsion, and lean horizontal marquees by `clamp(vel * k, -2.5deg, 2.5deg)` only while visible via `IntersectionObserver`.
