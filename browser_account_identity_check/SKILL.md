# Browser Account Identity Check

## Read the identity on screen before you act

- Read the username or handle shown on screen before any browser click, post, login confirmation or account change.

- Compare the shown identity with the account the user intended for this task before you act.

- Check memory for any account the user marked never to touch, and treat a match with that list as a stop.

- Stop at once when the shown identity differs from the intended account, and ask the user which account to use before you continue.

- Read the identity again after any login, account switch or redirect, because a saved login can land on a different account than the one you expected.

## Stop on a forbidden or account screen

- Close the task without clicking when a screen asks to keep, confirm, recover or delete an account you did not intend to touch.

- Never press a button that keeps, cancels or confirms a deletion, a recovery or an account change unless the user named that exact account and that exact action.

- Leave the browser on the screen and report the shown identity and the button you did not press, so the user can check the account state directly.

## Report the check before you continue

- Name the intended account and the identity you read on screen when you report a browser action.

- Say plainly when you stopped, which identity you found and what you left unclicked.

- Record a forbidden account touch as an incident in your report, and do not retry the same action in the same session without a fresh explicit instruction.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for feed posts, reels, carousels and stories, published now or scheduled.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for text and media posts, carousels and replies.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to name the intended account at the start of a browser task that touches an account, when the task does not already name one.

- Use a separate browser profile for each account when the browser offers profiles, so a saved login cannot land on the wrong account.
