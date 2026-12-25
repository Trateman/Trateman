---
name: no-slop-ui
description: 'Operational UI review gate from LeoStehlik/no-slop-ui (no-slop-ui.dev): concrete rules and numeric fallbacks for dashboards, forms and tables, PASS/REVISE checklist.'
---

# No Slop UI

- Adapted for Muse from https://github.com/LeoStehlik/no-slop-ui and https://no-slop-ui.dev (MIT per repo README, checked 2026-12-25). Instructions only, in my own words; no upstream text, scripts, demos or installers copied or run. Verify licence at source before client use.
- Role in Vincent's stack: review gate (step 5) for operational interfaces: dashboards, forms, tables, internal tools. It is a rule set and review surface, not a component library, and it defers to product requirements, accessibility, localisation and the existing design system.
- Activate only when the deliverable is a visible interface or a UI review. Identify the user's main task and the decision the screen supports before changing anything; preserve what already works.

## Method
- Block the tells: glassmorphism/frosted panels, decorative gradients, gradient text and glow, huge rounded cards, hero sections inside internal dashboards, metric grids that fill space, fake charts, filler SaaS copy, bouncy hovers, one-hue purple/blue palettes, pill buttons everywhere.
- Swap, do not just ban: solid background with a 1px border, plain page with content first, only the numbers the user needs, buttons that look like buttons, real data in tables.
- Numeric fallbacks where the product leaves a choice open: sidebar 240-260px fixed with solid background and 1px border; card radius 8-12px max, subtle 1px border, shadow no stronger than a whisper; button radius 6-10px; body text 14-16px; spacing scale 4/8/12/16/24/32px; transitions 100-200ms on opacity or colour only.
- Check states and density: empty, loading, error, long names, huge counts, missing images; compare before/after at the same viewport, data and filters so the gain is visible (for example, how many real rows fit without scrolling).
- Verdict: finish with the checklist result, PASS or REVISE, naming each blocked pattern found and the swap applied. A working product made worse is REVISE even if it looks newer.

## Governance (anti_ai_slop_resources)
1. Client brand / DESIGN.md + accessibility wins over every skill below.
2. ONE primary taste skill only: Impeccable OR Taste OR Hallmark. Never stack all three.
3. UI/UX Pro Max for system, palette and type choices.
4. AffectUI for AI-product patterns only.
5. design-anti-slop / no-slop-ui / no-slop-design as review gates: PASS or REVISE, with fixes ranked by impact.
6. Emil Kowalski skills for motion only.
7. anthropics/skills + agentskills.io / skills.sh for skill format and discovery; aiforui.dev/skills is a catalog only.
- Instructions only: no upstream scripts, hooks, binaries or premium/paid text copied or run. Verify licence at the official source before any client/commercial use.
- Vincent standard: realistic, world-class, human touch, vibrant palette on a simple solid background, sharp crisp text, no overflow, QA at desktop and mobile sizes, no invented clients, metrics, quotes or logos, no em dashes in replies.
