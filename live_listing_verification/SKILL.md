# Live Listing Verification

## Verify before presenting a listing

- Open the listing on its source portal or the listing agent page with `browser.browse` before presenting it as available, even when a search result, a cached page or a delegated research report supplied it.

- Treat a search result, a snippet and a delegated report as leads only, because they can carry a listing months after it ended.

- Present a candidate as available only when the live page still shows it listed with its price and key details, and say when you checked it.

- Drop a candidate whose live page is gone, ended or redirected to a search page, and tell the user it was dropped for that reason instead of leaving its link in the list.

- Label a candidate unverified when the live page cannot be opened, and keep it out of any shortlist the user is asked to choose from until it verifies.

## Show the proof

- Capture a screenshot of the live listing page for the candidates you present, so the user can see the listing is current rather than take the claim on trust.

- Recheck every candidate again before the user acts on a shortlist, asks for links or picks favourites, because a listing verified in an earlier round can end between rounds.

- Keep the price, area and condition from the live page in the presentation, and flag any field where the live page differs from the earlier lead.

## Available connectors

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for schools, groceries, parks and transit near a verified listing.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [SUUMO](https://suumo.jp/) for Japanese property listings. Carry the exact listing URL into `browser.browse` and verify the page still shows the property as listed.

- [atHome](https://www.athome.co.jp/) for Japanese property listings, including business and land listings. Carry the exact listing URL into `browser.browse` and verify the current price and status there.

## Alternatives for better results

- Ask the listing agent or portal contact to confirm availability when the live page is ambiguous, rather than presenting the ambiguity as availability.

- Widen the area, budget or size range for fresh live listings instead of filling a shortlist with stale leads that fail verification.
