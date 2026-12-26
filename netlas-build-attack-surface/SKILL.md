---
name: netlas-build-attack-surface
description: Load before working on a Netlas asset inventory or attack surface. Includes building, extending, resuming, auditing, reconciling saved Discovery exports, repairing a CSV checkpoint or TXT inventory, and reviewing possible shadow IT. Applies even when the user requests local files only. For an open-ended assessment, start with netlas-usage.
---

# Build an attack surface with the Netlas Discovery API

**Deliver two files:** a CSV plan and checkpoint, and a TXT inventory. Follow `netlas-usage` for storage, reuse, limits and errors. Inventory decisions never authorize scanning. Use the user's language throughout, including headings and questions.

**First Discovery reply:** Ask any necessary questions first, including their choices. If there are no questions, start with a short work update. End that same reply with this notice, translated into the user's language, as a separate final paragraph:

> For Discovery, I recommend starting this request as a persistent goal if your app supports it. That can help work continue across turns.

Give this advice once for every Discovery task, including a request to resume from saved files. Do not check for commands, activate a goal or ask the user to confirm the recommendation.

**Work in checkpoints.** After the first save, send a clickable CSV link in chat before starting the next batch. On resume, link the existing CSV as soon as you confirm it. If you need the user's judgment, [ask about the specific asset](#ask-for-outstanding-decisions) before the link. Continue independent work within the agreed scope. A saved batch is progress; completion applies only to the work the user requested.

## 1. Establish the scope and baseline

Use the request, attachments and existing files. Accept a single value, mixed list or file containing domains, hostnames, IP addresses, networks, ASNs, organization names or other identifiers. A primary domain is optional.

One usable starting point is enough. Use any exclusions already supplied. If clarification is necessary, ask **one** question, then give the Discovery notice and wait before checking tools or account access.

If there is no starting point:

> What should I start with?

If the company name is ambiguous, ask for one identifying detail. Do not guess domains, subsidiaries or affiliations.

> Which domain or legal name identifies the company you mean?

Apply the user's scope and exclusions to every task. Distinguish a starting point from a hard boundary such as “review only this list”. An ASN provides context; it does not place every associated address in scope.

### Choose the task

