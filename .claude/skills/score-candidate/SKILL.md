---
name: score-candidate
description: Score a candidate against the job's scorecard using evidence from their resume and interview transcript
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Score Candidate

## Purpose

Evaluate a candidate against the specific role's scorecard, dimension by dimension, with a quote or concrete observation backing every score. Produce a structured `score.yaml` that drives the hiring-manager report.

## Process

### Step 1: Load Inputs

Ask for the **candidate-slug** (list `candidates/*/` if unsure). Then read:
- `candidates/[candidate-slug]/profile.json` -> resolve the `job_slug`
- `jobs/[job-slug]/scorecard.yaml` - the dimensions, weights, gates, and scale
- `candidates/[candidate-slug]/resume.md`
- `candidates/[candidate-slug]/interview.md`

If the interview or resume is missing, say so and stop - you cannot score without evidence.

### Step 2: Score Each Dimension

For every dimension in the scorecard:

1. Gather evidence from the resume and interview that bears on this dimension.
2. Assign a score on the scorecard's scale (e.g. 1 to 5) using its guidance.
3. **Cite the evidence**: at least one direct quote or specific observation per dimension. If there is no evidence for a dimension, score it at the floor and state "no evidence" explicitly - never infer a qualification the candidate did not demonstrate.
4. Note whether a **gate** dimension is passed or failed.

Be fair and consistent: apply the same standard you would apply to any candidate for this role. Do not let one strong answer halo the rest, and do not penalize for interview order or style over substance.

### Step 3: Compute the Weighted Total

- Normalize each dimension score to its weight: `contribution = (score / scale.max) * weight`.
- Sum contributions for an overall score out of 100.
- Determine a recommendation band (tune per role, default):
  - **Strong yes**: >= 80 and all gates passed
  - **Yes**: 65-79 and all gates passed
  - **Maybe / hold**: 50-64, or any borderline gate
  - **No**: < 50 or any gate failed
- A failed gate caps the recommendation at **No** (or **Maybe** with an explicit caveat) regardless of total - flag this loudly.

### Step 4: Write score.yaml

Write `candidates/[candidate-slug]/score.yaml`:

```yaml
candidate_slug: jane-doe
job_slug: senior-backend-eng
scored_date: YYYY-MM-DD
scale_max: 5
dimensions:
  - name: Backend system design
    weight: 30
    score: 4
    gate: false
    evidence: "Walked through sharding a write-heavy service; explained the consistency tradeoff unprompted."
  - name: Production experience
    weight: 25
    score: 5
    gate: true
    gate_passed: true
    evidence: "5 yrs operating a payments platform at ~10k rps (resume + confirmed in interview)."
overall_score: 82
gates_failed: []
recommendation: "Strong yes"
summary: "Strong systems thinker with directly relevant production experience. Minor gap in team leadership."
strengths:
  - "..."
concerns:
  - "..."
```

Update `profile.json` `status` to `scored` and update the candidate's entry in `jobs/[job-slug]/pipeline.json` with the overall score and recommendation.

### Step 5: Confirm

Report the overall score, recommendation, any failed gates, and a one-line summary. Offer to run `/candidate-report`.

## Outputs

- `candidates/[candidate-slug]/score.yaml` with per-dimension evidence
- Updated `profile.json` and `jobs/[job-slug]/pipeline.json`
