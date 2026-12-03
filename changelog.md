# Blocky Outline (Argon) — v1.1.8
> **Minecraft `26.1.x` (`26.1.2`) · Fabric · Java 25**

Now on **Minecraft 26.1.x** — rebuilt for buttery-smooth high-refresh gameplay, richer 3D break effects, and smarter world-adaptive lighting.

### Highlights
- **5 Brand-New 3D Break Shockwaves (`Mining` tab):** Compact, crisp effects that feel awesome without blocking your view while speed-mining:
  - **Anime Slash** — Curved katana crescent cut with flying embers *(triggers a crossed **X-Slash** at Combo `x3+`)*.
  - **Mini-Cubes** — Shatters into tumbling glowing hologram cubes with real gravity arcs.
  - **Black Hole** — Pulls energy inward, then snaps outward into a spherical supernova.
  - **Lightning Dome** — Compact expanding electric sphere crackling with forked lightning bolts.
  - **Magic Sigil** — Rotating rune ring, counter-rotating hexagram, and a sleek vertical light pillar.
- **Combo Momentum (`x1` → `x5`):** Chain block breaks to amplify shockwave energy, unlock extra combo effects at `x3+`, hear rising amethyst chime notes, and track your streak on the HUD badge.
- **Dynamic Environment Mood (`Interface` tab):** Smoothly harmonizes your outline and glass fill with the world around you — underwater cyan, Nether ember, End violet, storm slate, golden sunset, sunrise rose, and dark-cave clarity lift.
- **Bubbles Particle Style (`Particles` tab):** Larger, glossy 3D rising bubbles with translucent bloom, dual pearl glints, gentle current drift, and glowing plankton motes.

### FPS & Smoothness Boost
- **Faster 3D Rendering & Particle Engine:** Shared per-frame particle caching cuts particle CPU work roughly in half, while precomputed lookup tables replace heavy math across shockwaves, motion curves, and Orbital rings.
- **Smarter GPU Batching & Zero-GC:** Targeted render-pass flushing, uniform-color fast paths, lazy visible-face shading, and zero per-frame allocations keep frame times flat even during rapid mining.
- **Silky 240Hz / 360Hz Pacing:** Nanosecond Lock-On timing, adaptive spring physics substeps, and ultra-fine frame-delta precision across World, HUD, and Menu animations.
- **Stutter-Free Menu Studio:** Batched gradient rendering, cached Color Picker grids, and background config saving eliminate menu lag and disk-I/O hitches.

---

## v1.1.7-argon *(Minecraft 1.21.11)*

Major graphics, motion, and particle overhaul for **Blocky Outline (Argon)**:

- **Motion Engine V3:** 5 physics curves (**Glide**, **Spring**, **Pop**, **Morph**, **Raw 0ms**), tunable **Overshoot**, **3D Motion Trails**, **Shape Morphing**, and **Focus Fade** with a live animated preview.
- **Modern 3D Particle Engine:** Dual-pass **Starlight**, **Sparks**, **Soul Fire**, **Sakura**, and **Orbital** styles with matching live menu previews.
- **Block Place Ripple & Mining Feedback:** Tactile snap-in brackets on block placement, Fresnel glass top sheen, aimed-face rim highlight, and a minimalist single-row **Block Info HUD**.
- **Performance & Polish:** Precomputed Oklab LUTs, Zero-GC rendering buffers, smarter GPU batching, preset slot deletion, and streamlined 7-tab studio UI.
