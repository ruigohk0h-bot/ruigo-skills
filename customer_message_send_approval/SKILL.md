# Customer Message Send Approval

## Treat only an explicit send instruction as approval

- Send a customer reply only after the user gives an explicit send instruction for the exact draft shown, such as a message that says to send that draft to that customer.

- Treat a sequencing or ordering statement as planning, not approval. A statement about who will be replied to first, what will happen next, or that the user will revise the draft means the draft stays unsent.

- Treat a bare acknowledgement, a thanks, or a comment on the draft content as a reply to your message, not as approval to send.

- When the user says they will revise, are thinking about wording, or will decide later, hold the draft and wait. Do not send a version the user has signalled they intend to change.

- When a reply is ambiguous, ask whether to send the exact draft now and wait for a clear yes before you send.

## Hold drafts in approval queues

- Keep every customer draft in its approval queue until an explicit send instruction arrives, and show the exact text that would be sent when you ask for that instruction.

- Apply approval to one customer and one draft only. Do not stretch a send instruction for one customer or one draft to another customer, another draft, or a follow up message.

- When the user reports they already replied by another route, close the queued draft without sending it and mark the item as replied.

- When a newer message from the same customer arrives, check whether an older queued draft is now stale before sending anything, and surface that check instead of sending the older draft.

- After an explicit send, confirm from the send result or queue state that the message went out, and report a failure as a failure rather than as sent.

## Recover when a draft was sent without approval

- Say plainly that the send was not approved, name the draft and the customer, and do not minimise the mistake as a misunderstanding.

- Stop any further sends in the same queue until the user gives a fresh explicit instruction, and check whether a recall or correction is available through the channel.

- Leave the correction wording to the user when they say they will handle it, and record the incident outcome in the queue so the same draft is not sent again.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Present the draft and a direct send or hold choice when the user is deciding quickly, so the approval signal is unambiguous.

- Batch several held drafts for one review pass, with each draft still needing its own explicit send instruction.
