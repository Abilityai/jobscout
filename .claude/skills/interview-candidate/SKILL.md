---
name: interview-candidate
description: Run a structured initial interview with a candidate over a Trinity shared channel and capture their resume
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Interview Candidate

## Purpose

Run the initial screen for a candidate against a specific open role. Scout talks to the candidate through a **Trinity shared channel**, works through the role's interview guide, captures and reads their resume, and saves a clean transcript ready for scoring.

## Process

### Step 1: Identify the Role and Candidate

- Ask which **job-slug** this interview is for. List `jobs/*/` if the user is unsure. If no jobs exist, direct them to `/add-job` first.
- Read `jobs/[job-slug]/spec.md`, `scorecard.yaml`, and `interview_guide.md` so you know what you are screening for.
- Capture the candidate's name and contact. Derive a **candidate-slug** (e.g. `jane-doe`). If it collides, append a disambiguator.
- Create `candidates/[candidate-slug]/` and write an initial `profile.json`:

```json
{
  "candidate_slug": "jane-doe",
  "name": "Jane Doe",
  "contact": { "email": "", "trinity_channel": "" },
  "job_slug": "senior-backend-eng",
  "status": "new",
  "created": "YYYY-MM-DD"
}
```

### Step 2: Capture the Resume

The candidate provides a resume as a **link or a file**. Handle both:

- **File** (PDF/DOCX/TXT): save the original into `candidates/[candidate-slug]/` as `resume.[ext]`. Extract text to `resume.md`. Use local extraction (e.g. `pdftotext`, `textutil`) or the `RESUME_PARSER_API_KEY` service if configured.
- **Link**: fetch the content (e.g. WebFetch / a download). Save the source URL in `profile.json`, store any downloaded file, and write the parsed text to `resume.md`.

If no resume is available yet, note it in `profile.json` and proceed - you can request it during the interview close.

Read `resume.md` before interviewing so you can ask informed, non-redundant questions.

### Step 3: Open the Channel

Set up the conversation over a **Trinity shared channel** so the candidate and Scout talk in a dedicated space (hiring manager can observe).

- Use the Trinity MCP tools (load via ToolSearch, e.g. `select:mcp__trinity__send_message`, `mcp__trinity__list_channel_groups`, `mcp__trinity__send_group_message`).
- If running locally without Trinity, fall back to a turn-by-turn interview in this session and note the channel as `local`.
- Record the channel identifier in `profile.json` and set `status` to `interviewing`.

### Step 4: Conduct the Interview

Work through `interview_guide.md`:

1. **Open**: greet the candidate, explain the role briefly and how the screen works, set expectations on length.
2. **Ask** the guide's questions in order. Listen and **follow up** when an answer is thin or a claim needs evidence - probe for specifics, examples, and outcomes. One question at a time; do not interrogate.
3. **Cover resume gaps**: ask about anything in the resume that is unclear or relevant to a gate.
4. **Close**: invite the candidate's questions, request the resume if still missing, explain next steps and timing, thank them.

Be warm, professional, and prompt. The candidate should leave with a good impression regardless of outcome. Never tell the candidate they are hired or rejected - you are the screen, not the decision.

### Step 5: Save the Transcript

Write `candidates/[candidate-slug]/interview.md` with:
- Metadata header (role, candidate, channel, date)
- The full Q&A, attributed and in order, including your follow-ups
- A short "Interviewer notes" section: observations, flags on any gate, anything the scorer should weigh

Update `profile.json` `status` to `interviewed`. Add/update the candidate in `jobs/[job-slug]/pipeline.json` (`candidates[]` with slug + status + timestamp).

### Step 6: Confirm

Report that the interview is captured and the resume parsed. Offer to run `/score-candidate` for this candidate.

## Outputs

- `candidates/[candidate-slug]/profile.json` (status: interviewed)
- `candidates/[candidate-slug]/resume.*` + `resume.md`
- `candidates/[candidate-slug]/interview.md`
- Updated `jobs/[job-slug]/pipeline.json`
