# Architecture, Shaders, 3D Pipeline & Web Audio Recipes

Reusable technical recipes distilled from real production builds.

---

## 1. GLB Optimization Pipeline (90%+ Size Reduction, Zero Quality Loss)

Raw AI/sculpted `.glb` files (7–15 MB each) must be optimized before bundling using `@gltf-transform/cli` (`meshopt` + `webp` 1024px):

```powershell
gltf-transform optimize input.glb output.glb --compress meshopt --texture-compress webp --texture-size 1024
```

- Decode in Three.js via built-in `GLTFLoader` + `MeshoptDecoder` (`three/examples/jsm/libs/meshopt_decoder.module.js`) — works 100% offline with zero external WASM fetches.
- Always pre-warm ALL GLBs on app boot (`preloadAllProductModels()`) and cache resolved templates in a synchronous map so `createProductModelRigSync(id)` mounts real geometry on the **exact same frame** during transitions (zero 1-frame fallback flicker).

---

## 2. Dual-Variant Paired 3D Composition & Asymmetric Body-Pivot Math

When one product comes in two physical vessels/packages (e.g., two cream jars or two fabric pouches), compose both meshes inside a single `ProductModelRig` rather than splitting them into separate products:

1. **Inspect true vertex distribution first**: Asymmetric models (e.g., a ceramic jar with a long horizontal side tassel) have a bounding-box center pulled far away from the main vessel body. Centering by raw `Box3` causes severe mesh clipping when paired.
2. **Transform hierarchy inside `loadPiece()`**:
   - Step A: Normalize `scene` by `yawOffset`, center raw bbox, and scale via `pivot`.
   - Step B: Apply `localPivotOffset` on `pivot` so `(0, 0, 0)` aligns with the **actual vessel body center**.
   - Step C: Wrap `pivot` in `bodySpin` and apply `bodyYaw` so **all painted/embroidered patterns face forward/outward** toward the viewer (never facing inward toward each other!).
   - Step D: Wrap `bodySpin` in `holder` and apply the artistic composition `position` and screen-space lean `rotation` (e.g., left vessel upright & level, right vessel leaning gently clockwise `rz ≈ -0.28` with guaranteed horizontal clearance).

---

## 3. Non-Destructive PBR Material Upgrades (Preserve Original Relief/Artwork)

Never discard a GLB's original albedo/normal/roughness maps when recoloring. Instead, upgrade `MeshStandardMaterial` to `MeshPhysicalMaterial`, copying all texture maps:

### Recipe A — Icy Translucent Fluorescent Jadeite (冰種晴水翡翠螢光綠)
- Avoid Three.js `transmission` when using a separate `LivingBackdrop` pass (transmission only refracts objects in the same scene and renders black where the backdrop lives).
- Use:
  - `color: '#76cfb9'`, `roughness: 0.22`, `metalness: 0`, `ior: 1.66`, `reflectivity: 0.9`
  - `clearcoat: 0.96`, `clearcoatRoughness: 0.07` (vitreous jade polish)
  - `sheen: 0.9`, `sheenColor: '#cafff2'`, `sheenRoughness: 0.24`, `emissive: '#2b9980'`, `emissiveIntensity: 0.15`
- Inject linear-HDR Fresnel inner fluorescence right before `#include <opaque_fragment>` in `onBeforeCompile` (so ACES Filmic tone mapping rolls highlights off smoothly):
  ```glsl
  float jadeViewDot = clamp(dot(normalize(normal), normalize(vViewPosition)), 0.0, 1.0);
  float jadeFresnel = pow(1.0 - jadeViewDot, 2.2);
  outgoingLight += vec3(0.32, 0.88, 0.76) * jadeFresnel * 0.58;
  outgoingLight += vec3(0.04, 0.14, 0.115) * (0.35 + 0.65 * (1.0 - jadeViewDot));
  ```

### Recipe B — Pastel Glazed Porcelain (櫻花粉瓷釉 — Anti-Washout Under Bright Studio Lights)
- Under high studio exposure (`ACESFilmicToneMapping`, `exposure ≈ 1.1`), subtle pastel textures wash out to white.
- Restore rich porcelain color & crisp glaze reflections with:
  - `color: '#f0b6d1'`, `roughness: 0.24`, `ior: 1.54`, `clearcoat: 0.92`, `clearcoatRoughness: 0.08`, `sheen: 0.35`, `sheenColor: '#ffe0ef'`, `emissive: '#c86c98'`, `emissiveIntensity: 0.09`.

---

## 4. Living Backdrop & Horizontal Watercolor Scroll Dissolve Shader

Render a fullscreen WebGL quad (`LivingBackdrop`) before `renderer.clearDepth()`:
- **Living Wind & Waterfall**: Compute spatial masks locking central pedestals/pillars while displacing framing foliage with dual-sine gusts + value noise; add flowing vertical noise shimmer for waterfall scenes.
- **Ultra-Wide Hybrid Framing (`toContainUv`)**:
  - For normal desktop (`uViewAspect / texAspect <= 1.38`), use pure `contain` with softly blurred ambient edge bleed (zero crop, zero black bars).
  - For ultra-wide mobile landscape (`> 1.38`, e.g., 20:9 phones), cap horizontal shrink at `1.38` and scale `p.y` proportionally (`ultraFill = ratio / 1.38`) with a slight downward pedestal bias (`p.y -= clamp((ultraFill - 1.0) * 0.08, 0.0, 0.085)`). Mirror the exact inverse math in `imageUvToWorld()`!
- **Horizontal Eastern Scroll Dissolve (`uUseScroll = 1.0`)**:
  - Combine 4-octave FBM (`macroWave` + `microBleed`) + high-frequency horizontal `riceFiber` noise along `coordX = uScrollDir > 0.0 ? vUv.x : (1.0 - vUv.x)`.
  - Layer translucent product-tinted wet pigment wash (`uInkColor`), warm rice-paper deckle lift, and a delicate champagne-gold leading edge (`exp(-pow((signedDist - 0.005) / 0.012, 2.0))`), synced with 60 fine gold-dust particles sweeping along the advancing front (`triggerScrollSweep`).
  - Enter unrolls left-to-right (`uScrollDir = 1`); Exit rolls back right-to-left (`uScrollDir = -1`).

---

## 5. Pure Web Audio API Synthesized Soundscape (0 KB External Media)

Build a singleton `SoundEngine`:
- **Reverb & Noise**: Generate a 2.4s low-passed exponential impulse response (`ConvolverNode`) + 4s pink-noise `AudioBuffer` once on unlock.
- **Unlock & Etiquette**: Unlock on the first user click (Welcome CTA or Sound button), add a standalone top-right Mute/Unmute icon button, and listen to `visibilitychange` to auto-fade & suspend when switching tabs or locking phones.
- **BGM & Space Ambience**: Generative D-major pentatonic (`D3..A5`) silk-string pluck synthesizer (triangle + detuned 2nd/3rd harmonics + dynamic lowpass filter) + LFO-modulated courtyard breeze + space-specific ambience crossfades (e.g., gentle dual-band waterfall stream in mountain scenes).
- **Foley**: Xuan-paper bandpass sweep + ascending/descending pentatonic glissando on scroll transitions; upward pitch-glide water drops on ingredient expansion; soft paper turn + porcelain bell on efficacy card reveal; crisp 75ms jade tap on UI clicks (throttled hover ticks `>= 95ms`).
