---
name: web-accessibility
description: 'web accessibility Use when relevant to Vincent design, UI/UX, web, motion or product work.'
---

# Web Accessibility

- Adapted for Muse from https://github.com/magnus919/agent-skills (web-accessibility, MIT). Credit the source when sharing this method. Do not run install scripts from the source repo.

## Method

- Define the task, users, input methods and failure recovery before implementation. Accessibility means successful task completion, not a tool score.

- Choose native HTML first. Use ARIA only when native semantics do not provide the needed behaviour, and give every interactive element an accessible name.

- Specify keyboard behaviour, focus entry and return, visible focus, pointer alternatives and error feedback for dialogs, menus and forms.

- Use real labels instead of placeholder-only fields. Set correct input types and autocomplete, preserve entered data on error, and explain how to fix each error.

- Check contrast, target size, zoom, reduced motion and responsive input. Distinguish WCAG requirements from product preferences.

- Verify with keyboard testing and automated checks where available. Do not claim WCAG conformance from an automated scan alone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
