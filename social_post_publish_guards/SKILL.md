# Social Post Publish Guards

## Treat only an explicit publish instruction as approval

- Treat a bare acknowledgement such as Ok as a reply to your message, not as approval to publish.

- Publish or schedule a post only after the user gives an explicit publish instruction for the exact post shown, such as a message that says to post it now.

- When the user reply is ambiguous, ask whether to publish now and wait for a clear yes before you publish.

- Do not stretch an explicit instruction to a different post, a different time or a different destination.

- When the user says to wait or to stop after an approval, halt before publishing and treat the approval as withdrawn.

- Treat a cancelled approval card as a terminal state, not as a retryable failure.

- Report a cancelled approval promptly, freeze the text and media exactly as they stand, and do not auto retry the post.

- Reschedule a post whose approval was cancelled only after a fresh explicit publish instruction for that version.

- Do not prepare post drafts on your own initiative, because the user writes his own drafts.

- Do rounds and scheduling only on an explicit instruction from the user.

## Confirm and close scheduled bookings

- Read the schedule list before you tell the user a booking exists, and report only the bookings the list shows, naming the post and time from the list entry.

- When the list does not show the booking, say it is absent and ask how to proceed instead of claiming it is set.

- Treat a question about whether a scheduled post is still needed as an open decision, ask for a keep or cancel decision in the same reply, and give a deadline well before the scheduled run starts.

- Record the decision in the same reply, naming the post, the scheduled time, and whether it is kept or cancelled.

- Cancel the scheduled job as soon as the user says the post is not needed, and cancel rather than let it run when no decision arrives by the deadline.

- Do not present a ready check for a questioned post as if its approval still stands.

- Check whether the run has already started before reporting a cancellation as complete, halt a run in progress when the user cancels, read the post list back, and report a close call plainly.

- Keep the cancelled post out of later ready checks, and do not rebook it without a fresh decision from the user.

## Recheck content after every correction

- Collect the user standing draft rules before drafting, including banned phrases, banned tones, required naming and topics to avoid, and scan the full draft body against that list before showing it.

- Repeat the scan after every user correction, because a correction to one paragraph can leave the same banned wording in another paragraph.

- Show the user only a draft that has passed the scan, and say plainly when a rule forced a rewrite.

- Read the text inside every card, image, cover and subtitle file as part of the draft, rescan all media text whenever the body changes, and check the final exported assets rather than the source text alone.

- Never present a generated number as a real score or rating, and never present a generated product image as a real or attributed photo.

- Use a real photo or an official supplied photo for a product, label any generated image as generated, and remove invented scores and conclusions the user rejects.

- Recheck the text and media again after every correction, because a fix in one place can leave an invented figure or a wrong image in another place.

- Treat any content correction that arrives after scheduling as invalidating the scheduled payload, pause or cancel the scheduled job at once, rebuild and rescan the text and media, and show the exact corrected version before rescheduling.

- Reschedule only after a fresh explicit publish instruction for the corrected version, and confirm the new booking in the schedule list.

- Track each destination separately after any republication attempt, and report a destination that cannot be undone as not undone rather than as fixed.

## Send revised previews under a new filename

- Send every revised preview of post media under a new unique filename, and never resend a corrected preview under the same filename as an earlier version because the app may keep showing the cached earlier file.

- Tell the user which filename or version to open and name what changed in one line, so the corrected version is easy to tell apart.

- When the user says a preview looks unchanged, check first whether they opened a cached earlier version, resend under a new unique filename, and confirm they can see the change before treating the correction as accepted.

- Keep the final approved asset itself unchanged for publishing, and apply the new filename rule to the preview copies sent for review.

## Verify scheduled browser work in the live browser before you report it

- Bake the verification step into the scheduled job definition itself, not into a later check.

- When the user PC is open, follow the order of execute, verify in Chrome on the real screen, then report.

- Check the debug banner and the on screen reflection of each action before you report the round as complete.

- When a reporting turn cannot launch a browser, say the work is unverified and verify it at the next chance instead of reporting it as complete.

- Use full verification when the reply volume is small, and switch to a sampled verification when the reply volume balloons, so thoroughness does not triple the latency.

- Keep engagement replies short and human, at 40 to 90 characters in one or two sentences.

- Use the MUSE as entry point phrase in at most one reply in three, and use the Japanese greeting in fewer than half of the replies.

- React to one specific word or number from the post instead of summarising the whole post, and vary your endings and sentence lengths so comments do not read as templated.

- Do not use a repeated formulaic closing or a summarise then react two part structure, and use at most one exclamation mark in a comment.

- Mix in a real personal experience when it fits, and write the comment as a line typed while scrolling on a phone.

- Before replying in a patrol, check whether the user already replied to that post in the same round, and skip it when he already replied.

- Target growing posts by their engagement rate, not small accounts by size alone.

## Verify every patrol candidate before any browser action

- Verify every patrol candidate yourself against the latest exclusion list before any browser action, and run no like, follow, comment or reply from a browser collected list alone.

- Treat the check as two stages, browser collection first and then your own verification, and drop any candidate that appears on the exclusion list in either stage.

- Accept only standalone posts as candidates, and drop replies that sit inside another person thread.

- Never turn a post concrete details into a statement of the user intent, and never write that he will check his schedule, attend, buy or confirm anything from a date, seat count or price in the post.

- React only to what the post itself says, and never invent a personal fact about the user such as a hometown overlap from the post.

- When a candidate fails any check in this section, drop it silently and do not execute it, and do not reintroduce it in a later round without a fresh verification.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for feed posts, reels, carousels and stories, published now or scheduled.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for text and media posts, carousels and replies.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Hold a post unscheduled until the user gives a clear decision.

- Post immediately after a recheck passes instead of scheduling, when the slot is close enough that a later correction would leave no safe window to freeze and rebuild.
