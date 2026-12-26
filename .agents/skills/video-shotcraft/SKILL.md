---
name: video-shotcraft
description: 124 motion-design shot recipes (camera moves, transitions, kinetic typography, UI reveals, data moments, logo outros) with tuned Remotion source code, plus beat-sync, sound-design and final-review references. Use when a Remotion scene needs a specific cinematic move or a product/promo video needs a shot plan, or to source CC0 sound effects from Freesound.
license: Apache-2.0
---

# Video Shotcraft

A library of shots, not a pipeline. OpenMontage's pipelines, approval gates and runtime
selection stay in charge; use this for how a single shot moves. Remotion only: if the
approved runtime is HyperFrames, port the idea, do not switch runtime.

## Use a Shot

1. Pick candidates from the table below by the job the shot has to do.
2. Read the recipe in `shots/<category>/<name>.md`. Recipes are in Chinese. Key headings:
   意图 = intent, 动效核心 = core motion, 参数表 = parameters and how they feel,
   已知坑 = known pitfalls, 参考实现 = path to the reference code.
3. Read that code under `demos/`. It holds the tuned timing; do not rebuild it from the name.
4. Copy it into the project with the `demos/_fixtures/` files it imports. Replace the
   sample brand, text, colours and fonts with the project's own.
5. Render stills at the start, middle and end, and look at them before rendering video.

Demos are 1920x1080 at 30fps. For 9:16, rebuild the layout; do not crop.

In **atelier** mode these demos are finished components, so read them for mechanics only.
In templated mode they may be adapted directly. Do not repeat one signature move in a video.

## Shots

| Category | Recipes |
|---|---|
| camera | `basic-3d-scene`, `crash-zoom-punch`, `cursor-flyover`, `depth-layer-moves`, `graze-face-tour`, `overhead-camera-moves`, `space-camera-moves`, `steep-tilt-glide`, `tension-camera-moves`, `terminal-3d` |
| data | `before-after-slider-scrub`, `chart-live-moves`, `gauge-readout-moves`, `scroll-brake-moves`, `timeline-travel` |
| effects | `assemble-then-type-flyin`, `aurora-bloom-bg-flip`, `brand-frame-snap`, `fui-hud-moves`, `glow-flyline-moves`, `icon-performance-moves`, `impact-feedback`, `light-play-moves`, `radial-ripple-phone-chips`, `riso-print-hits`, `scan-bracket-sweep`, `scanline-annotate-focus`, `scanline-assemble-flyin`, `slam-entrance-moves`, `spotlight-sweep-moves` |
| interaction | `autolayout-gap-dial`, `canvas-materialize-moves`, `chip-grid-single-select-blackout`, `collab-cursor-moves`, `glass-pill-dictation-typing`, `hashtag-to-pill-materialize`, `picker-carousel-feature-cycle`, `segmented-thumb-hero`, `theme-switch-moves`, `type-and-filter`, `voice-waveform-live` |
| opening | `brand-ink-open`, `crane-rise-reveal`, `dataviz-landscape-open`, `fracture`, `icon-field-colorize`, `letterspace-materialize`, `magician-card-flourish`, `orbit-ring-title-open`, `spotlight-hero-card`, `stroke-segment-build`, `text-as-mask` |
| outro | `grain-dissolve`, `logo-shrink-wordmark-lockup`, `neon-triple-marquee`, `outro-group-photo-launch`, `ui-strip-away-outro`, `ui-to-brand-morph` |
| rhythm | `beat-cut-moves`, `beat-step-list-theme-cycle`, `panel-grid-moves`, `quad-split-parallel-scenes`, `rhythm-interrupt-moves`, `sakuga-timing-shift`, `speed-ramp-freeze`, `trailer-grammar-moves` |
| transition | `bottom-push-stack-wipe`, `card-flip-reveal`, `card-flock-tumble`, `circle-match-iris`, `gradient-transition`, `line-carry-transition`, `mosaic-reframe`, `page-turn-transitions`, `print-texture-transitions`, `shot-transitions`, `tear-streak-transitions`, `transition-hidden-cut`, `transition-travel`, `white-flash-logo-simplify-cut`, `wipe-transitions` |
| typography | `blur-slide`, `brace-expand`, `countdown-arc-scatter`, `document-typewriter-reveal`, `flying-words`, `glitch-cycle`, `gradient-word-sweep`, `lead-word-zoom-assemble`, `marker-underline-title`, `outline-word-fill`, `paper-title-card`, `pill-chip-slot-cycle-handled`, `pill-slot-cycle`, `text-column-converge`, `title-demote-to-label`, `type-assembly-moves`, `type-entrance-moves`, `type-rhythm-sync`, `typewriter-moves`, `vertical-word-roll-blur-cycle`, `word-relay-filmstrip`, `word-relay-geometry` |
| ui-entrance | `avatar-bracket-carousel`, `bezier-source-converge-merge`, `card-stack`, `carousel-3d`, `cloner-depth-echo`, `deck-deal-flyin`, `doc-park-left-pill-deal`, `draw-svg-trace`, `element-body-moves`, `integration-hub-map`, `list-reveal`, `list-stack-press`, `neon-frame-forerun`, `neon-frame-orbit-drop`, `page-waterfall-wall`, `product-card-progressive-assemble`, `radial-wave`, `research-card-stack-scroll`, `row-embed`, `value-stagger-gradient`, `wall-reveal-moves` |

## References (Chinese)

| File | Use for |
|---|---|
| `references/music-beat-sync.md` | Finding the real beat grid and pinning cuts to it |
| `references/sound-design.md` | Riser, impact and tail structure, levels |
| `references/sfx-sourcing.md` | Finding licensed sound effects |
| `references/aesthetic-rules.md` | Quality checklist |
| `references/final-review.md` | Independent review before delivery |
| `references/sequences/promo-energy-arc.md` | Shot order for a product promo |

## Tools

- `scripts/sfx-source.py`: search and download Freesound previews, CC0 by default, and
  record source and licence. Needs network access to `freesound.org` and `cdn.freesound.org`.
- `scripts/render-stills-fast.mjs`: render several stills with one browser. Run it from the
  Remotion project; needs `@remotion/renderer`.
- `lib/`: `PageCam`, `ClipCard`, `Caption`, `DigitRoll`, `FlashCut` and helpers. Copy, then edit.

## Limits

- 13 demo files need page screenshots in `public/textures/live/`. Upstream's samples are not
  included; capture the user's own page. These demos are the ones that call `staticFile(...)`.
- 4 demos need `@remotion/motion-blur`; `FlatPanel` and `helpers/camera` need `three`,
  `@react-three/fiber` and `@remotion/three`.
- Some demos assume macOS fonts and hard-code letter widths. Check spacing with your font.
- References mention upstream files that were left out. See `PROVENANCE.md`.
- Remotion has its own licence; larger companies may need a paid one.
