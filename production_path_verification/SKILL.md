# Production Path Verification

## Verify on the production path, not a stand in

- Run the final check in the same environment, account and data path the user will actually use, and name that path in your report.

- Treat a pass in a test, preview or verification environment as untested for production until the production path itself returns the expected result.

- Load real production data through the production route and confirm the counts and records the user will see, rather than confirming only that code runs or an endpoint answers.

- When production access, a key or a handoff step is missing, say the work is built but not verified live, name the missing step, and do not report the feature as working.

## Verify draft claims against the live product

- Open the live app or site itself and check every feature, number and screen a draft claims, rather than drafting from its top description or its marketing screenshots alone.

- Confirm each claimed mode, price, count and comparison figure against the live screens, and unify conflicting figures to the value the live screens show.

- Name the live screens you checked in your report, so the user can tell a checked claim from a copied one.

- When the user asks whether you actually looked, recheck the live product first and admit plainly any claim that came from copy alone.

- Rebuild the draft from the live check before showing it again, and do not keep a figure the live product contradicts.

## Check the surfaces the user will touch

- Open the finished space or page as the user will open it and press every control you added, checking that no banner, overlay or fixed element blocks a button.

- Test the input types the user actually sends, including non image files such as PDFs, and confirm the full read path works for each type rather than only for the type used in testing.

- Test downloads and exports inside the app or browser the user uses, and provide a route that works there when the in app browser blocks a direct download.

- Trigger any scheduled or automatic step once through its real schedule or fetch route and read back the stored result, rather than assuming a manual run proves the automation.

## Report verification honestly

- Split your report into what was checked on the production path, what was checked only in a test environment, and what remains unchecked.

- Show the production evidence behind a works claim, such as the live record count, the returned value or the stored output, so the user can tell it apart from a test result.

- When the user reports the live result differs from your claim, check the production path first, admit the gap between the claimed and actual check plainly, and fix the production handoff rather than only the test setup.

- Re-run the production check after any fix and report the new live evidence before closing the task.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Hand the user one small live check they can repeat themselves, such as a named count or a visible record, when a full production test would take long.

- Stage a rollout so one real record flows through production first, and expand only after that record is visible in the live view.
