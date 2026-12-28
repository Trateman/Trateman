---
name: open-ui-21ar
description: "Open UI by 21ar: governed index to 2,400+ real-world app interaction recordings and DESIGN.md guides. Use when designing tap, swipe, drag, transition or micro-interaction motion and a real pattern would help. Instructions only, look-only reference, no assets or code copied, no licence listed."
---

# Open UI (21ar/open-ui)

- Source: https://github.com/21ar/open-ui (named by Vincent 2026-12-28)
- What it is: a curated library of 2,400+ real-world UI interactions from 500+ apps, with recordings paired with DESIGN.md guides. Collections reported in its README: Shots 2,177 app interactions, Apps 503, App Sites 99, Motion 199. Counts are the repo's own and may change.
- Governed index only. This skill does not copy the library. No recordings, screenshots, logos, guides, code, scripts, hooks, tools or assets were copied or run.
- Licence caution: no LICENSE file was present in the repo root when checked 2026-12-28, and recordings show other companies' apps. Treat as look-only reference. Do not reuse recordings, brand assets or guide text in client or commercial work without verifying rights first.

## When to use
Designing or building an interaction (tap, swipe, drag, transition, picker, sheet, onboarding, checkout step) and a real-world motion pattern would beat guessing. Especially for mobile app flows, micro-interactions and prototype motion.

## Workflow
1. Name the interaction and its job in one line: trigger, what moves, what stays anchored, how it settles, what the user learns.
2. Pick at most two relevant examples from the source library (its AI.md and guides index are the entry points). Study the pattern, not the brand.
3. Extract principles only: timing, easing feel, gesture distance, state change, feedback, error and cancel paths.
4. Adapt to Vincent's existing components, tokens and brand. Original implementation, original copy and assets.
5. Add reduced-motion and low-end Android fallbacks, keyboard and screen-reader paths, and a static state that still makes sense.
6. Test the second tap, not only the first: back, undo, interrupt mid-animation, slow network, empty and error states.

## Guardrails
- Client brand, DESIGN.md and accessibility outrank any pattern found here.
- One primary taste skill at a time; run anti-slop review before delivery.
- Never clone an app's identity, screens or motion signature. Pattern yes, copy no.
- Do not download or embed the repo's media library (multi-GB) into projects.
- Cite the source pattern used in design notes when a pattern materially shapes a deliverable.
