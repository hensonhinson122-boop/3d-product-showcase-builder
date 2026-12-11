# Skill Evolution Log (Living Growth Ledger)

> **Purpose**: This file makes `3d-product-showcase-builder` a **growing, self-optimizing skill**.
> - **Read** this log at the start of every new product showcase project.
> - **Append** a new version entry after completing each future showcase project or major iteration.
> - **Distill** durable lessons upward into `SKILL.md`, `architecture-and-shaders.md`, and `pitfalls-and-mobile.md`, and prune outdated/non-product noise.

---

## User Aesthetic & Engineering Profile (Accumulated)

- **Design Taste**: High-craft neo-Chinese botanical/editorial aesthetic (akin to 觀夏 / 聞獻 / museum exhibition); strongly dislikes cheap radial color-flash portals, rough procedural placeholders, emoji icons, and cluttered white boxes blocking 3D art.
- **Branding Preference**: Concise 3-character poetic "imagery + pavilion/studio" names (e.g., `青露齋`), traditional/simplified Chinese live toggle, strictly focused on product craftsmanship & efficacy (no sales/pricing clutter).
- **Visual Fidelity**: Prefers real user-supplied AI paintings brought to life via GLSL wind/water shaders + real compressed `.glb` 3D models + real botanical/material specimen photos paired with physical-form 3D micro-companions.
- **Audio Taste**: Restrained, atmospheric pentatonic guzheng/guqin generative BGM + gentle courtyard breeze + authentic foley (xuan-paper scroll sweep, porcelain/jade taps, dewdrop bloom, space-specific waterfall easter egg); auto-unlock on Welcome CTA with standalone mute toggle and tab-hide auto-pause.
- **Delivery Needs**: Both a public zero-login HTTPS production URL (mobile-first landscape + WeChat guidance) AND an offline double-click `dist-single/index.html` backup.

---

## Version History

### v1.0 — 2026-12-11 — 【青露齋 · 植物化學 3D 互動展廳】 (Baseline Distillation)
- **What was built**: 4-product 3D botanical showcase (Snow Cream dual-jar duet, Bamboo Lip Balm, Dual-Pouch Repellent with crushed wax crumbs + dried lavender buds, Icy Jadeite Mugwort Soap) featuring living watercolor backdrops, horizontal FBM watercolor scroll transitions, 3-stage product click loop (`panoramic -> ingredients -> efficacy`), pure Web Audio pentatonic soundscape, WeChat/mobile landscape adaptation, Vercel public deploy, and offline single-file HTML.
- **Key Breakthroughs Promoted to Skill**:
  1. Replaced full-screen radial flash with a 4-octave FBM + rice-paper fiber horizontal scroll dissolve shader + gold-dust sweep + synchronous zero-flicker 3D model flight.
  2. Solved asymmetric GLB clipping (ceramic jar with long horizontal tassel) via vertex-distribution inspection + `localPivotOffset` + `bodyYaw` so paired models have zero clipping and all decorative patterns face forward/outward.
  3. Built non-destructive `MeshPhysicalMaterial` recipes for icy fluorescent jadeite (linear-HDR `outgoingLight` Fresnel glow, avoiding black `transmission`) and pastel sakura-pink glazed porcelain (preventing studio light washout).
  4. Root-caused and fixed black ingredient medallions via boot-time eager texture preloading + left/right wing layouts.
  5. Solved real 20:9 phone landscape breakage (`915x300` Chrome bar) via gallery safe-zone Y-clamping, ultra-wide hybrid backdrop fill (`cappedRatio = 1.38`), frustum-aware wide chevron ingredient wings, 36px collapsible bottom dock, one-tap Fullscreen Landscape, and WeChat top-right `···` browser guide.
  6. Synthesized a zero-external-file 12 KB Web Audio pentatonic guzheng + convolution reverb + foley + waterfall easter egg engine.

---

## Template for Future Project Entries (Copy & Append Below)

```markdown
### v1.X — YYYY-MM-DD — 【Project Name】
- **Product Domain & Scope**: <brief 1-line summary of the products showcased>
- **New User Preferences Learned**: <new taste signals in visuals, motion, audio, or UX>
- **New Technical Patterns Added**: <new shaders, 3D rigs, UI layouts, or optimizations promoted to references/>
- **New Pitfalls Solved**: <root cause + permanent preventive rule>
```
