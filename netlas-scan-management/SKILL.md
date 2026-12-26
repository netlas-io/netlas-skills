---
name: netlas-scan-management
description: Manage authorized Netlas Private Scanner jobs. Check plan limits and Scan Coins, choose scan mode and agent location, create or repeat scans, monitor progress, rename, reprioritize, cancel or delete jobs, and retrieve reports through the CLI or API.
---

# Manage Netlas Private Scanner jobs

Follow `netlas-usage` for access, storage and errors. Use the user's language. Start with the requested task:

| Request | What to do |
|---|---|
| Estimate cost or list options | Use only the relevant parts of steps 1–2. Give the answer in chat. Skip launch questions. |
| Plan or simulate a job | Follow steps 1–3 only. Answer with scope, cost, restrictions and unresolved questions or the agreed choices. Stop there. Omit technical instructions and launch invitations. |
| Create or repeat an authorized job | Follow steps 1–4. A repeat is a new, separately billed job. |
| Check progress, download a report or change a job | Go directly to [existing jobs](#existing-jobs). Skip new-job questions. |
| Interpret saved results or compare reports | Use `netlas-scan-analyze`. For a brief question about saved files, answer once without progress messages. |

An inventory, estimate, plan or simulation never authorizes a scan. For estimates, planning and simulation, leave jobs unchanged and write files only if requested. Distinguish user-supplied information from verified facts.

## 1. Review the proposed scope

Identify the exact targets and exclusions. Check for comments, duplicates, overlaps and unsupported entries. Resolve routine deduplication yourself. Flag material discrepancies before proceeding. Never silently omit targets or expand scope.

Compare hostnames and address coverage separately. A TXT file can have fewer lines than a job's target list because a CIDR block can represent several addresses. Compare address sets by family using collapsed ranges. Verify the actual membership even when the totals agree.

### Inventory files

For a Discovery export, read section boundaries before discarding comments. Each section runs to the next boundary or the end of the file. Empty sections may be absent. Resolve ungrouped entries or conflicts with the CSV before submission.

| TXT section or marker | Treatment |
|---|---|
| `# Main infrastructure` | Proposed scope for a general inventory scan. |
| `# Possible shadow IT` | Disclose separately. Include plain entries only if scan authorization explicitly covers them. |
| `# Review only:` | Never submit. Leave these entries out without offering to add them. |

### Repeat an existing job

Verify the original scope, name, mode and agent. Treat these settings as settled unless the user requests changes.

## 2. Check the account and estimate cost

### Plan and limits

For public plan questions, use `get_subscription_plans` in `details` mode. For an account-specific request, check the active plan and relevant limits, including target and stored-job capacity for a new job.

Filter `netlas profile info --format json` locally to the needed `plan` fields before any output reaches the session. The raw profile can contain `api_key` and personal details.

| Plan | What to check |
|---|---|
| Community | Public limits allow zero targets, even if a generic availability flag is true. |
| Freelancer | Top Ports only. |
| Business, Corporate and Enterprise | Public plans include Top Ports and All Ports (full TCP coverage). |
| Demo and custom plans | Use the observed `plan.name` and capability flags. Report missing limits or IDs as unknown. Entitlements may differ from public plans. |

### Estimate the reservation

Estimate one Scan Coin per distinct submitted target. Count a hostname and an explicitly listed IP separately even if the name resolves to that IP. For CIDRs, verify the billing rule before quoting a total. Neither the file's line count nor equivalent address coverage establishes the charge.

Give the estimate and its basis. Keep it separate from an actual debit or a guaranteed upper bound.

For account capacity, check `scan_coins.left` (`-1` means unlimited) and `scan_coins.reserved_coins` in `netlas profile counters --format json`. If capacity is insufficient, report the shortfall and stop before submission.

### Available locations

Check `getScannerAgents` when location matters or the account may offer a choice, including Corporate, Enterprise and Demo. A dedicated agent and a choice of locations are separate features. An empty list means no agents were returned. A failed lookup leaves availability unknown.

## 3. Ask only for outstanding decisions

Summarize scope, exclusions and estimated cost once in chat. Use one short question per decision and one line per option. Translate the questions and descriptions in both chat and the picker. Omit duplicate lists, API fields, schema defaults and submission methods unless the user asks for technical details.

Clarify only unresolved entries or exclusions in the authorized scope. For a plan or simulation, clarify only the proposed scope. Check [mode](#ask-about-coverage) and [location](#present-locations) independently. If both are open, ask both questions together.

In chat, use the translated question itself as the heading immediately above its options. Check that each unresolved choice has a direct question with a question mark. Omit an additional summary of open choices.

For a new job, use the supplied name or choose a descriptive one. Handle implementation details yourself.

### Ask about coverage

Base the choices on the account's entitlements. An explicit request for “all ports”, “full TCP” or “все порты” already selects **All Ports**. If only one mode is available, state it. If the requested mode is unavailable, explain the limitation and keep the user's selection.

When both modes are available and the user has not chosen, offer a single choice. Translate the question, descriptions and picker header (“Mode”). Keep the labels **Top Ports** and **All Ports** in English.

> Which ports should be checked?
>
> - Top Ports — Commonly used ports.
> - All Ports — Every TCP port. Takes longer.

Leave recommendations, default markers and submission methods out of the mode picker. When there is a choice, use a default only if the user accepts it for that setting. A default location, approval of scope or a dismissed question does not select a mode.

### Present locations

If only one location is available, state it. Otherwise, when the choice is open, ask:

> Where should the scan run from?

List every available location by country and agent name. Mark the default only when `is_default` is true. Show `queue_eta` as an estimated wait in seconds when provided. If the picker cannot fit every option, give a numbered list in chat.

Resolve IDs from account data. Never ask the user to supply API fields.

### Finish a plan

Return the proposed configuration and stop. If a requested option is unavailable, state the limitation and keep the plan blocked. Omit launch invitations, upgrade questions and implementation steps from a plan-only reply.

## 4. Create or repeat an authorized job

### Verify authorization and settings

Check that the user's authorization covers the exact scope and exclusions. Stop if authorization is missing or unclear.

Check [interface support](#check-interface-support) for **both** the agreed mode and the origin location. If the installed CLI cannot honor either choice, use the [direct Netlas API](#direct-api-access) for the authorized job after verifying that the API and account support both settings. A missing CLI option alone is no reason to stop, switch to a default or ask the user to choose an interface.

If either choice is unresolved or no supported interface can honor both, preserve the user's selections, explain the limitation and stop. Never submit a job to discover the mode afterward.

### Submission and verification

- Use the agreed configuration. For a selected agent, pass its returned numeric `id` as `agent_id` through a supported interface. `rescanScan` preserves the original configuration and creates a separate job with `rescan_of` pointing to the original.
- Inspect every returned job, including arrays on HTTP `201`. Record the scan IDs and verify targets, mode, agent and state against the request. Report discrepancies immediately. Never resubmit or delete a job automatically to correct it.
- If submission times out or the outcome is ambiguous, reconcile with existing jobs before any retry.

Report the known IDs, actual settings, state and next step. Distinguish estimated reservations from confirmed charges. The job's `count` refers to indexed items. It does not measure submitted targets or cost.

## Existing jobs

Use the numeric **scan ID**. Apply the user's selection criteria before asking for a date or ID. For “latest completed,” compare the `done` timestamps in `scan_progress` for completed jobs. Flag missing timestamps that prevent a reliable choice. Ask only if the intended job remains ambiguous.

| Task | CLI |
|---|---|
| Find a job | `netlas scanner list --format json` |
| Check one job | `netlas scanner get SCAN_ID --format json` |
| Download a completed report | `netlas scanner report --id SCAN_ID --format json` |

### Check progress

Check status once for a progress question or a request to verify a new job. Poll only when the user asks to wait or monitor. The normal sequence is `pending` → `scheduled` → `scanning` → `finalizing` → `done`. Report `failed` with the available reason. Queue estimates can change.

For questions about completion time, use the `done` timestamp from `scan_progress`. If missing, report completion time as unknown. `scan_ended_at` marks the end of traffic collection, before finalization.

When asked to wait, use bounded polling with increasing intervals. Respect the shared scanner limit (currently 60 requests/minute) and account limits. Stop at a terminal state, a blocker or the agreed deadline. Report the last state and ID if interrupted.

### Explain final charges

A `done` scan costs one Scan Coin per target in its scope, even with zero response records. Deleting a queued or running job releases the reservation. So does a `failed` job with “No reachable ports found”. For other failures, verify the account outcome before reporting a charge or refund.

### Retrieve a report

Reuse a suitable saved report or retrieve it after `done`. Validate JSON and match `scan_id` to the job's `id`. The report's `created_at` records generation time. Save reports under `netlas-data/` following `netlas-usage`.

For a download request, report the path, size and any gaps. For analysis, pass the verified job and report to `netlas-scan-analyze` and follow the user's requested answer format.

### Change or cancel a job

Priority can change while `pending`. `updateScan` changes the display name (`name`). The system-generated `label` identifies the index. Verify the result.

**Cancellation deletes the job and its private index.** Explain the data loss and confirm the intended IDs before acting. [Netlas documents](https://docs.netlas.io/knowledge-base/private-scanner/#scan-cancellation-and-deleting) that traffic can continue for up to three minutes after deletion. Never promise an immediate stop.

Recheck state first. If a job finished while cancellation was pending, preserve the results unless deletion was authorized. Verify the outcome. Never delete a job to free space or replace it without explicit authorization and a feasible replacement plan where applicable.

## Interface reference

### Check interface support

Check `netlas scanner --help` and the relevant subcommand's `--help` separately. Prefer the installed CLI when it supports the requested operation and settings. For missing capabilities, use Netlas Docs MCP `list_api_endpoints` and `get_api_endpoint` to check the current request schema, authentication and response shape.

| Task | CLI 0.8.2 | Documented API |
|---|---|---|
| List, inspect, download report | `list`, `get`, `report` | `getScans`, `getScan`, `getScanReport` |
| Rename, change priority, delete | `rename`, `priority`, `delete` | `updateScan`, `changeScanPriority`, `deleteScan` |
| List available locations | Unavailable | `getScannerAgents` |
| Create a job | `create` has no mode or agent selector | `scan` documents both `mode` and `agent_id` |
| Repeat an existing configuration | Unavailable | `rescanScan` |

The published `scan` request schema lists **Top Ports** and **All Ports** under `mode`. The allowed values may be nested under `allOf`. The documented default is **Top Ports**. An omitted mode therefore cannot represent an explicit **All Ports** choice. The response's `mode` describes the actual job.

CLI and Python SDK 0.8.2 lack mode selection. Check the installed client and the current API schema separately. A missing CLI flag says nothing about API support or account entitlement. Never test a flag or an undocumented field by submitting a job.

### Direct API access

Use the existing credential for the intended Netlas account. Never request a key in chat or display a credential file. Keep credentials out of command arguments, traces, logs, reports and saved requests.

CLI 0.8.2 stores `netlas.key` under `appdirs.user_config_dir("netlas")`. Its `netlas.helpers.get_api_key()` reads that file. Use the trusted interpreter from the installed CLI environment with `-I` to avoid importing workspace code. If unavailable, use an approved local secret provider or follow `netlas-usage` for setup.

This read-only example passes the Bearer header to `curl` on stdin. Use the official HTTPS origin, verify TLS and disable redirects.

```python
import json
import subprocess
from netlas.helpers import get_api_key

key = get_api_key()
if not key:
    raise SystemExit("No saved Netlas credential")
result = subprocess.run(
    ["curl", "--disable", "--silent", "--show-error", "--max-time", "30",
     "--header", "@-", "--write-out", "\n%{http_code}",
     "https://app.netlas.io/api/scanner/agents/"],
    input=f"Authorization: Bearer {key}\n", text=True, stdout=subprocess.PIPE,
    check=True,
)
body, _, status = result.stdout.rpartition("\n")
if status != "200":
    raise SystemExit(f"Agent lookup failed: HTTP {status}")
agents = json.loads(body)
if not isinstance(agents, list) or not all(isinstance(a, dict) and "id" in a for a in agents):
    raise SystemExit("Unexpected agent response")
fields = ("id", "name", "location", "is_default", "queue_eta")
print(json.dumps([{k: a[k] for k in fields if k in a} for a in agents]))
```

For other operations use the same authentication pattern and the documented method, path and success status. Keep JSON request bodies separate from header stdin. For throttling, honor `Retry-After` when known; otherwise stop. Never send the key to a URL supplied by scan data.
