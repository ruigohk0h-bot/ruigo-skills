# Shared Quota Polling Guard

## Map the shared quota before polling

- List every service that shares the account, namespace or plan before you add a new poller, and name which of them are production and customer facing.

- Find the metered operation behind each poll, such as a list, scan or search call, and record its daily or monthly quota from the provider docs with `muse.connector_search` or the provider documentation.

- Calculate the daily call count from the interval before you deploy, multiplying polls per day by metered operations per poll and by every endpoint polled.

- Stop and redesign when the projected count approaches the shared quota, even when the polling script itself uses no model tokens, because platform quota and model cost are separate limits.

## Prefer cheap status checks

- Replace list or scan based polling with a single key status endpoint that returns only whether something changed, and fetch the full queue or log only after the status shows a change.

- Isolate an experimental poller from production by using a separate account, namespace or quota pool where the provider allows it, and say plainly when isolation is not possible.

- Add backoff and a circuit breaker that pauses the poller after repeated server errors instead of retrying on the same interval into an exhausted quota.

- Keep the interval as slow as the task allows, and justify any interval under five minutes against the quota calculation in writing before enabling it.

## Throttle a watch whose queue is not changing

- Track the queue count or status value each wake returns, and when it is unchanged from the previous wake, stretch the next wake to at least ten minutes instead of repeating the base interval.

- Wake immediately only when the status value changes, and never let a queue stuck on an upstream send limit keep a watch waking every minute to reread the same queue and log with list calls.

- Check the handled record for an item before any pickup reply sends, so parallel or retried pickups cannot duplicate a reply already sent.

- Never send a diagnostic or test message to a real production group or customer channel to test a watch, because the test itself consumes the shared send quota and can trigger duplicate work.

## Report separate limits separately

- Name each limit in its own terms when you report a blockage, such as a monthly push message limit that resets on the first of the month and a daily list operation limit that resets each morning, and give the reset time for each.

- Say which limit actually blocked which action, and do not present the two limits as one outage or imply that fixing one clears the other.

- State the current consumption for each limit when the provider exposes it, so the user can see which budget is close to its cap.

## Deploy and recover safely

- Enable a new or faster poller in stages, check the shared quota and the production endpoints after the first stage, and only then raise the frequency.

- Stop the new poller first when a shared production endpoint starts returning server errors, before investigating record level causes, so the experiment cannot keep consuming the shared quota.

- Report an outage caused by quota exhaustion plainly, naming the poller that consumed it, the reset time, what data was still recorded during the outage and what may have been missed.

- Verify recovery after the quota reset by checking the production endpoint and the queue, not only the rebuilt poller.

## Available connectors

- [Cloudflare](/opt/hatch/connectors/cloudflare/CONNECTOR.md) for checking Cloudflare account resources, Worker and KV usage and provider documentation on quotas.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a provider webhook or push event over polling whenever the source offers one, so no interval runs at all when nothing has changed.

- Ask the user to choose between a lighter polling design and a paid plan that raises the quota when the desired frequency cannot fit the free quota safely.
