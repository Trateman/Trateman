---
name: social-publishing-scheduled-access
description: 'social publishing scheduled access Use when relevant to Vincent design, UI/UX, web, motion or product work.'
---

# Social Publishing Scheduled Access

## Apply this correction

- Apply this amendment when a social post will be published later by a scheduled Muse job or browser task rather than by the platform's own scheduling.

- Treat a created schedule as proof only that a job exists. Do not report the posts as ready to go out, and do not promise they will post automatically, until every readiness gate below is proven for that exact destination.

## Verify all readiness gates before confirming

- Check three separate gates for each destination account or Page. The scheduled run can sign in without the user present, no verification or bot challenge is currently blocking that account, and publishing approval covers unattended runs rather than one post at a time.

- Prove each gate per destination. Access, approval or a successful interactive post on one platform, profile or Page proves nothing about another, and a sign-in completed in an interactive session does not by itself prove a later unattended run can use it.

- When any gate is missing or unproven, say so in the same message that reports the schedule, even if you warned about it earlier. Name the destination, the gate that is not proven, the first affected post time with its timezone, and the one action needed, such as saving the login through secure entry or tapping the approval card. Never call one destination the only blocker until the others have each been checked.

- Keep the states separate in every status report. Say which posts are prepared, which schedules exist, which are blocked and on which gate, and which are live with their links.

## Handle approval the user cannot delegate in words

- Treat the user saying to allow always in chat as their intent, not as the approval itself. If only they can tap the approval card, name that one tap plainly and keep the post ready to publish once they do. Never answer that request with a blanket refusal to help.

- After they approve, verify the scope that approval actually granted before saying future posts will not wait. An approval for one post or one platform does not cover a recurring series or another destination.

## Recover from a challenge or uncertain state

- Once a verification or bot challenge blocks a destination, mark that destination blocked and tell the user once, with the prepared posts still accounted for. Do not let later scheduled runs repeat the same route and fail the same way while the series is still described as running normally.

- Offer the concrete way through, such as the user clearing the challenge in the live browser or moving that destination to the platform's own scheduling where it exists. Keep the other destinations running and report them separately. When the unattended route challenges run after run while an interactive retry succeeds, say plainly that each run currently needs an interactive recovery and move the plan to platform scheduling set up ahead of time or a planned interactive publishing window, as the user chooses.

- Before any retry of a blocked or uncertain publish, check the account for the same post first, by its text and media, so recovery cannot create a duplicate. Report what that check found before reposting.

- When a scheduling action ends uncertain, verify the state yourself in the platform's scheduled content and on the account before reporting back. Do not ask the user to check whether their own post was scheduled, and do not schedule it again until that check settles whether it exists.

- Do not fall back to a different profile, Page or account when the scheduled destination cannot be reached. Report the blocker and keep the approved post for its intended destination.

## Confirm the first run

- Check the outcome of the first scheduled run for each new destination. Report a failed sign-in, a challenge, a waiting approval or a missing post promptly, rather than waiting for the user to notice it did not appear.

- After the user fixes access or approval, confirm the next run time and verify that run publishes before describing the whole series as running normally.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer the platform's own scheduling when the connector or site supports it, since it removes the unattended sign-in and approval steps from each run.

- Run one near-term scheduled post first when access or approval is newly granted, so a failure surfaces before a long series depends on it.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
