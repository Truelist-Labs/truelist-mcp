# MCP directory submissions

Owner review packet for [issue #7](https://github.com/Truelist-Labs/truelist-mcp/issues/7), checked December 6, 2026. No application or public submission has been sent. Count a new listing only after its public URL is live; an existing listing, prepared ZIP or submitted form does not count.

The same issue also includes a verified Make integration, tracked separately in [the Make source review](https://github.com/Truelist-Labs/truelist-make/pull/2). Its catalog page is an additional acceptance requirement, separate from the three MCP directory listings below.

## Listing copy

| Field | Draft |
| --- | --- |
| Name | Truelist |
| One-liner | Check email deliverability and manage verification batches from your AI assistant. |
| Category | Marketing where available; otherwise Productivity |
| Website | https://truelist.io |
| Agent integration page | https://truelist.io/ai-agents |
| Documentation | https://truelist.io/docs/sdks/mcp |
| Source | https://github.com/Truelist-Labs/truelist-mcp |
| Remote endpoint | https://api.truelist.io/mcp |
| Registry name | io.truelist/mcp |
| Privacy / Terms / Support | https://truelist.io/privacy / https://truelist.io/terms / https://truelist.io/contact |
| Contact | support@truelist.io; owner must confirm it is monitored |

**Description:** Connect your Truelist account to check email deliverability, review validation results and manage verification batches through MCP. Results distinguish deliverable, invalid, risky and unknown addresses. Validation can use account credits; an uncertain result is not a promise of deliverability. Access is limited to the connected account.

## Targets and current routes

| Target | Route / evidence | Status |
| --- | --- | --- |
| Claude directory | [Developer portal](https://claude.ai/directory/manage), choose MCP connector; [submission guide](https://claude.com/docs/connectors/building/submission) | Prepared; paid Claude plan and vendor-authorized publishing account needed. OAuth, tool titles/annotations and actual tool tests must pass. |
| ChatGPT / Codex plugin directory | [Submission guide](https://developers.openai.com/plugins/deploy/submission); use the remote endpoint through With MCP | Prepared package in `integrations/openai`; verified publisher identity, domain verification, live tool scan, test account and recording remain. Five positive and three negative cases are drafted, not executed. |
| MCPServers.org | [Free submission form](https://mcpservers.org/submit), Marketing category, remote connections checked, Free plan | Prepared; review queue says up to two weeks. Owner approval and monitored contact required before submission. |
| Gemini CLI extension gallery | [Official release guide](https://geminicli.com/docs/extensions/releasing/) | Optional alternative to the brief's Google Connected Apps idea. Requires a tested root `gemini-extension.json`, public repository topic and owner-approved release. No root manifest or topic has been published. This is a CLI gallery, not consumer Gemini Connected Apps. |
| Glama | [Existing Truelist page](https://glama.ai/mcp/servers/Truelist-Labs/truelist-mcp) | Already listed; not a new listing for this issue. Check whether its indexed metadata needs refreshing after an approved release. |
| Official MCP Registry | [Registry](https://registry.modelcontextprotocol.io), existing #3 | Already handled by #3; not a new listing for this issue. |
| Smithery | [Service change](https://www.smithery.ai/future) | Self-service publishing retired; do not treat the old CLI/API workflow as an available submission route. |
| PulseMCP | [Directory notice](https://www.pulsemcp.com/servers) | Submissions and listing changes paused. Recheck before attempting. |
| MCP.so | [Current form](https://mcp.so/Submit?type=server) | Paid $39 route shown; no payment authorized. |
| MCP Market | [Current form](https://mcpmarket.com/submit) | Paid $29 route shown; no payment authorized. |
| Google Connected Apps / xAI plugin marketplace | No open third-party submission route verified in this research | Unverified; do not claim a submission, invent a portal or count a CLI configuration as a marketplace listing. |

## Release and runtime gates

1. Verify public API reachability from an independent network and the normal service health checks. This machine observed HTTP 503 on OAuth/account/MCP preflight requests, followed by connection refusals. That is an observation from this network, not a confirmed global outage or root cause. No production change was made.
2. Deploy the reviewed MCP metadata fix before scanning: source currently declares legacy top-level safety hints, while the directory expects the standard `annotations` object and readable tool titles. Reconnect and inspect the actual advertised tool schemas; a local source check does not prove the deployed version.
3. Use a dedicated synthetic test account. Test OAuth login/revocation, account isolation, every advertised tool, paywalls/rate limits, unknown results and credit disclosure in Claude and ChatGPT. Get approval for chargeable calls before running them. Do not place reviewer credentials in source, ZIPs, comments or issues.
4. Confirm the publisher identity, contact, icon rights and public listing URLs. The OpenAI package uses the existing Truelist 512px brand asset without alteration; owner approval is still required for public use.
5. After runtime checks pass, request approval for the exact directory payloads and public submission. Claude submission can proceed to community publication automatically after its checks, so treat Submit as a publication action. Do not accept directory terms or send provider contacts before approval.
6. Record each real submission date, review status and eventual listing URL in `directory-status.csv`. Keep this issue open until at least three new listings and the approved Make catalog page are live.

The npm package and hosted server are separate releases. Latest npm was 0.1.1 at preparation time; do not advertise the unshipped 0.2.0 work-email finder feature through an unpinned `npx` command. Listing descriptions can be shortened for each platform while preserving these capability and credit limits.
