---
name: figma-sds
description: 'Figma Simple Design System (SDS) method for Vincent: variables, styles, components and Code Connect alongside React, primitives/compositions/layout structure, tokens/icons/dev-resources workflows. Use when relevant to Vincent design, UI/UX, web, motion or product work.'
---

# Figma SDS (Simple Design System)

- Source: https://github.com/figma/sds (checked 2026-12-23, commit 05525f7, 887 stars, alpha).
- Licence: MIT. Safety: instructions-only adaptation; no repo scripts/hooks/binaries run or copied. Never expose Figma tokens; use connector/secure flow.
- What it is: base design system showing Figma Variables, Styles, Components and Code Connect alongside a React codebase for a responsive web design system. Honest about code implications, customisable beyond theming.

## Structure to mirror
- `src/ui/primitives` main component library, cannot reduce further; `compositions` example arrangements; `layout` responsive layout (no Figma analogue); `hooks`, `icons` (generated), `images`, `providers`, `utils`.
- Code Connect templates + Storybook stories mirror same categorisation (`src/figma`, `src/stories`).
- `figma.config.json` documentUrlSubstitutions keep templates file-agnostic: `<FIGMA_[PAGE]_[COMPONENT]>` placeholders swapped per file.

## How to use for Vincent
- Portfolio/client design systems: define variables (colour, spacing, radius, type) first, primitives (button, input, card, nav), then compositions (hero, pricing, dashboard shell). Name layers semantically, auto layout everywhere.
- Tokens workflow: variables/styles to CSS theme; set codeSyntaxes so Dev Mode shows real token names, not raw values.
- Icons: generate icon components from Figma file, keep naming consistent design to code.
- Dev resources/component descriptions: bulk-manage so every component documents usage, states and code link.
- Caveats: alpha; Variables REST API read/write is Enterprise only; Code Connect needs Org/Enterprise + Full/Dev seat. Duplicate community file keeps node-ids when connecting a clone.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
