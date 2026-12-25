---
name: figma-mcp-server-guide
description: 'Figma MCP server guide for Vincent: write-to-canvas, design context, variables, Code Connect, prompting rules, file structure for better code, rate limits and workflow skills. Reference only, no licence to copy. Use when relevant to Vincent design, UI/UX, web, motion or product work.'
---

# Figma MCP Server Guide

- Source: https://github.com/figma/mcp-server-guide (checked 2026-12-23, commit e72fb1f, 2,653 stars).
- Licence: NO open licence file; use governed by Figma Developer Terms, skills are Beta. Reference/workflow only: do not copy guide/skill text, plugin configs or icons into skills, Figma or Lovable. Safety: no install commands/scripts run; Vincent already has Figma MCP connected in Muse.
- Server: https://mcp.figma.com/mcp (Streamable HTTP) for VS Code, Cursor, Claude Code, Gemini CLI and other clients; plugin bundles MCP config + agent skills.

## Capabilities
- Write to canvas (remote, beta): create/modify native frames, components, variables, auto layout using design system as source of truth; eventually usage-based paid.
- Generate placeholder images via generate_image (disclose AI credits) or upload_assets from another provider with permission.
- Generate code from frames, extract design context (variables/components/layout), Code Connect reuse, capture web pages into Figma (rolling out).
- Standalone workflow skills in repo: video-interaction-mapper (UI recordings to annotated Figma storyboards), generate-project-plan (PRD to FigJam plan board).

## Best practices to apply
- Structure files for code: components for anything reused, variables for spacing/colour/radius/type, semantic layer names (CardContainer not Group 5), auto layout for responsive intent, annotations/dev resources for behaviour.
- Prompt like a teammate brief: framework/styling system, file structure, exact paths, add-vs-modify, layout system, what not to hardcode. Link exact frame/layer; client extracts node-id.
- Trigger tools explicitly: get_design_context first (React+Tailwind structured), get_variable_defs for tokens, get_metadata then re-fetch nodes when response too large, break large selections into components.
- Custom project rules: layout primitives, naming, asset handling, reuse components, no hardcoded values where tokens exist.
- Rate limits: Starter/View/Collab up to 6 read calls/month; Dev/Full seat on Professional/Org/Enterprise per-minute Tier 1 REST limits; write tools exempt. Reuse context/screenshots, do not re-request.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
