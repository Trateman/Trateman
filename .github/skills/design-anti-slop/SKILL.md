---
name: design-anti-slop
description: 'Anti-AI-slop review gate from prathameshagrawal/design-anti-slop: force specificity before generation, then audit visual, structural and conceptual convergence with a PASS/REVISE verdict.'
---

# Design Anti Slop

- Adapted for Muse from https://github.com/prathameshagrawal/design-anti-slop (MIT per repo README, checked 2026-12-25). Instructions only, in my own words; no upstream text, scripts or installers copied or run. Verify licence at source before client use.
- Core idea: AI slop is convergence. Without specific constraints a model samples the average landing page or dashboard. A banlist alone only moves the average; specificity before generation plus an audit after it is what breaks the pattern.
- Role in Vincent's stack: review gate (step 5), not a primary taste skill. It does not own general taste, accessibility or copywriting; hand those to the governing skill and accessibility rules.

## Method
- Pre-generation: before building a landing page, dashboard or app UI with no style brief, pin down four specifics: who it is for and the one job, real material available (photos, screenshots, numbers, quotes), a named reference direction or anti-reference, and one memorable move the page will be known for. Do not invent the material.
- Post-generation audit, three layers, deepest broken layer first:
  - Conceptual: empty aspirational headline, verb slop, no point of view, abstract demo visuals, invented stats, missing functional states (empty, loading, error, permission).
  - Structural: default hero template, three-box feature grid, logo soup, bento grid as filler, KPI card row, generic sidebar menu, sections with no single job.
  - Visual: purple/indigo gradients, gradient headline fills, no type hierarchy, uniform large radius everywhere, unrestyled icon stamps, ubiquitous drop shadows, decorative blobs, glass cards, clay-style illustration.
- Iterative polish: when structure is accepted, deepen with real data and content per asset (inventory, rank, make data-rich, verify). Never pad cosmetically.
- Verdict: end every review with PASS or REVISE. For REVISE, list fixes ranked by impact, not ease, each tied to a named pattern above and a concrete replacement drawn from the brief's specifics.
- Re-audit after fixes at desktop and mobile sizes; a colour swap that leaves structure and concept untouched is still REVISE.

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
