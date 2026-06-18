---
name: update-dashboard
description: Refresh dashboard.yaml with current recruiting-pipeline metrics from job and candidate state
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Update Dashboard

Refresh `dashboard.yaml` with current metrics gathered from Scout's jobs and candidates.

## Process

### Step 1: Gather Metrics

Read the agent's data sources to collect current values:
- **Open roles**: count folders in `jobs/` whose `pipeline.json` `status` is `open`.
- **Per-role candidate counts**: from each `jobs/*/pipeline.json`, count candidates and their statuses.
- **Pipeline totals** across all candidates (from `candidates/*/profile.json` or the aggregated `pipeline.json` entries):
  - In progress: status `interviewing` or `scored` (not yet reported)
  - Interviewed: status `interviewed` or later
  - Scored: status `scored` or later
  - Awaiting decision: status `reported` (not yet `advanced`/`rejected`/`hold`)
- **Recent activity**: most recent status changes across pipelines (use timestamps in `pipeline.json`).
- **Last activity**: most recent timestamp found.
- Optionally check `git log --oneline -10` for recent changes.

### Step 2: Update Dashboard

Read `dashboard.yaml` and update widget values with fresh data:
- Set the `updated` timestamp to today.
- Update the **Status** section: Open Roles count, Last Activity.
- Update the **Pipeline** section: Candidates In Progress, Interviewed, Scored, Awaiting Decision.
- Fill the **Roles** list with `"[Title] - N candidates (M scored)"` per open role.
- Fill the **Recent Activity** list with the latest pipeline events.
- Adjust the Agent Status color: green if active, yellow if no open roles, etc.

Write the updated `dashboard.yaml`.

### Step 3: Confirm

Report what was updated:
```
Dashboard refreshed:
- Open roles: [old] -> [new]
- Candidates in progress: [old] -> [new]
- Awaiting decision: [old] -> [new]
- Last updated: [timestamp]
```

Note: On Trinity remote, the dashboard path is `/home/developer/dashboard.yaml`.

## Outputs

- Updated `dashboard.yaml` with current pipeline metrics
