# Pitfalls, Mobile Landscape Adaptation & Deployment Checklist

Hard-won bug fixes and responsive rules proven across desktop and real mobile phones.

---

## 1. Critical Bug Prevention Checklist

- **Black Ingredient Circles (Texture Load Failure)**:
  - *Never* lazy-load specimen textures only when deconstructing. Call `preloadAllIngredientTextures()` on app boot with `loaded.needsUpdate = true` callbacks so all textures are GPU-ready even offline or if a dev server disconnects.
- **Medallions Overlapping Tall Central Models**:
  - Avoid uniform 360° circle layouts that place nodes at 12 o'clock and 6 o'clock directly behind tall jars/tubes. Always use balanced **left/right wing layouts** (and scale down slightly for 5–6 items: `densityScale = 0.88 / 0.80`).
- **Drag-to-Rotate Triggering Accidental Clicks**:
  - Track pointer travel distance (`Math.hypot(dx, dy) > 5px`). Once dragging starts, rotate the model with damped inertial momentum (`velocity *= 0.92`) and suppress click navigation/phase switching on `pointerup`.
- **Auto-Rotation Fighting GSAP Flight Tweens**:
  - Guard continuous `spinGroup.rotation.y += ...` inside `handleTick` with `&& !this.isTransitioning` so GSAP transition flights stay silky smooth.
- **Opacity Sorting Artifacts After Deconstruction**:
  - When restoring a translucent deconstructed model back to `opacity: 1.0`, reset `m.transparent = false; m.needsUpdate = true;` in GSAP's `onComplete`.
- **Model Scale & Clear Framing in Stage 3 (`efficacy`)**:
  - Restore solid opacity (`setDeconstructed(false)`) when entering Stage 3 and glide the 3D model to the left half (`-halfW * 0.44..0.52`) while the editorial card occupies the right half (`overflow-y: auto`).

---

## 2. Mobile Phone & WeChat Ecosystem Rules (20:9 Ultra-Wide Landscape)

Modern tall phones in Chrome/Safari landscape have ~`915x300` (`~3:1` aspect!) after browser chrome. Always implement all five rules while leaving desktop (`h > 520px && w > 900px`) untouched:

1. **WeChat / In-App Browser Guide (`MicroMessenger|QQ/|Weibo|DingTalk|AlipayClient|BytedanceWebview`)**:
   - In-app browsers block programmatic jumping to Chrome/Safari and distort landscape framing. Show an immediate overlay with an animated top-right arrow pointing to `···` ("點擊右上角『⋯』→ 選擇『在瀏覽器打開』") + a one-tap **Copy URL** button + a subtle "仍在此處預覽" fallback.
2. **Portrait Orientation Prompt + One-Tap Fullscreen Landscape**:
   - Detect portrait phones (`innerHeight > innerWidth && (coarse || mobileUA || innerWidth <= 560)`) and show an animated rotate-phone dialog that auto-dismisses the instant the phone rotates to landscape.
   - Where supported (`document.fullscreenEnabled`), include a **一鍵全屏橫屏參觀** button (`requestFullscreen()` + `screen.orientation.lock('landscape')` in `try/catch`) and a compact top-right **全屏** toggle to hide Chrome's chunky address bar (+35% vertical height!).
3. **Gallery Safe-Zone Clamping (`h <= 520 && w > h`)**:
   - Because `cover` crops top/bottom on `3:1` landscape screens, clamp gallery pillar model `worldPos.y` into `[-halfH * 0.12, +halfH * 0.24]` and shrink top HUD to `28px` height (hiding redundant brand pills) so all floating models remain 100% clear of the top bar.
4. **Wide-Wing Chevron Ingredient Spread on Short Landscape**:
   - Never reuse narrow portrait `radiusX` on landscape phones! Compute `radiusX = clamp(halfW * 0.66, 2.35, 4.15)` from the camera's true frustum half-width and stagger inner/outer columns (`chevron` layout) with smaller pills (`10px`) and smaller edge clamps (`68px`) so the central 3D model is completely unobstructed.
5. **Ultra-Slim Collapsible Bottom Dock**:
   - On `max-height: 520px and orientation: landscape`, compress `.product-dock` into a single `~36px` translucent glass capsule with a **collapse chevron (`▾` / `▴`)** that tucks the bar into a tiny corner pill for full-bleed inspection.

---

## 3. Public Publishing & Shareable URL Best Practices

- **Zero Login Wall**: On Vercel, create/configure the project with `ssoProtection: null`, `passwordProtection: null`, and deploy prebuilt static `dist/` with `--prod` so anyone on mobile or desktop opens it directly.
- **Chinese URLs & Punycode Trap**: Free `.vercel.app` subdomains only accept ASCII (`a-z0-9-`), and non-ASCII domains/paths convert to ugly `xn--...` or `%E9%...` strings when copied in WeChat/Chrome. Prefer a short, readable pinyin subdomain (e.g., `qingluzhai.vercel.app`) paired with rich Chinese `<title>`, `<meta name="description">`, and OpenGraph card preview metadata.
