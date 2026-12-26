---
name: netlas-usage
description: >-
  Load silently for broad infrastructure security assessments, including
  “How secure is our infrastructure?” Ask what to assess first if unclear.
  For inventory CSV/TXT reconciliation or saved Discovery exports, load netlas-build-attack-surface.
  Use for other Netlas requests, saved Netlas files and internet observations.
  Use for IP or domain reputation, DNS history, WHOIS/RDAP registration,
  CIDR and ASN lookups, TLS certificate checks, and reviewing an asset's
  observed services, reported CVEs, or misconfigurations. Guides selection
  of Netlas data sources and skills for queries, asset inventory, shadow IT
  reviews, Private Scanner jobs, Scan Coin costs, report retrieval and scan analysis.
---

# Using Netlas

Netlas provides data on internet-connected devices, domains, IP addresses, and related infrastructure. Feature availability depends on the subscription tier.

## When to use Netlas

### Infrastructure intelligence

- IP address or domain overview → IP/Domain Info
- Forward DNS records → DNS Registry
- Reverse DNS (PTR) records → IP/Domain Info
- Domain registration and registrar details → Domain WHOIS
- Network registration, CIDR, ASN, organization and abuse contacts → IP WHOIS
- TLS certificate fingerprints, issuers and validity → Certificates Search
- Observed services, software versions, presented certificates and IP geolocation → Responses Search
- IP reputation and anonymity → Threat Intelligence Data and Anonymity Labels
- Reported CVEs and misconfigurations → Responses Search
- Historical observations and DNS changes → Historical Indices

### Asset management and assessment

- Asset inventory and attack surface mapping → Discovery Tool
- On-demand scans of authorized assets, job status and report retrieval → Private Scanner
- Cost estimates → Scan Coin Accounting
- CVE triage and scan comparisons → Private Scanner Reports

### Data analysis and integration

- Search filters and field types → Search Query Language and collection mappings
- Statistics and visualization → Facet Analysis and Charts
- Exports and bulk datasets → Download and Share, Datastore
- Automation and integration → Netlas API, Python SDK and CLI
- Team access and alerts → Team Access and Notifications
- Plan limits and remaining quota → Subscription Tier Limits and account counters

## Clarify the goal

If the user has already chosen a task, load the matching skill and start there. A request to reconcile saved inventory files or fix a stale inventory export goes directly to `netlas-build-attack-surface`, even if new data collection is prohibited.

Example of a broad request with no clear first step:

> How secure is our infrastructure?

**Ask one question and wait** before opening files, loading specialist skills or preparing an inventory:

> What would you like to do first?
>
> - Build or extend an asset inventory.
> - Assess exposure using existing Netlas data.
> - Analyze completed scans.
> - Run a new scan.

For this opening turn, translate only the question and four short choices. Omit preambles, tool announcements, examples and a second invitation to choose. After the user chooses, use supplied starting points and exclusions. Ask only questions that affect the next step.

## Netlas Docs MCP

Use the documentation server for current product behavior, field definitions, API contracts, and public plan limits. It provides reference material only. It cannot run live data queries or report the user's remaining quota.

Look for these tools in the session's tool catalog. The server name may vary.

- **Documentation:** `search_docs`, then `get_doc` with a returned location.
- **Fields:** `search_mapping` or `list_mapping_subfields`, then `get_mapping_field` for an exact field in the same collection.
- **API and CLI reference:** `list_api_endpoints`, then `get_api_endpoint` with a returned operation ID. Some operations include CLI metadata.
- **Public plans:** `get_subscription_plans`.

## When to load each Netlas skill

- `netlas-search-query` — Write, explain, validate, or troubleshoot Netlas search queries and filters.
- `netlas-build-attack-surface` — Build, extend or resume an inventory from supplied assets, networks, ASNs or existing files. Review possible shadow IT, track decisions in CSV and export in-scope hostnames, IP addresses and CIDR blocks as plain text.
- `netlas-scan-management` — Check Scan Coin costs, choose Private Scanner modes and locations, create or repeat authorized scans, manage jobs, check progress and retrieve reports.
- `netlas-scan-analyze` — Interpret one completed scan, compare scans, triage reported CVEs or prepare a security report.

## Netlas CLI

Use the CLI for Netlas data, statistics, exports, and account operations. Check `netlas --help` for installed commands and each subcommand's `--help` for supported flags. Run each help command separately, without pipes or redirects. Use `netlas --version` when comparing local behavior with documentation. Help does not verify authentication.

For a syntax error in a combined command, retry plain help on its own. Use local help to resolve syntax differences and the documentation to explain behavior. Report any material discrepancy. Never run a live query or change account settings just to test availability.

