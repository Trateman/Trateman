---
name: figma-to-code
description: 'Figma to Code method for Vincent: convert Figma selections to HTML, React, Svelte, Tailwind, Flutter, SwiftUI or Compose, responsive variants, export settings, privacy model and pre-ship review checklist. Use when relevant to Vincent design, UI/UX, web, motion or product work.'
---

# Figma to Code

- Source: https://github.com/bernaferrari/FigmaToCode (checked 2026-12-23, commit d279a71, 5,326 stars). Also listed in awesome_figma plugins.
- Licence: GPL-3.0. Safety: instructions-only adaptation; no plugin code/scripts/binaries run or copied. GPL copyleft applies if distributing modified plugin code; generated output review still required. Plugin itself: no network domains, no telemetry, conversion in Figma memory.
- Targets: HTML/React JSX/Svelte/styled-components, Tailwind v3/v4 (HTML/React/Twig), Flutter, SwiftUI, Jetpack Compose. Copy snippet or download starter (Vite/Next/Svelte/static, Flutter app, Xcode, Android).

## Workflow
1. Start one small Auto Layout frame (toolbar/card), not whole page. Exact colours: turn off Round colors; Tailwind rounding spacing/colours to tokens optional, prefix tw- (v3) / tw: (v4).
2. Responsive variants: same frame name + `@ width` e.g. `Catalog @ 360`, `@ 768`, `@ 1200`, select together; switches on parent width, smallest is fallback.
3. Settings: layer names in classes, embed vectors SVG, embed images Base64 (HTML), Color Variables to theme names (HTML/Tailwind/Flutter), Copy for AI bundles code + companion files + palette + warnings.
4. Limits: 4,000 nested layers, preview skipped over 1,200, downloads 25MiB images / 10MiB zip. REST exports use image placeholders, may differ for text/variables/grids/vectors.

## Review before shipping (always)
- Preview is HTML even for native: verify fonts, line breaks, clipping, masks, effects on target device/simulator/browser.
- Add behaviour + accessibility: real controls, labels, focus, actions, data, navigation, state. Looks-like-button is not a button.
- Does not read repo, map to existing components, or sync future edits; integrate manually into Vincent component library.
- Heed conversion warnings/known gaps per platform; overlapping Auto Layout in Flutter needs companion stack helper.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
