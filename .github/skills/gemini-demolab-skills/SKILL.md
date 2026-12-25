---
name: gemini-demolab-skills
description: "google-gemini/demolab agent skills index: deep-research, gemini-frontend-design, nano-banana-parallax and research-visuals. Use for cited multi-track research, brief-tailored frontend design, scroll parallax storytelling and evidence-based report visuals, adapted instructions-only with no upstream scripts run."
---

# Gemini DemoLab Skills

- Source: https://github.com/google-gemini/demolab (google-gemini/demolab). Installed 2026-12-25 from Csaba resources as an adapted instructions-only index. Not an officially supported Google product, per the repo disclaimer; verify current status on the repo.
- Purpose: creative, frontend and experimental agent skills from the Gemini team for designing/building standout apps, web interfaces, interactive demos and research reports.
- Scale: 4 skills in the repo skills/ folder, installed individually upstream (no single all-four install). Licence reported Apache-2.0; verify LICENSE on the repo before reuse and keep attribution/NOTICE if any upstream text is ever used under that licence. This skill copies none of it.

## The 4 skills (adapted method, original wording)
### 1. deep-research
- Purpose: deep multi-agent research on complex topics: parallel independent search tracks, primary-source verification, synthesised cited report.
- When/how: use for PhD/programme checks, market/competitor research, technical due diligence and any claim Vincent will act on. Split into independent questions, search each, prefer official/primary sources, cross-check dates/numbers, cite every load-bearing fact, state gaps and conflicts plainly. If subagents are unavailable, run the tracks sequentially. Match Vincent's language and keep the report decision-ready, not a link dump.
- Caution: vendor benchmark claims about research quality are vendor data; judge by citations and primary sources, not scores. Never fabricate sources, quotes or statistics.

### 2. gemini-frontend-design
- Purpose: design/build polished websites and web apps tailored to the brief: opening screen format, layout, colour, typography, custom imagery, copy and motion, for new builds and redesigns.
- When/how: use alongside, not instead of, Vincent's existing frontend-design skill and ONE primary taste skill. Ground in subject/audience, plan tokens first, open with the most characteristic element, spend boldness in one place, QA mobile/focus/reduced-motion/contrast, critique a screenshot/preview before presenting.
- Caution: overlap with frontend-design is intentional cross-reference, not duplication: do not stack competing design directions; csaba-resources sets the order. Tuned for Gemini models upstream, so adapt the method to the model/tool actually in use.

### 3. nano-banana-parallax
- Purpose: scroll-driven multi-plane 2.5D parallax storytelling sites using Gemini Nano Banana image generation with native transparency, an image-processing pipeline and pixel-contrast QA upstream.
- When/how: use only when the brief truly needs layered parallax storytelling (product launch, portfolio hero, editorial story) and Vincent approves image-generation cost/quota. Plan planes/depth, keep text in real HTML (never baked into images), provide reduced-motion and mobile fallbacks, check contrast of text over every plane, and budget performance (image weight, lazy loading).
- Caution: upstream workflow needs Node.js, image tooling, browser QA and a Gemini/Google API key with quota/cost. None of its scripts were copied or run here; do not run upstream scripts or enter API keys without Vincent's approval and a reviewed, pinned setup. Keep keys out of chat and repos. Generated imagery must be labelled/checked for accuracy, rights and brand fit; never present generated scenes as real client photography.

### 4. research-visuals
- Purpose: companion to deep-research: turn verified evidence into subtractive charts, diagrams, cutaways, editorial/science illustrations and maps, keeping tables native.
- When/how: use after evidence is verified, never before. Route by risk: exact numbers in native tables/charts (HTML/SVG) so values cannot corrupt; illustration only where approximation is honest. Label sources, units, dates and uncertainty on the visual; keep Vincent's sharp-text standard and alt text.
- Caution: upstream helper calls Gemini image APIs (key/quota/cost, approval needed, not run here). AI-generated charts/maps can invent numbers, borders and labels: verify every value/label against the cited source before delivery, especially for academic/report work.

## Cautions specific to DemoLab
- Do not run upstream install commands, plugins, scripts or hooks (skills CLI, ctx7, Codex/Antigravity plugin, Node/Python helpers) without Vincent's approval and a security/licence review; this index is the adapted equivalent.
- API keys, quotas and model availability change: verify current Gemini model names, pricing and terms on official Google pages before promising a workflow or cost.

## Licence and pricing: verify before use
- Verify current licence, pricing, terms, attribution, maintenance and ownership on the official source above before any client or commercial use. Counts, categories and pricing drift; a bookmark or this skill is not proof something is free.
- Install, connect an MCP/CLI, run a registry command or submit anything only with Vincent's approval, from the official source, with a pinned/checked version where code is involved. Review any install script, postinstall, hooks and transitive dependencies first; never run them blind.
- Instructions only: no upstream prompt text, component code, scripts, hooks, binaries, assets, templates or premium/paid content was copied or run for this skill. Write original code/prompts informed by patterns, or use upstream material only under its verified licence with attribution.
- Never use a resource to evade paywalls, rate limits, account limits, review rules or platform terms, and never invent clients, metrics, reviews or results.

## Vincent standard
Realistic, world-class, human touch, sharp crisp text with no glow/blur/shadow on text, simple solid backgrounds, correct icons/mockups, avatar where social, responsive auto-layout with no overflow, every state designed (empty/loading/error/disabled/long content/small screens), keyboard/focus/labels/reduced-motion QA, and check everything very well before delivery or upload. Replies avoid em dashes and go straight to the point.
