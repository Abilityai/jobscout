---
name: onboarding
description: Track your setup progress - shows what's done, what's next, and walks you through each step
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-18
  author: scout
---

# Onboarding

Track and continue your setup progress. This skill reads `onboarding.json`, shows your current status, and walks you through the next incomplete step.

## Process

### Step 1: Load State

Read `onboarding.json` from the agent root directory. If it doesn't exist, inform the user that onboarding is complete or the file was removed.

### Step 2: Show Progress

Display a checklist grouped by phase. Mark the current phase with an arrow. Use checkboxes:

```
## Scout - Setup Progress

### Phase 1: Local Setup  <- current
- [ ] Configure environment variables (.env)
- [ ] Add your first open role (/add-job)
- [ ] Run a candidate through /interview-candidate
- [ ] Install plugins (agent-dev, trinity, utilities)

### Phase 2: Trinity Deployment
- [ ] Deploy to Trinity (/trinity:onboard)
- [ ] Run a skill remotely via mcp__trinity__chat_with_agent

### Phase 3: Schedules
- [ ] Declare scheduled tasks in template.yaml (schedules:)
- [ ] Verify first scheduled execution

**Progress: 0/8 complete**
```

### Step 3: Guide Next Step

Identify the first incomplete step in the current phase and guide the user:

**For `env_configured`:**
- Check if `.env` exists. If not: `cp .env.example .env` then fill in values.
- Required: `TRINITY_URL`, `TRINITY_API_KEY` (for shared candidate channels + deploy). Optional: `DEFAULT_HIRING_MANAGER_EMAIL`, `RESUME_PARSER_API_KEY`.
- After the user confirms, mark done.

**For `first_job_added`:**
- Tell the user to run `/add-job` and capture their first open role (spec + scorecard + interview guide).
- After a `jobs/[slug]/` folder exists, mark done.

**For `first_skill_run`:**
- Tell the user to run `/interview-candidate` against the role they just added.
- After a `candidates/[slug]/interview.md` exists, mark done.

**For `plugins_installed`:**
- Run each install command via Bash, note successes/failures:
  ```
  /plugin install agent-dev@abilityai
  /plugin install trinity@abilityai
  /plugin install utilities@abilityai
  ```
- After all attempted, mark done.

**For `onboarded` (Trinity phase):**
- Guide the user to run `/trinity:onboard`. After completion, mark done and advance phase.

**For `first_remote_run`:**
- Tell the user to run `mcp__trinity__chat_with_agent` with the agent name and a skill. After completion, mark done and advance phase.

**For `schedules_configured`:**
- Recommended schedules live in `template.yaml` (`schedules:`): the daily pipeline digest and the dashboard refresh. Deploying with `/trinity:onboard` reconciles them. Toggle on/off live with `mcp__trinity__toggle_agent_schedule`.
- After completion, mark done.

**For `first_scheduled_run`:**
- Tell the user to check `mcp__trinity__get_schedule_executions` for execution confirmation. After verified, mark done.

### Step 4: Update State

After each step is completed, update `onboarding.json`: set the step's `done` to `true`. If all steps in the current phase are done, advance `phase`. If all phases complete, congratulate the user.

### Step 5: Phase Transitions

**Local -> Trinity:**
```
## Local Setup Complete!

Scout is configured and working locally - you have a role loaded and have run a candidate through an interview.

Ready for the next level? Trinity gives you:
- Shared candidate channels (real conversations with candidates)
- Remote execution (run screens from anywhere)
- Scheduling (daily pipeline digests)

Run /onboarding again when you're ready to set up Trinity.
```

**Trinity -> Schedules:**
```
## Trinity Deployment Complete!

Scout is live on Trinity. Now let's set up automation.

Run /onboarding to configure scheduled tasks.
```

**All Complete:**
```
## Onboarding Complete!

Scout is fully set up:
- Local environment configured
- Deployed to Trinity
- Schedules running

You're all set. The onboarding.json file can be kept as a record or deleted.
```

## Outputs

- Updated `onboarding.json` with progress
- Step-by-step guidance for the current task
- Phase transition messages at milestones
