---
name: netlas-search-query
description: Use to write, explain, check, or troubleshoot Netlas search queries and filters across Responses, DNS Registry, Domain WHOIS, IP WHOIS, and Certificates.
---

# Write a Netlas query

Follow `netlas-usage` for tool use, data reuse and limits. If the user asks only for a query, leave it unexecuted.

## Choose the evidence

Identify the population, conditions, exclusions and unit of counting. Clarify ambiguity that would materially change the answer. State minor assumptions briefly.

Choose the collection that records the requested fact. Use Certificates for certificate validity records and Responses for certificates presented by services. Neither establishes ownership.

## Check field types and operators in Netlas Docs MCP

1. Use `search_mapping` in the selected collection, then `get_mapping_field` for each exact path. Check meaning, type, units and deprecation. Prefer a direct field over inferring a value from a port or string pattern.
2. Use `search_docs` for `Data Types` and read the returned section with `get_doc`. Match the operator to the mapped type. A numeric-looking header can be text and differ from a measured value.
3. For syntax, search for the specific operation: `Range Search`, `Logical Operators`, `Exact Match`, `Wildcards` or `Regex`. Read the relevant section with `get_doc`. Reuse lookups across related conditions.

## Build the filter

- Keep shared conditions outside grouped alternatives. For exactly one of A and B, use `scope AND ((A AND NOT B) OR (B AND NOT A))`. For a known value other than X, use `field:* AND NOT field:X`.
- In Responses, use `prot4` for transport, `prot7` for a protocol family and `protocol` for a specific variant. HTTP status and header fields already cover HTTP and HTTPS. Add `protocol:http` only for explicitly plain HTTP.
- Quote literals containing slashes. Quoted text preserves token order after analysis. For whole values check `.keyword` support and length limits. For a prefix on a wildcard field use `prefix*`. Lucene regex matches the whole value and has no `^` or `$` anchors.

## Dates and ranges

Filter the requested event date. `@timestamp` is indexing time. Without a known maximum indexing delay, no narrow indexing window guarantees coverage of an event period. Use `now` for rolling periods and `now/d` for today's UTC midnight.

Convert calendar boundaries to UTC. Use square brackets for inclusive endpoints and braces for exclusive endpoints. Parentheses group logic only.

| Meaning | Netlas range |
|---|---|
| Before T | `field:[* TO T}` |
| Through T inclusive | `field:[* TO T]` |
| From T inclusive | `field:[T TO *]` |
| After T | `field:{T TO *]` |
| Calendar period | `field:[start TO next_start}` |

**Check every full timestamp.** A bare `<` or `>` comparison can fail on clock colons. Rewrite it as a range, for example `@timestamp:[* TO 2025-09-01T12:30:00Z}`.

## Check and return

Read each filter back against the request. Preserve every scope condition. If further processing is necessary, keep every possible match and explain the remaining step. If no safe narrowing is possible, say so.

- **Share of P satisfying C:** numerator first `P AND C`, denominator second `P`. Check that the first filter selects a subset of the second.
- **Distinct count:** deduplicate complete original values. Limited facet buckets and length-limited keyword fields can omit values.
- **Document count:** when execution is requested, check endpoint precision and label estimates. For surprising counts, verify index coverage and isolate conditions within the authorized scope and snapshot.

Give the collection, copyable query, what it matches and whether it ran. For a correction, explain the mismatch and make the smallest change.