## If a tool is unavailable

Distinguish a missing command or disconnected server from restricted session access, authentication errors, and quota limits. Describe what you could verify.

If the session denies an operation, stop that operation. Do not probe the restriction with another shell command. Use permitted file tools or explicitly available commands for the remaining work. A local permission denial tells you nothing about Netlas account access.

Continue with other available tools, local help, [official documentation](https://docs.netlas.io/), or user-provided files when they suffice. If a missing capability blocks the task, explain the gap and name the tool in the question:

> Would you like help setting up the Netlas CLI?

Use the relevant setup instructions:

- **CLI:** [Netlas CLI setup](https://docs.netlas.io/api-reference/#section/Environment). Ask the user to configure credentials locally. Never request an API key in chat.
- **Docs MCP:** Connect the remote server at `https://docs.netlas.io/mcp` using the [client setup guide](https://docs.netlas.io/knowledge-base/mcp-server/).

Get permission before installing software or changing configuration. After setup, verify CLI help or a documentation lookup in the current session.

## Subscription tiers and usage limits

- **Tiers:** Community, paid plans and custom subscriptions differ in data access, features and quotas.
- **Request limits:** Daily quotas and per-minute API rate limits apply separately. Each page of search results counts as one request. Certificate searches and counts have a separate, lower rate limit.
- **Search Coins:** These cover data retrieval. Cost varies by operation: Responses Count costs zero Search Coins and a default Host Summary costs one. Both use one request.
- **Scan Coins:** Private Scanner reserves one coin per target at creation. A `done` scan costs one coin per target, even with zero results. Deleting a queued or running scan or a failure with “No reachable ports found” releases the reservation.

Check remaining account balances with `netlas profile counters --format json`.

## Interpreting results

Netlas detects potential CVEs and misconfigurations passively by analyzing collected service responses. Independently verify each finding before treating it as confirmed. Detection coverage is limited, so an empty result cannot establish that a service is securely configured.

## Data storage and reuse

Use `netlas-data/` in the current workspace to keep useful Netlas responses for reuse. This avoids repeat downloads and saves quota. Keep generated reports and the inventory CSV and TXT separate from these downloads.

- **Before requesting data**, reuse saved responses that match the requested scope and freshness. Preserve their original retrieval dates and coverage limits.
- **When downloading**, capture permitted responses on the first request. For JSON, validate the expected structure before saving the original bytes or replacing a previous response. Keep error text separate. Use a descriptive filename with the retrieval date. Exclude credentials and private account details. Keep `netlas-data/` out of Git.
- **When reporting**, briefly describe any responses you saved, their location and their combined size in human-readable units (e.g. 12.5 MB).
- **After the task**, keep downloads and reports unless the user or a retention policy says otherwise.

## Errors and rate limits

Respect any limits on sources or network access.

Check the output even when the CLI exits with code 0. It can print an error on stdout. Keep valid results and report failed or malformed responses as incomplete, never as zero results. Service limits take precedence over retries and recovery. Never bypass restrictions.

- **429 / Too Many Requests / `ThrottlingError`:** Pause requests sharing the limit. Honor the full `Retry-After` delay in seconds. Let the CLI or SDK finish any automatic retry. If the delay is unknown or throttling persists, stop and report it.
- **400 / 422 — invalid input:** Correct the request before trying again.
- **401 / 403 — authentication or access denied:** Stop and explain what the error indicates. For 401, ask the user to check their Netlas API key and save it locally with `netlas savekey <API_KEY>`, replacing `<API_KEY>` with their key in their own terminal. Never ask them to paste it into chat. For 403, identify the required permission or plan feature if known; otherwise report that the reason is unclear.
- **Quota exhausted:** Stop affected work if Netlas explicitly reports insufficient quota or the relevant account counter confirms it. In authenticated `netlas profile counters --format json`, `requests_left.remained` and `coins.left` show balances (`0` means empty, `-1` unlimited). Report `requests_left.will_be_updated` or `coins.next_time_coins_will_be_updated` if available. Otherwise say the reset time is unknown.
- **IP blocked (Netlas error 1006 or `ip_banned`):** Stop Netlas requests and tell the user. A generic 403 or “Access Denied” alone does not confirm an IP block. If no expiry is given, leave it unknown. Never poll or bypass the block.
- **Timeout, connection failure, or 5xx:** Retry only safe reads, with increasing delays and a retry limit. For Discovery timeouts, allow at most three retries after the initial request. Stop on success. If an operation may already have taken effect or incurred a charge, verify its outcome before repeating it.
