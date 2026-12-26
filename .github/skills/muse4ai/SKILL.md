---
name: muse4ai
description: "Muse4AI (Windows bridge reference): Windows-only bridge method to call Muse from other tools on a Windows machine where Muse is signed in. Use when: Vincent is on a Windows PC with Muse signed in and wants local tools or scripts to invoke Muse. Instructions only, no upstream code run."
---

# Muse4AI (Windows bridge reference)

- Stage 3 hands item from Vincent's 2026-12-26 X list. Windows-only bridge method to call Muse from other tools on a Windows machine where Muse is signed in.

## When to use
Vincent is on a Windows PC with Muse signed in and wants local tools or scripts to invoke Muse.

## Workflow
1. Confirm the machine is Windows and Muse is signed in there; this does not apply to Vincent's Android phone or this Linux workspace.
2. Review exactly what the bridge exposes (local port, auth, who can call it) before enabling anything.
3. Keep the bridge local-only, never exposed to the public internet, and disable it when not in use.
4. Test with a harmless prompt and verify logs show only intended calls.

## Inputs
Windows PC with Muse signed in, calling tool.

## Outputs
Local bridge setup notes and verified test call.

## Limits
Windows 10/11 tested, Linux/macOS experimental; unsigned installer; uses signed-in Muse session; agent access via 6-digit code or self-created API key; not affiliated with Meta. Needs Muse signed in on that machine. Not usable from phone or cloud workspace.

## Safety
Never expose the bridge publicly or share its endpoint/credentials. Any local automation acting as Vincent needs explicit approval and stop conditions.

## Licence and source
- Source: https://github.com/andrew-babo/muse4ai (MIT, verified 2026-12-26). Installed 2026-12-26 from Vincent's X post list (iskunzhenbai) as an adapted instructions-only skill. No upstream scripts, hooks, binaries, ZIPs, cookies or code were copied or run; no API keys, accounts or purchases. Verify current licence, pricing and terms at source before client or commercial use; write original material informed by patterns.

## Vincent standard
Realistic, world-class, human touch, sharp crisp text with no glow/blur/shadow on text, simple solid backgrounds, correct icons/mockups, avatar where social, responsive layout with no overflow, check everything very well before delivery or upload. Replies avoid em dashes and go straight to the point. Nothing bought, no scripts run, approvals respected.
