---
name: no-slop-design
description: 'Research-led anti-slop workflow from agshinrajabov/no-slop-design: brief, real moodboard, design tokens, platform rules, self-score, PASS/REVISE gate.'
---

# No Slop Design

- Adapted for Muse from https://github.com/agshinrajabov/no-slop-design (MIT per repo README, checked 2026-12-25). Instructions only, in my own words; no upstream text, templates, references or Python scripts copied or run. Verify licence at source before client use.
- Core question for every decision: was this chosen, or did it happen? Slop is what appears when a visual decision is not made: default font, default purple, default card.
- Role in Vincent's stack: review gate (step 5), strongest before pixels exist. It supports, and never replaces, the one primary taste skill.

## Method
- No pixels before a brief: audience, one job, real material, constraints, platform, anti-references. If the brief is thin, research first: market, audience, existing design system, 3-5 real references matched to industry and mood.
- Build a real moodboard from those references and extract principles (hierarchy, spacing, colour, type, motion). References set direction; the output must still be original work, never a copy of a reference design, brand or asset.
- Set design tokens before composing: colour, type scale, spacing, radius, shadow, motion. Every visual value in the build should trace to a token; no stray literal colours, sizes or font names.
- Compose around one chosen visual anchor, respect platform rules (web vs iOS vs Android conventions, safe areas, input behaviour), and check accessibility: contrast pairs, focus, labels, reduced motion.
- Self-critique before handover: compare against recent pages so the work does not repeat itself, score honestly, and give a PASS or REVISE verdict with the weakest decisions named and fixed first. Rendered screenshots at real sizes beat claims.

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