| Task | Starting rule |
|---|---|
| Build | Record the supplied starting points. A company inventory covers hostnames and network assets, including dedicated addresses rented from providers. |
| Extend | Retain the baseline, exclusions, decisions and sources. A list without check history establishes entries only. |
| Resume | [Reconcile the checkpoint](#import-or-resume) before repeating work. If only TXT survives, preserve its groups and unresolved classifications. |
| Audit | Record findings in the CSV and summarize them in chat. For a fixed historical review, preserve the agreed list. Report missing evidence as a limitation. |

### Normalize inputs

Record each input's type and source. Keep unsupported identifiers in the CSV with the limitation. Normalize before checking scope, merging entries or using a value:

- **Hostnames:** Convert internationalized names to IDNA ASCII, lowercase, remove a single trailing dot and validate the DNS labels. Keep distinct hostnames even if they share an IP or CNAME destination.
- **Addresses and explicitly scoped networks:** Use a standard IP parser and its canonical representation.
- **Organizations:** Preserve the observed name. Normalize case and whitespace for deduplication only.

Deduplicate nodes by type and canonical value, and exported entries by canonical value. Preserve original spellings, conflicting observations and every evidence path in the sources.

## 2. Set up or resume the checkpoint

The CSV is the **only checkpoint**. The [TXT export](#format-the-txt) reflects current eligibility. Keep reusable evidence in `netlas-data/`. Omit credentials and private account details.

Use requested paths or a descriptive pair such as `example-surface.csv` and `example-surface.txt`. Resume an existing checkpoint in place. For an extension or audit, preserve the supplied input unless the user asks for an in-place update. Create no additional deliverables unless requested.

### CSV format

Use the exact header `Subject,Check,Status,Count,Decision,Source,Updated`. See the [CSV example](#csv-example).

- **Subject** is the node type and canonical value.
- **Check** identifies one check within that subject. For a Discovery direction, write its numeric ID followed by its label. Match on the leading ID: `35`, `35 Subdomains` and `35 preview reconciliation` identify the same check. Give other checks stable names.
- **Status** records progress on this check only. A completed preview or group total cannot close a separate review.
- **Count** is the reported count. Leave unknown or inapplicable counts blank. Reserve `0` for confirmed empty results.
- **Decision** gives the outcome and reason. Start qualifying main inventory decisions with `Main:`. If inclusion still needs an answer, use status `Blocked` and [ask the question](#ask-for-outstanding-decisions). Keeping a name out of the TXT for now leaves that decision open. For deferred work record attempts, last error and retry time.
- **Source** lists the evidence. Append new references to the existing ones, separated by semicolons.
- **Updated** is the row's actual last change in ISO 8601 with time zone. Leave it blank if no clock is available. Never invent midnight or substitute the observation date.

Use a UTF-8 CSV writer. Neutralize spreadsheet formulas in untrusted text and preserve original values in the source evidence.

For manual edits, keep one line and six delimiter commas per row, including a trailing comma for a blank `Updated`. Use semicolons in prose and between sources. Enclose fields containing commas or quotes in double quotes with no leading space. Double internal quotes.

### Import or resume

- **Import:** Preserve the supplied subject, direction ID, count and status. Identify imported checks in `Source`. Keep totals separate. If only a summary exists, report missing detail instead of reconstructing rows. For an incomplete import, give the number of rows preserved and mark the import `Partial`.
- **Resume:** Read the CSV by status, regardless of row order. Before editing, send one short update in chat: ask about any unresolved inclusion decisions by name, link the existing CSV using `[Checkpoint](actual-path.csv)`, then give the Discovery notice if you have not given it yet. Continue independent work. Reconcile `In progress` rows with saved responses before repeating work. Respect prior waits and retry limits. Repair a stale TXT from the CSV. If only the TXT survives, treat it as a baseline without check history.

### Track each check from start to finish

1. **Initialize.** Record scope, exclusions and known `Pending` checks in the CSV. Start a new TXT with `# Collection in progress`. Comments suffice until entries qualify.
2. **Before each check**, find the row by subject and check. Add it as `Pending` if missing. Mark it `In progress` and save the CSV before starting. Reuse suitable evidence from `netlas-data/` first.
3. **Record the outcome** on the same row. Use `Done` for a completed check, `Skipped` for a deliberate omission, `Partial` for incomplete findings, `Blocked` for a missing prerequisite or user decision, and `Failed` for an unsuccessful attempt with no usable result. Give the reason in `Decision`.
4. **Record follow-ups.** Reserve `Pending` for agreed work still to do. Mark work excluded by the user `Skipped` with the reason, including new collection during a files-only review. For a retry, update the existing row and preserve earlier attempts. When the user clarifies scope, update the affected decisions in place and retain their sources. Confirming a starting point changes only that decision unless the user says more.
5. **Save after each result.** Replace the CSV first, then refresh the TXT from the recorded decisions using step 6. Replace each file atomically.

**First save:** After importing a baseline or recording the first result (including a reused response, empty result or error), save both files. Send the link now, e.g. `[Inventory checkpoint](inventory.csv)` using the actual path and a translated label. A filename in backticks or a link only in the final reply is too late.

## 3. Review Discovery evidence

Validate saved responses locally. For large files, summarize counts, exceptions, plan changes and evidence needed for decisions. Check the installed CLI's `--help` for syntax and Netlas Docs MCP for behavior and fields.

### Read the preview

Use one `Preview` row per supported typed node. Record the node, direction where applicable, retrieval date and source. Mark missing dates unknown.

Use the installed Netlas CLI with the saved credential and official endpoint. Pass each normalized node as one argument. The CLI treats commas as group delimiters; flag organization names containing commas as unsupported for single-node lookup unless a literal mode is available. Leave polling enabled, bound command time and separate stdout from progress on stderr.

```sh
netlas discovery searches --node-type domain --format json --no-color example.com
```

Check the exit status and parse stdout before accepting or replacing saved evidence. The CLI can exit successfully with an error message instead of JSON. With no usable result, record `Failed`, leave `Count` blank and summarize the error in `Decision`.

A single-node preview is an **array of wrappers**. Read `aggregations` in every wrapper, continuing past empty arrays. Use `search_field`, `search_field_id`, `count`, `preview` and `is_too_much_docs`. Direction ID `0` is valid. Test for missing fields explicitly so both ID `0` and count `0` survive import.

### Account for each direction

**Coverage is per subject.** For each saved response, compare its set of `(Subject, direction ID)` pairs and counts with the CSV. Include ID `0`, zero counts and skipped checks. Repair missing rows, mismatched counts and incorrect sources before marking that subject's `Preview` done. A summary such as “all others zero” cannot carry individual statuses. If the evidence is incomplete, keep the review `Partial`, identify the gap and leave unknown counts blank.

- **Skip** irrelevant, personal-contact or out-of-scope directions. Record `Skipped` even at count zero. Summarize them from metadata alone.
- **Use the preview** when it contains every expected value.
- **Fetch** incomplete results relevant to the inventory or attribution, within user and service limits. If the full set is unavailable, mark preview coverage **Partial** and explain the gap, including `is_too_much_docs`, quota or access restrictions where applicable.

### Reconcile full results

Use the same node type and value as the preview. Replace `SEARCH_ID` with its numeric direction ID. The CLI performs a fresh count internally.

```sh
netlas discovery fetch --node-type domain --format json --no-color example.com SEARCH_ID
```

1. A single-node result is an **object** with an `aggregations` array. An empty array records zero returned rows. If retrieval fails or the result is malformed, retain the preview count and source. Mark the check `Partial` when usable preview evidence remains and record what is missing.
2. Compare the reported count with raw rows **before filtering or deduplication**. If they differ, show both and mark the direction `Partial` until reconciled.
3. Validate rows by type. Record rejected rows and duplicates separately. Host and certificate associations can return both domains and IPs. Evaluate domain rows and every valid IP against the inventory scope.

### Recover incomplete directions

For a Discovery timeout, allow at most three retries after the initial request. Count prior attempts when resuming. Follow `netlas-usage` for service limits and errors.

- Distinguish a local wall-clock timeout from a Netlas HTTP `504`. For a local timeout on a large request, allow a longer bounded timeout on the next attempt. For repeated Netlas `504` responses or a result set the service cannot return, follow smaller Discovery branches from independently verified nodes in scope. Merge their evidence and deduplicate the results. Keep the original direction marked incomplete unless its result set is recovered.
- Recheck a count mismatch with a fresh count-and-fetch pair when practical. Use the documented Discovery API or SDK if the CLI hides the count used for the result. Pass the fresh `X-Count-Id` to the result call for the same node and direction, then compare the raw row count against that paired count. Record rejected and duplicate rows separately. If the discrepancy persists, report both counts and the remaining gap. Use documented pagination if the interface supports it.
- If the Netlas UI shows a missing relationship, compare the single-node result with a single-member group request through the Netlas Discovery API or SDK. Use `group_of_nodes_count` and `group_of_nodes_result` with the node value in an array and pair them with the group count ID. The CLI uses the single-node endpoint for a single argument. Compare the normalized result sets even if both previews advertise the same count. Keep validated in-scope additions and record their group-result provenance.

If retries are exhausted, record the remaining gap and continue independent work.

## 4. Evaluate relationships and decide what belongs

Record the source, collection, observation or index date when available, and what the evidence establishes. Leave unsupported facts unresolved.

### Combining sources

Use Netlas Search or other available sources to clarify missing or disputed facts. Discovery and Search can reflect the same underlying record. Count that evidence once. Verify field meanings in the relevant Docs MCP mapping.

- **Registration:** Use Netlas Domain WHOIS for domain registration and Netlas IP WHOIS for address allocation. The registered organization may differ from the operator.
- **DNS:** Compare name-to-address associations with dated DNS Registry records. DNS alone cannot establish ownership.
- **Service and certificate:** Use Netlas Responses to check what a service presented at observation time. Netlas Certificates can confirm issuance and validity dates; a historical certificate alone cannot confirm deployment.

Netlas updates can lag behind changes. Check when the data was observed, even if you just retrieved it. Use passive sources and simple checks such as a DNS lookup with `dig` when they can verify a result or provide a current observation.

- **Current state:** Prefer a successful, up-to-date check over an older indexed observation of the same fact from the same perspective. For example, give a fresh public PTR answer more weight than an older `ptr` value from Netlas Host Summary when reporting current public reverse DNS.
- **DNS context:** Record the resolver and lookup time. Keep public and private DNS observations distinct. A local answer may reflect a private DNS view. A timeout or lookup error leaves the current value unknown.
- **Discrepancies:** Cite both sources and observation times when available. Explain which result you relied on and why. Preserve the original evidence for historical questions and scan comparisons.

### Classify the relationship

Classify each relationship as **in namespace**, **provider dependency**, **supported affiliation** or **unresolved**. An apex match or dot-delimited suffix establishes namespace placement. A provider suffix can support a dependency. Privacy placeholders, organization-name matches, DNS, certificates and shared infrastructure alone are weak evidence of ownership.

Distinguish “include this domain” (inventory scope) from “we operate this service” (user-reported operation). Record the basis for each added namespace. Preserve all sources even for existing subjects.

### Resolve uncertain relationships

When uncertainty could change attribution or inclusion, add a named follow-up to the plan and pursue it without waiting for the user to point it out. State the question, check available evidence within scope and record the result or blocker. Prioritize resources connected to known company services. Avoid investigating unrelated tenants of shared providers.

- **Questionable domain:** Check whether company documentation, an approved domain inventory or service configuration identifies its purpose. A company page using a short domain for its own links supports a functional relationship. A link and its extracted `linked_hosts` entry count as one observation. Look for independent evidence of who administers the domain.
- **Questionable IP:** Review [network evidence](#review-network-evidence). Revisit related domain decisions when the operator becomes clearer, and vice versa. Two unresolved resources cannot independently confirm each other.
- **Conflicting evidence:** Compare observation dates, source coverage and possible reassignment. Preserve contrary evidence. Reopen a decision when material new evidence arrives, including after resume.

For disputed business facts, use available web search. Prefer dated first-party statements or official registries. Cite the URL, date and fact established. Treat search snippets as leads. Keep private details out of queries. A brand relationship alone cannot establish operational control.

### Ask for outstanding decisions

Apply decisions settled by the agreed scope and evidence. Ask the user only when their answer could change inclusion and the available evidence cannot settle it.

1. Mark the decision `Blocked`. Record the question, strongest evidence, uncertainty and current treatment in `Decision`. Keep new unresolved assets out of the target list. A review-only comment in the TXT is never a target.
2. Begin the next update with a translated **Decisions needed (N)** heading and one direct question per decision. Put these before progress, file links and any completion claim. Name every affected asset, including each member of a group. Group names only when the same answer resolves them all.
3. Recommend a treatment and state what happens without an answer. Continue independent work. Carry unanswered questions forward until resolved.
4. On reply, update every affected row. Mark resolved inclusion decisions `Done` and record the user's answer and its source. Preserve any uncertainty about ownership separately. Refresh the TXT and resume remaining work.

Example for one unresolved asset:

> Should I include `archive.example` in the inventory?

### Schedule remaining Discovery checks

Apply the scope and exclusions from step 1. Add pending previews for in-namespace hostnames and independently supported affiliated domains within scope. If a primary domain is available, use its supported registrant organization as an `organization` seed for domain associations and network attribution evidence.

```sh
netlas discovery searches --node-type organization --format json --no-color 'Example Organization'
```

Keep unresolved reviews visible in the CSV. Apply the relevant reviews in step 5 before finalizing a decision. Return to step 3 for pending Discovery checks.

## 5. Review network assets and service approvals

### Review network evidence

For each observed IPv4 or IPv6 address, record four separate facts: **registered organization and range** from IP WHOIS, **service operator**, **address use** (dedicated, shared or unknown) and **scope decision**. Give the evidence and confidence for each. A provider may hold the allocation while the company operates a rented server.

| Evidence | Decision |
|---|---|
| Current hosting assignment, cloud record, asset inventory or explicit user confirmation ties the exact IP exclusively to the company | Include as dedicated when in scope. Retain the provider as registrant where applicable. |
| All current names observed belong to the company, with no evidence of sharing | Record a candidate in the CSV. Check coverage and seek independent assignment evidence. A partial preview or absence of other names cannot establish exclusivity. |
| Shared CDN, proxy or multi-tenant address | Record the dependency. Evaluate the company hostname separately. |
| Conflicting, historical or insufficient evidence | Record the uncertainty and follow-up. Keep retired assignments historical. |

Use dated forward DNS, PTR, certificate and service evidence. A matching PTR can support operation; a generic provider PTR alone cannot rule it out. One unfamiliar name among company names may be an alias or a historical record. Assess its affiliation separately from address sharing. Exclude private-use and other nonpublic addresses from a public inventory.

#### Ranges and routing

Keep provider ranges and ASNs attributable to the provider. In the CSV, record unique observed address counts by registered range, unresolved attribution, corroborated ASNs and ranges with zero observed addresses. Registration alone establishes neither reachability nor route visibility. When routing coverage is requested, cite dated routing observations or mark coverage unknown.

For an independently verified, in-scope inbound prefix with no address observations, check whether Netlas offers a passive address or hostname discovery direction for the range. Apply the same attribution rules. Skip directions such as **Transform range to IPs** that enumerate address space. Report empty or unavailable observation directions as coverage findings.

### Review possible shadow IT

On every build or extension, compare observed services in the available evidence with the starting inventory and any approved service or deployment records. Review unexplained aliases, hosted copies and other services outside the usual domains or networks, as well as undocumented services inside them. A starting list may be incomplete. Record which baseline was available and whether it covers approvals.

Review these clues in the available records. Weigh evidence of a relationship separately from evidence of approval:

- **Page titles:** Compare the HTML `<title>` and main heading. An identical, distinctive product or project title merits review. Generic titles such as “Sign in”, “Dashboard” or “Documentation” carry little weight.
- **Content:** Identical distinctive documentation can indicate a second deployment, an approved hosting alias or a third-party copy. Note whether the saved content is complete, truncated or just a common template.
- **Page metadata:** A canonical URL pointing to a known site, a matching site description or an Open Graph site name can indicate republished content. Check whether the page credits the original publisher.
- **Links and redirects:** Record which site refers to the other and why. A known product's help menu linking to a hosted manual supports a functional relationship. A third-party page linking back to the product is weaker evidence.
- **Branding and attribution:** Compare custom logos, product names, legal notices and support links. Consider licensed use, resellers and copied branding.
- **Certificates:** Distinguish the same presented certificate from a common issuer. Account for shared hosting, wildcard certificates and observation dates.
- **Favicons:** A matching icon alone is weak evidence. Default icons are widely reused.
- **Internal records:** Check available deployment aliases, service catalogs, cloud inventories and procurement records for a matching project, responsible team or vendor subscription. Record whether the evidence covers this specific deployment.

Count clues from a single copied page as one source. Even an identical title, logo, favicon and body can travel together. Prefer independent corroboration and record plausible alternative explanations.

For each plausible case, use one `Shadow IT review` CSV row per subject. Keep `Status` for progress. Start `Decision` with the applicable label below followed by a colon.

| Decision | When to use it |
|---|---|
| `Candidate` | A specific link to a known asset warrants review and approval is unclear. Check the service register, deployment configuration or responsible team's records. |
| `Confirmed` | Reliable internal evidence establishes both organizational use and lack of required approval. |
| `Approved` | The responsible team or an authoritative record confirms an approved service or alias. Flag missing inventory entries separately. |
| `Insufficient evidence` | Only generic similarities remain, or the evidence points to an unrelated copy. |

For `Candidate` and `Confirmed`, follow the label with `review only;` by default. Use `in scope;` only when a stated boundary or explicit inclusion covers the hostname. Cite that basis. A link plus a shared address, even an exclusively leased address, cannot establish scope for another domain. “No exclusions” does not expand the boundary.

Give the related known asset, evidence, uncertainty and next check. Cite dated sources in `Source`. Update the same row as evidence changes.

For example, if a hosting platform's default hostname serves the same distinctive page as the public documentation site, check whether both names belong to one approved deployment. Count an approved alias once with its service. Keep the shadow IT classification separate from the decision to include a host as a target.

## 6. Update the inventory export

Apply these rules whenever you refresh the TXT in step 2 and again before delivery.

### Choose eligible entries

Apply exclusions first. Include eligible starting assets and hostnames within the agreed inventory scope. Document the basis for each additional namespace in the CSV, distinguishing explicit user inclusion from independently established affiliation.

Check address scope separately. When scope covers company-operated infrastructure, export confirmed dedicated company addresses by default, including provider-registered IPs linked to exported hostnames. Keep shared and uncertain addresses in the CSV unless the user explicitly includes them. Include a whole block only when the inventory scope covers the entire block.

### Format the TXT

Use these exact headings in order. Omit empty sections. Each heading applies until the next boundary or end of file. Other comments and blank lines never change sections. Preserve these boundaries when importing or extending a list.

| Section | Contents |
|---|---|
| `# Main infrastructure` | Independently eligible assets. Prefix their qualifying CSV decisions with `Main:`. List starting entries under `# Starting assets` and group others by the first qualifying check. |
| `# Possible shadow IT` | `Candidate` and `Confirmed` hostnames. Put a `# Candidate:` or `# Confirmed:` comment with the related asset and reason immediately before each host. |

Within **Possible shadow IT**, write in-scope hosts as plain entries and unresolved hosts as `# Review only: hostname`. Count these separately. A clue about one hostname does not reclassify its IP, parent domain or other hosts.

A current `Candidate` or `Confirmed` review takes precedence over main grouping, even for starting entries. Retain the original evidence in the CSV. If the review changes to `Approved` or `Insufficient evidence`, restore the host to main only when it independently qualifies. Never list a host in both groups.

- **Group labels:** Give the relationship, queried name, source, applicable preview limits and entry count.
- **Addresses:** Assign each address to one group. Within each group, use a standard IP library to compress addresses into exact CIDRs by family. Keep IPv6 separate. Write isolated addresses as plain IP literals without `/32` or `/128`. Count entries and covered addresses separately.
- **File format:** Write UTF-8 with one normalized, deduplicated entry per line and a final newline. Use `#` comment lines, replace control characters in labels with spaces and separate groups with a blank line. If nothing qualifies, write comments only. See the [TXT example](#txt-example).

## 7. Verify and report

### Decide whether to continue

Compare the CSV with the user's request and every promised check, including work mentioned only in summaries. Reconcile any remaining `In progress` rows. Revisit `Partial`, `Blocked` and `Failed` checks. If a next step is available within scope and limits, record it as `Pending` and continue in the same turn.

Respect a requested stopping point, such as a sample, one batch or a time limit. For a partial update, state what was checked, what remains, the reason for stopping and the next checkpoint action. Keep outstanding statuses intact. Use **waiting for input** when a user decision is the only blocker. Reserve **finished** for reconciled work within the agreed scope. A fixed historical audit can finish with documented coverage gaps.

### Check the saved files

1. **CSV:** Reopen and parse seven fields per row. Check unique subject/check pairs using the numeric ID rule. Recount statuses. For each subject, compare the IDs and counts in its own saved preview with its direction rows. Repair missing rows from the evidence before claiming verification. If a parser is unavailable, inspect manually and disclose that automated verification is unconfirmed.
2. **Evidence:** Read the full row, including `Decision` and `Source`. Distinguish individually tracked checks, inline counts and narrative notes. An inline count can document a result without providing a separate status. Count each subject and direction once. “Preview checked” alone supplies no individual outcome.
3. **TXT:** Read boundaries and review labels before skipping comments. Trace each main entry to a current `Main:` decision and its source. Resolve conflicting decisions in the CSV before regenerating the TXT. Compare main hosts, shadow IT targets and review-only hosts separately. Reject misclassified, duplicated, excluded or ungrouped entries even if totals agree.
4. **Addresses:** Check coverage and reject overlaps by address family. Compare collapsed CIDRs or intervals without expanding ranges. Treat single IPs as `/32` or `/128` for comparison only.
5. **Correct and recheck.** Set the first TXT comment to the actual outcome. While an inclusion decision awaits the user, use `# Execution: waiting for input | Coverage: partial` and lead the reply with the [open questions](#ask-for-outstanding-decisions). Reserve `finished` for reconciled work. Report verification separately, e.g. `# Execution: finished | Coverage: partial | Verification: manual`.

### Report the outcome

- If decisions remain, [list the open questions](#ask-for-outstanding-decisions) first and report **waiting for input**. Otherwise lead with the outcome. State execution, coverage and file verification separately.
- Link both files. For **Main infrastructure**, report hostnames, individual IP entries, CIDR blocks and distinct addresses covered. Split **Possible shadow IT** into in-scope and review-only hosts. Explain zero counts. For extensions, separate additions, changed decisions and outstanding gaps.
- Include the subject, classification, related asset, evidence and recommended owner check for each candidate or confirmed case. Group known aliases. For long lists, summarize and point to `Check = Shadow IT review`. If none qualify, state what evidence was reviewed and any coverage gaps.
- Summarize `Partial`, `Blocked` and `Failed` checks and count discrepancies. Distinguish a successful lookup with no matches from a failed lookup whose result is unknown. Refer a separate scan request to `netlas-scan-management`.

## File examples

These examples illustrate the two formats. The CSV excerpt covers only some of the entries in the TXT.

### CSV example

```csv
Subject,Check,Status,Count,Decision,Source,Updated
domain:example.com,Scope,Done,,Main: user-supplied starting point in scope,User,2026-01-01T10:00:00Z
asn:AS64496,Import,Done,,Baseline entry; attribution pending,inventory.csv,2026-01-01T10:00:00Z
domain:example.com,Preview,Done,,2 directions returned,netlas-data/preview.json,2026-01-01T10:01:00Z
domain:example.com,38 Registrant email from WHOIS,Skipped,0,Personal contact; metadata only,netlas-data/preview.json,2026-01-01T10:01:00Z
domain:example.com,35 Subdomains,Done,2,Main: api.example.com; app.example.com,netlas-data/example-35.json,2026-01-01T10:01:00Z
domain:example.com,Registration,Partial,,Registrant unclear,netlas-data/example-registration.json,2026-01-01T10:02:00Z
domain:example.com,Review affiliation,Pending,,Resolve registration ambiguity,,2026-01-01T10:02:00Z
domain:preview.example.com,Shadow IT review,Partial,,Candidate: in scope; explicitly included by user; approval unknown,User,2026-01-01T10:03:00Z
domain:docs.hosting.example,Shadow IT review,Partial,,Candidate: review only; same saved page as docs.example.com; check approved aliases,netlas-data/docs-comparison.json,2026-01-01T10:03:00Z
```

### TXT example

```text
# Collection in progress
# Inventory scope example.com

# Main infrastructure
# 4 hostnames · 1 individual IPv4 address · 2 CIDR blocks · 21 IPv4 addresses covered

# Starting assets
# User-supplied scope · 1 hostname
example.com

# Subdomains of example.com
# Netlas full results · 2 hostnames
api.example.com
app.example.com

# Domains observed redirecting to example.com
# Netlas preview (2 of 12 records shown) · 1 hostname
links.example.com

# Registered network for Example Organization
# Netlas IP WHOIS and scope verified · 1 IPv4 CIDR block
192.0.2.0/28

# Individual addresses observed for Example Organization
# Scope and attribution verified · 5 IPv4 addresses in 2 entries
198.51.100.8/30
198.51.100.14

# Possible shadow IT
# Shadow IT review · 1 hostname target · 1 review only
# Candidate: matches docs.example.com; deployment approval unknown
preview.example.com
# Candidate: identical documentation to docs.example.com; scope unresolved
# Review only: docs.hosting.example
```
