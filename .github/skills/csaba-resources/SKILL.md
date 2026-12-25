---
name: csaba-resources
description: "Governance index for Csaba resources installed 2026-12-25: VibePrompt, Gemini DemoLab, Astryx, beUI (Pro excluded) and Front Atlas. Use to choose one primary component system, order research/design/motion work, and enforce licence, anti-slop and no-copy rules across overlapping libraries."
---

# Csaba Resources

- Source: Csaba resources supplied 2026-12-25, installed as adapted instructions-only skills. This governance/index skill exists because four of the five resources overlap on UI components/sections and would otherwise be stacked inconsistently; it sets selection order and boundaries. It adds no new upstream content.
- Resources indexed (5): vibeprompt-components (vibeprompts.dev, 286 prompts/components, 15 categories), gemini-demolab-skills (google-gemini/demolab, 4 skills: deep-research, gemini-frontend-design, nano-banana-parallax, research-visuals), astryx-design-system (astryx.atmeta.com, meta/astryx, React 19+, 150+ components, beta), beui-components (beui.dev, starc007/ui-components, 247 React + 100 React Native, MIT free library, Pro paid excluded/reference only), front-atlas-components (frontatlas.com, Keiichi4414/frontatlas-data, 1500+ entries, larger live snapshot).
- Duplicates checked 2026-12-25: none of these names existed in Muse custom skills or the Copilot pack; existing frontend-design is cross-referenced by gemini-demolab-skills, not duplicated. Related existing skills: ui-component-libraries, shadcn-ui, design-systems-templates, motion/emilkowalski-skills, anti-ai-slop-resources, design-resource-sites, motion-animation-repos.

## Governance order (apply in this sequence)
1. Brief and brand first: client brand/DESIGN.md, accessibility (web-accessibility), real content/data. No library choice before the job is clear.
2. Research where claims matter: gemini-demolab-skills deep-research for cited evidence, research-visuals only after verification. Front Atlas for live-library discovery/due diligence.
3. ONE primary taste skill: Impeccable OR Taste OR Hallmark (anti-ai-slop-resources), plus frontend-design method. Never stack competing taste directions.
4. ONE primary component system per product: Astryx for cohesive React 19+ product UI (accept beta/bundle trade-offs), OR shadcn/ui + ui-component-libraries primitives, OR beUI-led motion components in a Tailwind/RN project. Borrow isolated licence-checked patterns from the others; do not ship two systems' buttons/inputs/dialogs side by side.
5. Section ideation: VibePrompt categories for layout patterns, rewritten as original briefs/code. Front Atlas to find a maintained primitive when hand-rolling would risk accessibility.
6. Motion last and sparingly: beUI/DemoLab parallax only where it clarifies or tells the story, Emil principles, reduced-motion fallback, performance budget on low-end devices.
7. Review gates before delivery: design-anti-slop / no-slop-ui PASS/REVISE, accessibility, responsive overflow, licence/pricing verification per item, screenshot/preview QA.

## Selection quick guide
- Need a full React 19 product system with theming/templates: Astryx.
- Need animated React/RN components, charts, AI chat, micro-interactions: beUI free library.
- Need a landing/auth/pricing/FAQ section pattern fast: VibePrompt inspiration, original build.
- Need to find/check whether a front-end library is alive and licence-fit: Front Atlas, then verify at source.
- Need cited research, report visuals, brief-tailored frontend direction or parallax storytelling: Gemini DemoLab adapted methods.

## Boundaries
- beUI Pro and any premium/paid material in any resource: reference only, excluded, never copied/reconstructed/installed without Vincent's verified licence and approval.
- No upstream prompts, component code, scripts, hooks, binaries, templates, datasets or install commands were copied or run for these skills. MCP/CLI/registry connections and project installs need Vincent's approval, official source, pinned/checked version and script/dependency review.
- Verify licence, pricing, terms, maintenance, version compatibility (React 19 for Astryx, Tailwind/RN/Expo for beUI, API quota/cost for DemoLab image work) on official sources before client/commercial use; counts drift.

## Licence and pricing: verify before use
- Verify current licence, pricing, terms, attribution, maintenance and ownership on the official source above before any client or commercial use. Counts, categories and pricing drift; a bookmark or this skill is not proof something is free.
- Install, connect an MCP/CLI, run a registry command or submit anything only with Vincent's approval, from the official source, with a pinned/checked version where code is involved. Review any install script, postinstall, hooks and transitive dependencies first; never run them blind.
- Instructions only: no upstream prompt text, component code, scripts, hooks, binaries, assets, templates or premium/paid content was copied or run for this skill. Write original code/prompts informed by patterns, or use upstream material only under its verified licence with attribution.
- Never use a resource to evade paywalls, rate limits, account limits, review rules or platform terms, and never invent clients, metrics, reviews or results.

## Vincent standard
Realistic, world-class, human touch, sharp crisp text with no glow/blur/shadow on text, simple solid backgrounds, correct icons/mockups, avatar where social, responsive auto-layout with no overflow, every state designed (empty/loading/error/disabled/long content/small screens), keyboard/focus/labels/reduced-motion QA, and check everything very well before delivery or upload. Replies avoid em dashes and go straight to the point.
