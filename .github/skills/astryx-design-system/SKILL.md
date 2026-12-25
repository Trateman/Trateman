---
name: astryx-design-system
description: "Astryx (astryx.atmeta.com, meta/astryx) Meta open-source React 19+ design system: 150+ accessible components, brand theming, dark mode, templates and agent-ready CLI/docs. Use for React 19 product UI needing a cohesive system, verifying beta status, bundle size and MIT licence first."
---

# Astryx Design System

- Sources: https://astryx.atmeta.com/ and https://github.com/meta/astryx (meta/astryx). Installed 2026-12-25 from Csaba resources as an adapted instructions-only skill.
- Purpose: Meta's open-source design system, rebuilt from its internal system: typed React components with pre-built CSS, brand-level theming, dark mode, ready templates and a CLI/docs built for people and AI agents to use the same reference.
- Scale/stack: 150+ accessible components (counts drift by version; some reports 170+), several ready-made themes, page templates, React 19 or later required, authored with StyleX (invisible to consumers on the simple CSS path), TypeScript. Packages under the @astryxdesign scope (core, cli, theme-*); verify exact package names/versions on official docs.
- Status: currently in Beta (0.x) at last check, MIT licence reported on official pages; verify both on astryx.atmeta.com / meta/astryx before adoption. Charts/lab packages may be canary/experimental only; do not promise them as stable.

## When and how to use
- Use when a React 19+ product (dashboard, SaaS, internal tool, design-system build) needs one cohesive, accessible component system instead of assembling primitives. Theme it to the client brand (colour, type, spacing, motion tokens) rather than shipping a default Meta look.
- Workflow: check React version first (hard peer requirement), read current official docs/CLI help for the pinned version, scaffold one real page as a spike, measure bundle/CSS weight and performance, test keyboard/focus/contrast/dark mode/mobile, then decide with Vincent before wider adoption.
- Agent use: prefer official docs/CLI/MCP search-and-get style lookup for exact props/examples over guessing APIs, but only connect MCP/CLI tooling with Vincent's approval and reviewed configuration. Never run an unscoped similarly named package/CLI; verify the @astryxdesign scope on official docs.
- Do not stack Astryx with beUI/shadcn/ui/another full system in one product (see csaba-resources): pick one primary system, borrow only isolated, licence-checked patterns from others.

## Cautions specific to Astryx
- Beta means APIs/import paths can change across 0.x releases and migration codemods may be needed: pin versions, read changelogs, budget upgrade QA; avoid for projects needing a frozen stable API unless Vincent accepts the risk.
- Bundle weight can be heavy for a single component: measure in the real build (tree-shaking/CSS layers) and compare with lighter primitives (ui-component-libraries) for marketing pages.
- React below 19, Vue/Svelte/vanilla stacks: not applicable. Review postinstall scripts and transitive dependencies before installing; approve scripts explicitly.
- Theming/templates are starting points, not client branding: apply Vincent's realistic, world-class, anti-slop standard and real content before delivery.

## Licence and pricing: verify before use
- Verify current licence, pricing, terms, attribution, maintenance and ownership on the official source above before any client or commercial use. Counts, categories and pricing drift; a bookmark or this skill is not proof something is free.
- Install, connect an MCP/CLI, run a registry command or submit anything only with Vincent's approval, from the official source, with a pinned/checked version where code is involved. Review any install script, postinstall, hooks and transitive dependencies first; never run them blind.
- Instructions only: no upstream prompt text, component code, scripts, hooks, binaries, assets, templates or premium/paid content was copied or run for this skill. Write original code/prompts informed by patterns, or use upstream material only under its verified licence with attribution.
- Never use a resource to evade paywalls, rate limits, account limits, review rules or platform terms, and never invent clients, metrics, reviews or results.

## Vincent standard
Realistic, world-class, human touch, sharp crisp text with no glow/blur/shadow on text, simple solid backgrounds, correct icons/mockups, avatar where social, responsive auto-layout with no overflow, every state designed (empty/loading/error/disabled/long content/small screens), keyboard/focus/labels/reduced-motion QA, and check everything very well before delivery or upload. Replies avoid em dashes and go straight to the point.
