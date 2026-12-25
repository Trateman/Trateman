---
name: anthropics-skills
description: 'Agent Skills format and discovery from anthropics/skills, agentskills.io and skills.sh: SKILL.md structure, reference skills, and safe install checks. Format/discovery only, not a design taste.'
---

# Anthropics Skills

- Adapted for Muse from https://github.com/anthropics/skills, https://agentskills.io and https://skills.sh (checked 2026-12-25). Instructions only; no upstream skill text, scripts, templates or document-skill code copied or run.
- Licence caution: the repo has no single licence. Most example skills are Apache-2.0, while the document skills (docx, pdf, pptx, xlsx) are source-available reference material, not open source. Verify the licence inside each skill folder at source before any client/commercial use or redistribution.
- Role in Vincent's stack: step 7, format and discovery only. It never overrides brand, accessibility or the chosen primary taste skill.

## Method
- Format: a skill is a folder with a SKILL.md: YAML frontmatter (name, description that says when to use it) followed by Markdown instructions, optionally with reference files loaded only when needed. Keep the description trigger-focused, keep the body lean, push depth into references.
- Reference set worth studying as examples (not copied): skill-creator for authoring/improving skills, frontend-design for a short design brief, brand-guidelines, theme-factory, canvas-design, webapp-testing, mcp-builder, doc-coauthoring, and the document skills as source-available references only.
- Discovery: agentskills.io is the open Agent Skills standard/spec; skills.sh is a cross-agent catalog/install route (npx skills add owner/repo). A catalog listing is not a safety or licence endorsement.
- Safe install check before adopting any third-party skill: read the SKILL.md and every bundled script first, check licence, maintenance, network calls, credential access and install-time behaviour, pin a version/commit, and get Vincent's approval. Never run install scripts, hooks or binaries blindly, and never paste tokens into chat.
- When authoring Vincent's own skills, mirror the format: one job per skill, explicit boundaries and hand-offs, governance order stated, no premium or third-party text reproduced.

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
