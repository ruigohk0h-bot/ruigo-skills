# Canonical FAQ Source First

## Find the canonical source before drafting

- Ask where the business already publishes its answers before you write any FAQ rule, and look for an official FAQ page, help page, price list or approved document for that business.

- Read the whole canonical source before drafting, including the questions you think you already know the answer to.

- Treat your own memory of the business, earlier chat summaries and plausible industry practice as untrusted until the canonical source confirms them.

- Stop and tell the user when no canonical source exists, and draft only from facts the user confirms in that conversation.

## Build each rule from the source

- Write one auto-reply rule per source question, and keep the source wording for amounts, quantities, periods, materials and eligibility unless the user approves a change.

- Record which source question each rule came from, so a later check can trace every customer answer back to its source.

- Flag every place where a draft you already made differs from the source, and show the user the differences before anything goes live.

- Drop any rule the source does not support instead of filling the gap with a reasonable sounding answer.

## Route what the source does not cover

- Send complaints, cancellations, damage or repair requests and other case specific requests to the user's approval queue rather than answering them from the FAQ rules.

- Send questions the source does not answer to the approval queue with a draft, and never let the auto-reply invent an answer for them.

- Keep the scope to the exact account or business the user named, and do not copy rules onto a sibling account or brand without a fresh source check.

## Verify before anything goes live

- Compare the finished rule set against the canonical source one question at a time, and count the rules so the user can see the coverage matches the source.

- Test the deployed rules with harmless sample questions and confirm the answers match the source before reporting the system as live.

- Report any question the source and the live rules still disagree on, and leave that rule off until the user decides.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Re-read the canonical source whenever the business changes its page, prices or terms, and rebuild the affected rules from the new text rather than patching them from memory.

- Ask the user to name the canonical source at the start of any new customer reply project, which removes the search step when they already know it.
