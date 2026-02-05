# LifeOS Agent (n8n MVP Blueprint)

## Goal
Build a first working version of the **LifeOS Agent** using **n8n** as the orchestration layer and an LLM for reasoning. The MVP focuses on:

- Life system setup (career, money, skills, health)
- Weekly planning and execution loop
- Drift/burnout detection
- Reflection + course correction

## MVP Architecture

### 1) Data Store (Single Source of Truth)
Pick one:
- **Postgres** (recommended for scalability)
- **Notion** (fast prototyping)
- **Airtable** (friendly UI)

**Core tables/collections:**
- `users` — profile, constraints, risk tolerance, energy baseline
- `goals` — long-term goals and priorities
- `paths` — 2–3 life paths (and chosen path)
- `weekly_plans` — weekly objectives and actions
- `checkins` — midweek updates, mood, energy
- `reflections` — weekly retrospectives
- `alerts` — drift/burnout flags

### 2) LLM Reasoning Layer
Use OpenAI (or equivalent) via n8n HTTP Request/LLM node.

**Primary prompts:**
- **Life Mapping:** convert interests + constraints into 2–3 viable life paths
- **Planner:** break chosen path into weekly plan
- **Monitor:** detect drift/burnout patterns
- **Intervention:** generate reflection prompts + course correction

### 3) n8n Orchestration
n8n handles scheduling, storage, and notifications.

**Key flows:**
1. **Onboarding Flow**
2. **Weekly Planning Flow**
3. **Midweek Check-in Flow**
4. **Weekly Review Flow**

---

## Step-by-Step Workflows (n8n)

### A) Onboarding Flow
**Trigger:** Manual start or onboarding form submit

**Steps:**
1. Capture user inputs (interests, constraints, time, energy, goals)
2. Store in `users`
3. LLM generates 2–3 life paths
4. Store in `paths`
5. User chooses one path
6. Confirm the chosen path

**Output:** A life path + baseline profile

---

### B) Weekly Planning Flow
**Trigger:** Scheduled (Sunday morning)

**Steps:**
1. Fetch last week’s outcomes + current goals
2. LLM generates weekly objectives + 3–5 actions
3. Store in `weekly_plans`
4. Notify user (email/Discord/Slack)

**Output:** Weekly plan + action list

---

### C) Midweek Check-in Flow
**Trigger:** Scheduled (Wednesday)

**Steps:**
1. Ask user for check-in (progress, energy, blockers)
2. Store in `checkins`
3. LLM evaluates drift/burnout
4. If drift detected → create `alert`
5. Trigger reflection prompt

**Output:** Drift flags + reflection questions

---

### D) Weekly Review Flow
**Trigger:** Scheduled (Saturday evening)

**Steps:**
1. Collect weekly completion + mood
2. Store in `reflections`
3. LLM suggests adjustments
4. Update goals or constraints if needed

**Output:** Updated plan + adaptive changes

---

## Example LLM Prompt (Planner)
```
You are a LifeOS planning agent. The user has these goals and constraints:
- Goals: {goals}
- Path: {chosen_path}
- Constraints: {constraints}
- Energy: {energy}

Create a 1-week plan with:
- 3 objectives
- 3–5 actionable tasks per objective
- Each task must be <60 minutes
```

---

## MVP Tech Stack
- **n8n** for orchestration
- **Postgres/Notion** for storage
- **OpenAI API** for reasoning
- **Slack/Discord/Email** for user communication

---

## n8n Project Files
The repo now includes ready-to-import n8n workflow exports and setup notes:

- `n8n/README.md` — import steps, credentials, and suggested schema
- `n8n/flows/lifeos_onboarding.json`
- `n8n/flows/lifeos_weekly_planning.json`
- `n8n/flows/lifeos_midweek_checkin.json`
- `n8n/flows/lifeos_weekly_review.json`

These provide a full MVP implementation of onboarding, weekly planning, midweek check-ins, and weekly reviews in n8n. Import the files and replace the placeholder credentials/queries with your own environment values.

---

## Future Enhancements
- Automatic habit tracking
- Progressive goal optimization
- Integration with calendars and task managers
- Adaptive energy/burnout forecasting
- Multi-agent collaboration (career + money + health)

---

## Next Step
If you want, we can convert this into a **full n8n flow export** and working prompt templates, plus a minimal database schema.
