# Firecrawl Alexandria Provider Submission

Prepared for [issue #6](https://github.com/Truelist-Labs/truelist-mcp/issues/6). Status on December 6, 2026: **not submitted, not listed, not ranked**. This packet is for owner review; it is not a claim that Firecrawl has accepted Truelist.

## Verified route and ranking scope

The [contact-finding benchmark](https://alexandria.firecrawl.dev/benchmarks/contact-finding) links to **Become a provider** on the [Alexandria homepage](https://alexandria.firecrawl.dev/). The intake is a four-step provider waitlist, not an instant leaderboard submission. Firecrawl must admit and integrate a provider before its tools can receive calls there.

The current page lists 33 providers, with 28 having enough calls to rank. Truelist is absent. A provider needs at least 20 calls in the benchmark's tools to rank; the measurement window is the last 24 hours. Its quality score combines successful tool calls, statistical confidence and a p95 latency penalty. It is not an independent audit of email deliverability accuracy. Do not translate that score into an inbox-placement claim or manufacture calls to raise it.

## Proposed intake copy

| Field | Draft |
|-------|-------|
| Organization | Truelist |
| Website | https://truelist.io |
| Contact | support@truelist.io — published package support address; owner must confirm this is monitored for provider discussions |
| Category | Email finding and email verification |
| API documentation | https://apidocs.truelist.io/ |
| MCP source | https://github.com/Truelist-Labs/truelist-mcp |

**Description for the provider request:**

> Truelist would like to join Alexandria with email verification and work-email finding tools. The finder accepts a first name, last name and company domain; validation returns an address verdict and supporting status information. We can share the API contracts, authentication requirements, commercial terms and an approved test setup with the integration team. Please let us know the provider onboarding and billing requirements for the Email & phone finding benchmark.

Keep the request scoped to email tools. Do not promise phone coverage, a benchmark score, a launch date, reseller rights or a particular Firecrawl credit price.

## Release and integration evidence

- [MCP PR #5](https://github.com/Truelist-Labs/truelist-mcp/pull/5) merged finder tools into `development` as version 0.2.0. It says the hosted server support came from [backend PR #757](https://github.com/Truelist-Labs/truelist-backend/pull/757) and requires that backend deployment to be live.
- An npm metadata read on December 6 reports **0.1.1** as `truelist-mcp@latest`. Do not tell reviewers that `npx truelist-mcp` currently installs the 0.2.0 finder tools. Publishing is manual; no package was published for this submission packet.
- The source contract for a single find is `POST https://api.truelist.io/api/v1/email_finder` with `first_name`, `last_name` and `domain`. Validation and bulk workflows should be mapped from the current API specification during onboarding; MCP installation alone does not enroll a provider in Alexandria.
- Finder source documentation requires a paid v7 plan and describes enhanced-credit charges. The owner must confirm current billing and any evaluation allowance before authenticated tests. No live finder calls or credit spending were performed for this packet.
- A provider evaluation credential must be created and shared through the approved private channel. Never put API keys, real contact lists or customer results in this public repository or its issues.

## Owner review before submission

1. Confirm the provider contact and who can agree to redistribution, billing and support terms for Truelist.
2. Confirm the hosted finder deployment and choose a sandbox/test account with an explicit credit cap. If an npm installation is part of the demo, publish and verify the approved 0.2.0 package first.
3. Review the exact intake copy above. Submit the waitlist request, or explicitly authorize the agent to submit it, using the confirmed contact. Stop for owner review if the intake requires commercial commitments beyond this request.
4. Record the submission date and acknowledgment in #6. Keep acceptance open until the provider is visible and ranked; an acknowledgment is not admission.

## Weekly score record after admission

Use [alexandria-score.csv](alexandria-score.csv) for a dated snapshot of the same benchmark: listing status, rank, quality score, p95 latency, price range and eligible call count, each with the source URL. Blank metrics mean unavailable or unranked, not zero. Save the page or a screenshot with each check so a redesign does not silently change the meaning of a column.

Check weekly after admission. Distinguish **not listed**, **listed but below the call threshold**, **ranked**, and **check failed**. Compare like-for-like tools and note the rolling 24-hour window; a weekly change is not a controlled accuracy experiment. Do not publish a ranking claim until the live source supports it.
