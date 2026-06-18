---
name: add-job
description: Create and store a job specification, a weighted scorecard, and an interview guide for a new open role
allowed-tools: Read, Write, Edit, Bash, Glob, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Add Job

## Purpose

Intake a new open role and store everything Scout needs to screen for it: the job specification, a weighted scorecard, and an interview guide whose questions map to the scorecard dimensions. This is the prescriptive source for the role - every candidate is later interviewed and scored against what you capture here.

## Process

### Step 1: Gather the Role

Ask the user for the role details. If they pasted a job description, parse it and only ask for what is missing. Use AskUserQuestion for anything ambiguous. Capture at minimum:

- **Title** and **department/team**
- **Hiring manager** (name + email - falls back to `DEFAULT_HIRING_MANAGER_EMAIL`)
- **Seniority level** and **employment type** (full-time, contract, etc.)
- **Location / remote policy**
- **Core responsibilities** (what the person will actually do)
- **Must-have requirements** (hard gates - missing these likely disqualifies)
- **Nice-to-have qualifications**
- **Compensation range** (optional, for context)

Derive a stable **job-slug** from the title (e.g. "Senior Backend Engineer" -> `senior-backend-eng`). Confirm the slug with the user if it collides with an existing folder in `jobs/`.

### Step 2: Build the Scorecard

From the responsibilities and requirements, propose a weighted scorecard - typically 4 to 7 dimensions. Each dimension has a name, a short description of what "good" looks like, and a weight. Weights must sum to 100.

Propose dimensions tailored to the role (do not use a generic template blindly). Common shapes:
- Core technical/functional skill for the role
- Relevant domain/industry experience
- Problem-solving / judgment
- Communication & collaboration
- Ownership / drive
- Culture / values alignment

Mark any must-have requirements as **gates** (`gate: true`) - a candidate failing a gate is flagged regardless of total score.

Present the proposed scorecard to the user with AskUserQuestion and let them adjust weights, add, or remove dimensions before saving.

### Step 3: Build the Interview Guide

For each scorecard dimension, draft 1 to 3 questions that elicit evidence for that dimension. Tag every question with the dimension it scores. Include:
- An opening (role context + how the screen works)
- Per-dimension questions (behavioral and role-specific, not trivia)
- A closing (candidate questions, next steps, request for resume if not yet provided)

Each question must trace to a scorecard dimension so scoring has evidence to draw on.

### Step 4: Write the Files

Create the role folder and write all four artifacts:

```bash
mkdir -p jobs/[job-slug]
```

- `jobs/[job-slug]/spec.md` - the job specification (Markdown, all fields from Step 1)
- `jobs/[job-slug]/scorecard.yaml` - dimensions, weights, gates (see shape below)
- `jobs/[job-slug]/interview_guide.md` - opening, tagged questions, closing
- `jobs/[job-slug]/pipeline.json` - initialize with `{ "job_slug": "...", "title": "...", "hiring_manager": {...}, "status": "open", "candidates": [] }`

`scorecard.yaml` shape:

```yaml
job_slug: senior-backend-eng
title: Senior Backend Engineer
dimensions:
  - name: Backend system design
    weight: 30
    gate: false
    description: Can design scalable services; explains tradeoffs clearly
  - name: Production experience
    weight: 25
    gate: true
    description: Has shipped and operated production systems at scale
  # ... weights sum to 100
scale:
  min: 1
  max: 5
  guidance: "1 = no evidence, 3 = meets bar, 5 = clearly exceeds bar"
```

### Step 5: Confirm

Report what was created, the slug, the dimension weights, and which dimensions are gates. Offer to run `/interview-candidate` for this role.

## Outputs

- `jobs/[job-slug]/spec.md`, `scorecard.yaml`, `interview_guide.md`, `pipeline.json`
- A confirmed, weighted scorecard the rest of the pipeline scores against
