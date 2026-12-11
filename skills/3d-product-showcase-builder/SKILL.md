---
name: 3d-product-showcase-builder
description: >-
  End-to-end blueprint and self-evolving skill for building, polishing, mobile-adapting,
  and publishing high-craft 3D interactive product showcase web pages (Vite + TypeScript +
  Three.js + GSAP + Web Audio API, producing both CDN web bundles and offline single-file HTML).
  Use this skill whenever the user asks to create, redesign, optimize, or publish a 3D product
  exhibition website, interactive HTML product showcase, or similar visual product landing page.
  Also updates its own evolution log and reference patterns after each future showcase project so
  the skill continuously learns and improves across sessions.
---

# 3D Product Showcase Builder (Self-Evolving Skill)

This skill encodes proven patterns, shaders, 3D asset pipelines, audio synthesis, mobile/WeChat adaptation, and deployment standards for museum-grade 3D interactive product showcase websites.

> **Scope Discipline**: Keep deliverables strictly focused on product presentation, craftsmanship, ingredients/structure, and interactive experience. Ignore unrelated chatter, budgets, charity/sales logistics, or pricing unless the user explicitly asks to include them.

---

## Step 0: Read Accumulated Growth Memory First

Before proposing architecture or writing code, ALWAYS read [evolution-log.md](./references/evolution-log.md) to inherit the user's proven aesthetic preferences, latest recipes, and avoided pitfalls from past showcase builds.

---

## Step 1: Align Creative Direction (Low-Friction, High-Taste)

When building a new showcase, clarify only the genuinely open product decisions (one focused question at a time via `ask_question` with a `(Recommended)` option):
1. **Product Roster & Real Assets**: Gather exact product specs, high-res background artwork (user-provided or AI-generated static paintings to animate via WebGL), real `.glb` 3D models (including multi-variant paired items), and ingredient/component specimen photos.
2. **Visual & Transition Direction**: Prefer painterly WebGL shaders (e.g., horizontal watercolor scroll dissolve) over harsh full-screen CSS color flashes. Respect user brand tone (e.g., restrained neo-Chinese editorial / museum aesthetic, zero emoji icons, crisp SVG icons).
3. **Audio & Localization**: Confirm bilingual/language needs and whether to include synthesized Web Audio BGM + interaction foley.

---

## Step 2: Standard Production Architecture

Use the lean, zero-jank single-context stack detailed in [architecture-and-shaders.md](./references/architecture-and-shaders.md):

1. **Core Stack**: Vite + TypeScript + Three.js (`autoClear = false`, single WebGLRenderer drawing `LivingBackdrop` first, then `clearDepth()` + 3D `scene`) + GSAP (`gsap.ticker`, `gsap.timeline()`, `gsap.quickTo()`, `gsap.matchMedia()` for `prefers-reduced-motion`).
2. **Four-Act User Journey**:
   - **Act 1 — Living Welcome Screen**: Wind-animated static painting + subtle 3D ambient life (butterflies/pollen) + centered editorial CTA (which also unlocks Web Audio).
   - **Act 2 — Multi-Product Exhibition Gallery**: Floating, gently rotating 3D models above pedestals/pillars; horizontal pointer drag (`> 5px`) rotates each model with damped inertia; clean tap (`<= 5px`) enters its dedicated space; top-left `← 返回首頁` + `ESC` always present.
   - **Act 3 — Painterly Transition**: WebGL FBM watercolor scroll unroll (`gallery -> product`) and reverse roll-back (`product -> gallery`), paired with synchronous zero-flicker 3D hero flight (`createProductModelRigSync`).
   - **Act 4 — 3-Stage Click Loop inside Each Product Space**:
     - **Stage 1 (`panoramic`)**: Uncropped full-frame living painting (`contain` + soft ambient bleed) + centered rotatable 3D product.
     - **Stage 2 (`ingredients`)**: Gentle zoom + balanced left/right wing specimen photo medallions + form-matched 3D micro-companions (droplets, powder, crumbs, dried buds, solids, capsules).
     - **Stage 3 (`efficacy`)**: Medallions collapse, solid 3D model glides cleanly left, editorial Overview & Core Efficacy card slides in on the right (plus optional collapsible telemetry & SOP/safety modals).
3. **Dual Build Targets**:
   - `npm run build` → fast HTTP/2 CDN multi-file bundle (`dist/`) for public sharing.
   - `npm run build:single` (`vite-plugin-singlefile`) → 100% offline standalone `dist-single/index.html`.

---

## Step 3: Mandatory Quality, Mobile & Audio Standards

Before finalizing implementation, consult and enforce:
- [architecture-and-shaders.md](./references/architecture-and-shaders.md): GLB `meshopt` + `WebP 1024px` compression, dual-model body-pivot zero-clipping alignment, non-destructive `MeshPhysicalMaterial` tinting (jadeite fluorescence, glazed porcelain), and pure Web Audio API pentatonic BGM + foley.
- [pitfalls-and-mobile.md](./references/pitfalls-and-mobile.md): Eager preloading of all textures & GLBs on boot (zero black circles), 20:9 phone landscape adaptation (gallery safe-zone, ultra-wide hybrid backdrop fill, wide chevron ingredient wings, 36px collapsible bottom dock), WeChat in-app browser top-right `···` guide + one-tap Copy URL, and Android Chrome one-tap Fullscreen Landscape.

---

## Step 4: Verification & Public Publishing

1. Run `npm run typecheck`, `npm run build`, and `npm run build:single` with zero errors.
2. Visually inspect desktop (`1280x800`), mobile portrait (`390x844` landscape prompt), and ultra-wide mobile landscape (`~915x340`) to verify:
   - 0 console errors, 0 shader warnings, 0 failed network requests.
   - All ingredient medallions crisp (0 black circles), zero overlap with central models or HUD.
   - Paired 3D models have zero clipping from every angle and decorative patterns face outward/forward.
3. Publish `dist/` to a public HTTPS production URL (`ssoProtection: null`, no login wall) and share both the live link and the offline `dist-single/index.html` path.

---

## Step 5: Mandatory Self-Evolution Protocol (Skill Growth Loop)

This skill is designed to **grow smarter with every future product showcase conversation**. Whenever you finish a new showcase build, major visual upgrade, or tough bug fix requested by the user:

1. **Append a concise entry to [evolution-log.md](./references/evolution-log.md)** containing:
   - Date, project/version tag, and product domain.
   - **New Aesthetic Preferences Learned**: e.g., user's taste in transitions, color grading, audio mood, naming cadence, or mobile ergonomics.
   - **New Technical Solutions & Recipes**: e.g., new shaders, model rigs, UI patterns, or performance optimizations.
   - **New Pitfalls Discovered & Fixed**: exact root cause + preventive rule.
2. **Promote & Distill**: If a newly learned pattern or pitfall applies generally to future product showcase sites, merge it concisely into [architecture-and-shaders.md](./references/architecture-and-shaders.md), [pitfalls-and-mobile.md](./references/pitfalls-and-mobile.md), or this `SKILL.md`.
3. **Prune Noise**: Never log casual chat, unrelated troubleshooting, charity/pricing logistics, or superseded failed attempts—keep all reference files tight, high-signal, and immediately reusable.
