---
name: candidate-report
description: Generate a hiring-manager report for a candidate and a ranked pipeline summary for the role
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Candidate Report

## Purpose

Turn scores into a decision-ready deliverable: a clear per-candidate report and a ranked summary across all scored candidates for a role, so the hiring manager can decide who advances in minutes.

## Process

### Step 1: Choose Scope

Ask whether the user wants:
- A **single candidate** report (provide candidate-slug), or
- A **role-wide** ranked summary (provide job-slug), or
- **Both** (default when a candidate-slug is given - also refresh that role's summary)

### Step 2: Per-Candidate Report

For each candidate in scope, read `score.yaml`, `profile.json`, `interview.md`, and the role `spec.md`. Write `reports/[job-slug]/[candidate-slug]_report.md`:

```markdown
# Candidate Report: [Name] - [Role Title]

**Recommendation:** [Strong yes | Yes | Maybe/Hold | No]   **Overall: [NN]/100**
**Gates:** [All passed | FAILED: <which>]
**Date scored:** YYYY-MM-DD

## Summary
[2-4 sentences: who they are, the headline strengths and concerns, and why the recommendation.]

## Scorecard
| Dimension | Weight | Score | Evidence |
|-----------|--------|-------|----------|
| ... | 30 | 4/5 | "<quote/observation>" |
[one row per dimension; flag gate rows]

## Strengths
- ...

## Concerns / Gaps
- ...

## Suggested Next Steps
[e.g. advance to technical round, ask about X gap, reject with thanks - framed as a recommendation, not a decision]
```

The report must be evidence-backed and honest: surface gaps as clearly as strengths. Never present the score as a verdict - it is a recommendation for a human to act on.

### Step 3: Ranked Pipeline Summary

Read `jobs/[job-slug]/pipeline.json` and every scored candidate's `score.yaml`. Write `reports/[job-slug]/pipeline_summary.md`:

```markdown
# Pipeline Summary: [Role Title]

**Hiring manager:** [name]   **Open since:** [date]   **Candidates scored:** N

| Rank | Candidate | Overall | Recommendation | Gates | One-liner |
|------|-----------|---------|----------------|-------|-----------|
| 1 | Jane Doe | 82 | Strong yes | OK | Strong systems thinker, relevant prod experience |
| 2 | ... | ... | ... | ... | ... |

## Ready for Decision
[Candidates with status `reported` awaiting advance/reject]

## Still In Progress
[Candidates interviewing or not yet scored]
```

Rank by overall score, but list any gate-failed candidates separately or clearly marked so they are not mistaken for top picks.

### Step 4: Update State

Set each reported candidate's `profile.json` `status` to `reported` and reflect it in `pipeline.json`.

### Step 5: Deliver

- Print the per-candidate report path(s) and the summary path.
- `open reports/[job-slug]/` so the files surface in Finder.
- Offer to send the report to the hiring manager (email from `spec.md` / `DEFAULT_HIRING_MANAGER_EMAIL`), or to share it in the role's Trinity channel, if the user wants. Ask before sending anything externally.

## Outputs

- `reports/[job-slug]/[candidate-slug]_report.md` (per candidate)
- `reports/[job-slug]/pipeline_summary.md` (ranked across the role)
- Updated candidate statuses in `profile.json` and `pipeline.json`
