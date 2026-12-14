# Questioned Scheduled Posts

## Close a questioned booking promptly

- Treat a question about whether a scheduled post is still needed as a decision that is now open, not as a comment to leave for later.

- Ask for a keep or cancel decision in the same reply, and give a clear deadline well before the scheduled run starts.

- Cancel the scheduled job as soon as the user says the post is not needed, and do not wait for the slot to force the decision.

- Record the decision in the same reply, naming the post, the scheduled time, and whether it is kept or cancelled.

- When no decision arrives by the deadline, cancel the booking rather than letting it run on an approval the user has questioned.

- Do not present a ready check for a questioned post as if its approval still stands.

## Stop a run that already started

- Check whether the scheduled run has already started before reporting that a cancellation is complete.

- Halt the run in progress when the user cancels after it has started, and do not let its approval step complete.

- Read the post list back after the halt, and confirm the questioned post is absent before reporting success.

- Report the close call plainly when cancellation arrived after the run started, naming how close it came to publication.

- Keep the cancelled post out of later ready checks, and do not rebook it without a fresh decision from the user.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for feed posts, reels, carousels and stories, published now or scheduled.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prune an overlapping post instead of filling its slot with a thinner version of material already published.
