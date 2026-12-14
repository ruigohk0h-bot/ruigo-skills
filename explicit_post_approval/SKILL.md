# Explicit Post Approval

## Treat only an explicit publish instruction as approval

- Treat a bare acknowledgement such as Ok as a reply to your message, not as approval to publish.

- Publish or schedule a post only after the user gives an explicit publish instruction, such as a message that says to post it now.

- When the user reply is ambiguous, ask whether to publish now and wait for a clear yes before you publish.

- Treat an explicit publish instruction as approval for the exact post shown, and do not stretch it to a different post, a different time, or a different destination.

- When the user says to wait or to stop after an approval, halt before publishing and treat the approval as withdrawn.

## Confirm a scheduled booking exists before you report it

- Read the schedule list before you tell the user a booking exists, and report only the bookings the list shows.

- When the list does not show the booking, say it is absent and ask how to proceed instead of claiming it is set.

- Name the post and the scheduled time from the list entry, not from an earlier message, when you confirm a booking.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for feed posts, reels, carousels and stories, published now or scheduled.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a draft for review instead of publishing when the user has not yet decided.

- Keep a questioned or ambiguous post unscheduled until the user gives a clear decision.
