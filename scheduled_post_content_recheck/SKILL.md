# Scheduled Post Content Recheck

## Scan the draft against standing rules

- Collect the user's standing draft rules for posts before drafting, from the current conversation and from memory, including banned phrases, banned tones, required naming and topics to avoid.

- Scan the full draft body against that rule list before showing it to the user, and remove every hit instead of leaving it for the user to catch.

- Repeat the scan after every user correction, because a correction to one paragraph can leave the same banned wording in another paragraph.

- Show the user only a draft that has passed the scan, and say plainly when a rule forced a rewrite.

## Recheck the media text after every edit

- Read the text inside every card, image, cover and subtitle file as part of the draft, not as decoration separate from the body.

- Rescan all media text whenever the body changes, and rebuild any asset that still carries a line the edit removed from the body.

- Check the final exported assets rather than the source text alone, and do not schedule until the exported files pass.

- Send each rebuilt preview under a new unique filename so the user reviews the corrected asset.

## Freeze a scheduled post when a correction arrives

- Treat any content correction that arrives after scheduling as invalidating the scheduled payload, even when the user still wants the post to go out.

- Cancel or pause the scheduled job at once when such a correction arrives, and do not let the earlier version fire while the correction is being applied.

- Rebuild the text and media, rerun both scans, and show the exact corrected version to the user before rescheduling.

- Reschedule only after the user gives a fresh explicit publish instruction for the corrected version, and confirm the new booking in the schedule list.

- Track each destination separately after any republication attempt, and report a destination that cannot be undone as not undone rather than as fixed.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for feed posts, reels, carousels and stories, published now or scheduled.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for text and media posts, carousels and replies.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Post immediately after the recheck passes instead of scheduling, when the slot is close enough that a later correction would leave no safe window to freeze and rebuild.

- Keep the rule list short and current by retiring a banned phrase rule when the user lifts it, rather than scanning against stale rules.
