---
name: Layered Hero Image Animation
description: Create an animated hero section by layering Photoshop-sliced PNG overlays on top of a main background image, with floating CSS animations and a radial fade effect. Use this when a user provides sliced/masked PNGs from a single design composition and wants to bring them to life with subtle movement.
---

# Layered Hero Image Animation

## Overview

This technique takes a single hero design (e.g., an AI-generated promotional poster) and brings it to life by:

1. **Slicing the design in Photoshop** into separate PNG layers (background + overlay elements)
2. **Stacking them in HTML** using CSS `position: absolute` overlays
3. **Adding floating CSS animations** with staggered timing to each overlay
4. **Applying a radial fade mask** to the background for seamless blending into the page

## Key Concept: Same-Canvas Overlays

The critical insight is that **all PNGs share the same canvas dimensions** from Photoshop. The user exports each element as a separate PNG but keeps the full frame size with transparent backgrounds. This means:

- Every overlay is the **exact same resolution** as `main.png`
- You simply stack them with `top: 0; left: 0; width: 100%; height: 100%`
- The transparent areas handle positioning automatically — no manual `top/left/right/bottom` percentage guessing needed

## Photoshop Preparation (User's Side)

Instruct the user to:

1. Open the original full design in Photoshop
2. Use masks to isolate each element they want to animate
3. Export each masked layer as a separate PNG **keeping the original canvas size**
4. Name them descriptively: `main.png`, `left.png`, `right.png`, `bottom.png`, etc.

## HTML Structure

```html
<!-- Layered Hero Image Composition -->
<div class="hero-scene">
    <!-- Base layer: full design with radial fade -->
    <img src="./hero/main.png" alt="Main hero background" class="hero-bg">
    
    <!-- Overlay layers: same canvas size, transparent backgrounds -->
    <img src="./hero/left.png" alt="Left element" class="hero-overlay hero-left">
    <img src="./hero/right.png" alt="Right element" class="hero-overlay hero-right">
    <img src="./hero/bottom.png" alt="Bottom element" class="hero-overlay hero-bottom">
</div>
```

## CSS Implementation

```css
/* ==============================
   HERO SCENE - Layered Image Composition
   ============================== */

/* Container: relative positioning context */
.hero-scene {
    position: relative;
    width: 100%;
    margin: 15px 0 20px;
}

/* Base background image with radial fade mask.
   The mask creates a bright center that fades to transparent at the edges,
   blending the image seamlessly into the page background color. */
.hero-bg {
    width: 100%;
    height: auto;
    display: block;
    mask-image: radial-gradient(
        ellipse 85% 75% at 50% 45%,
        rgba(0,0,0,1) 40%,
        rgba(0,0,0,0.7) 65%,
        rgba(0,0,0,0.2) 85%,
        rgba(0,0,0,0) 100%
    );
    -webkit-mask-image: radial-gradient(
        ellipse 85% 75% at 50% 45%,
        rgba(0,0,0,1) 40%,
        rgba(0,0,0,0.7) 65%,
        rgba(0,0,0,0.2) 85%,
        rgba(0,0,0,0) 100%
    );
}

/* All overlays share the same canvas size as main.png.
   Stack them exactly on top so masked elements land in their original positions. */
.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;  /* Allow clicks to pass through transparent areas */
}

/* Each overlay gets a unique floating animation with STAGGERED TIMING.
   Different durations (5s, 6s, 7s) prevent synchronized movement,
   creating a natural, breathing feel. */

.hero-left {
    animation: floatLeft 5s ease-in-out infinite;
}

@keyframes floatLeft {
    0%   { transform: translateY(0px) translateX(0px); }
    50%  { transform: translateY(-8px) translateX(3px); }
    100% { transform: translateY(0px) translateX(0px); }
}

.hero-right {
    animation: floatRight 6s ease-in-out infinite;
}

@keyframes floatRight {
    0%   { transform: translateY(0px) translateX(0px); }
    50%  { transform: translateY(-10px) translateX(-4px); }
    100% { transform: translateY(0px) translateX(0px); }
}

.hero-bottom {
    animation: floatBottom 7s ease-in-out infinite;
}

@keyframes floatBottom {
    0%   { transform: translateY(0px); }
    50%  { transform: translateY(-5px); }
    100% { transform: translateY(0px); }
}
```

## Animation Design Principles

### Staggered Timing
Each overlay uses a **different animation duration** (5s, 6s, 7s). This prevents all elements from bobbing in sync, which would look mechanical and unnatural.

### Movement Direction
- **Left elements**: Float up-right (`translateY(-8px) translateX(3px)`) — subtle diagonal
- **Right elements**: Float up-left (`translateY(-10px) translateX(-4px)`) — counter-diagonal  
- **Bottom elements**: Float up only (`translateY(-5px)`) — simple vertical lift

### Movement Magnitude
Keep movements **very subtle** (5–10px max). Large movements break the illusion that these elements belong to the same composition.

## Radial Fade Mask Tuning

The mask gradient controls how the background image blends into the page:

```
ellipse 85% 75% at 50% 45%
        │    │       │    │
        │    │       │    └─ Vertical center (slightly above middle)
        │    │       └────── Horizontal center
        │    └────────────── Vertical radius (75% of container)
        └─────────────────── Horizontal radius (85% of container)
```

**Gradient stops:**
| Stop | Opacity | Purpose |
|------|---------|---------|
| 40%  | 1.0     | Full visibility in center |
| 65%  | 0.7     | Beginning to fade |
| 85%  | 0.2     | Mostly transparent |
| 100% | 0.0     | Fully transparent at edges |

### Adjusting the Fade
- **More visible image**: Increase the first stop (e.g., `50%`) or increase radii
- **Stronger fade**: Decrease the radii or lower opacity stops
- **Off-center focus**: Change the `at 50% 45%` position
- **No fade needed**: Remove the `mask-image` properties entirely

## Desktop Responsive Adjustment

```css
@media (min-width: 992px) {
    .hero-scene {
        margin: 25px 0 30px;
    }
}
```

The overlays automatically scale with the container since everything uses `width: 100%`. No additional responsive adjustments are typically needed.

## Checklist

- [ ] User has sliced the design into separate PNGs with **same canvas dimensions**
- [ ] All PNGs placed in a dedicated folder (e.g., `./hero/`)
- [ ] `hero-scene` container is `position: relative`
- [ ] `hero-bg` (main image) is the first child (base layer)
- [ ] All overlays use `position: absolute; top: 0; left: 0; width: 100%; height: 100%`
- [ ] Each overlay has a unique `@keyframes` animation with different duration
- [ ] `pointer-events: none` set on overlays so clicks pass through
- [ ] Radial mask applied to `hero-bg` for edge blending
- [ ] Both `mask-image` and `-webkit-mask-image` set for cross-browser support
