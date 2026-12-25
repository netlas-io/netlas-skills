---
name: netlas-usage
description: Use for Netlas CLI and Docs MCP setup, tool selection, storing and reusing Netlas data, and handling errors including HTTP 429 and quota limits.
---

# Using Netlas

Choose the tool that answers the user's question. Check only what the task needs. Apply the error rules below before retrying any request.

## Netlas Docs MCP

Use the documentation server for current product behavior, field definitions, API contracts, and public plan limits. It provides reference material only. It cannot run live data queries or report the user's remaining quota.

Look for these tools in the session's tool catalog. The server name may vary.

- **Documentation:** `search_docs`, then `get_doc` with a returned location.
- **Fields:** `search_mapping` or `list_mapping_subfields`, then `get_mapping_field` for an exact field in the same collection.
- **API and CLI reference:** `list_api_endpoints`, then `get_api_endpoint` with a returned operation ID. Some operations include CLI metadata.
- **Public plans:** `get_subscription_plans`.

## Netlas CLI

Use the CLI for live Netlas data, statistics, exports, and account operations. Check `netlas --help` for installed commands and `netlas <command> --help` for supported flags. Use `netlas --version` when comparing local behavior with documentation. Help does not verify authentication.

Use local help to resolve syntax differences and the documentation to explain behavior. Report any material discrepancy. Never run a live query or change account settings just to test availability.

## If a tool is unavailable

Distinguish a missing command or disconnected server from restricted session access, authentication errors, and quota limits. Describe what you could verify.

If local help, [official documentation](https://docs.netlas.io/), or user-provided files suffice, continue. Otherwise, explain which capability is missing and ask whether the user wants help setting it up:

- **CLI:** [Netlas CLI setup](https://docs.netlas.io/api-reference/#section/Environment). Ask the user to configure credentials locally. Never request an API key in chat.
- **Docs MCP:** Connect the remote server at `https://docs.netlas.io/mcp` using the [client setup guide](https://docs.netlas.io/knowledge-base/mcp-server/).

Get permission before installing software or changing configuration. After setup, verify CLI help or a documentation lookup in the current session.

## Data storage and reuse

Use `netlas-data/` in the current workspace to keep useful Netlas responses for reuse. This avoids repeat downloads and saves quota. Store any checkpoints there too, and keep reports separate.

- **Before requesting data**, reuse saved responses that match the requested scope and freshness. Preserve their original retrieval dates and coverage limits.
- **When downloading**, save permitted responses unchanged on the first request. Use a descriptive filename with the retrieval date. Exclude credentials and private account details. Keep `netlas-data/` out of Git.
- **When reporting**, briefly describe any responses you saved, their location and their combined size in human-readable units (e.g. 12.5 MB).
- **After the task**, keep downloads and reports unless the user or a retention policy says otherwise.

## Errors and rate limits

Check the output even when the CLI exits with code 0. It can print an error on stdout. Keep valid results and report failed or malformed responses as incomplete, never as zero results. Service limits take precedence over retries and recovery. Never bypass restrictions.

- **429 / Too Many Requests / `ThrottlingError`:** Pause requests sharing the limit. Honor the full `Retry-After` delay in seconds. Let the CLI or SDK finish any automatic retry. If the delay is unknown or throttling persists, stop and report it.
- **400 / 422 — invalid input:** Correct the request before trying again.
- **401 / 403 — authentication or access denied:** Stop and explain what the error indicates. For 401, ask the user to check their Netlas API key and save it locally with `netlas savekey <API_KEY>`, replacing `<API_KEY>` with their key in their own terminal. Never ask them to paste it into chat. For 403, identify the required permission or plan feature if known; otherwise report that the reason is unclear.
- **Quota exhausted:** Stop affected work if Netlas explicitly reports insufficient quota or the relevant account counter confirms it. In authenticated `netlas profile counters --format json`, `requests_left.remained` and `coins.left` show balances (`0` means empty, `-1` unlimited). Report `requests_left.will_be_updated` or `coins.next_time_coins_will_be_updated` if available. Otherwise say the reset time is unknown.
- **IP blocked (Netlas error 1006 or `ip_banned`):** Stop Netlas requests and tell the user. A generic 403 or “Access Denied” alone does not confirm an IP block. If no expiry is given, leave it unknown. Never poll or bypass the block.
- **Timeout, connection failure, or 5xx:** Retry only safe reads, with increasing delays and a retry limit. For Discovery timeouts, allow at most three retries after the initial request. Stop on success. If an operation may already have taken effect or incurred a charge, verify its outcome before repeating it.
