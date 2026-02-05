# LifeOS Agent n8n Project

This folder contains ready-to-import **n8n workflow exports** that implement the LifeOS Agent MVP as four automated flows: onboarding, weekly planning, midweek check-ins, and weekly reviews.

## What's Included

- `flows/lifeos_onboarding.json`
- `flows/lifeos_weekly_planning.json`
- `flows/lifeos_midweek_checkin.json`
- `flows/lifeos_weekly_review.json`

Each workflow uses standard n8n nodes and placeholders you can customize:
- **Webhook** (for onboarding + user input)
- **Cron** (scheduled weekly routines)
- **HTTP Request** (LLM calls)
- **Postgres** (or replace with Notion/Airtable)
- **Email/Slack** (user communication)

> Note: These exports are intentionally minimal and include placeholder credentials. Replace them with your own n8n credentials.

## Quick Start

1. **Import workflows** into n8n:
   - In n8n, go to *Workflows → Import from file*.
   - Import each file from the `flows/` directory.

2. **Set credentials**:
   - `OPENAI_API_KEY` (for HTTP Request → OpenAI)
   - `POSTGRES` (or replace with Notion/Airtable nodes)
   - `EMAIL` or `SLACK` nodes

3. **Update node values**:
   - Replace `{{ $json.userId }}`/`{{ $json.email }}` placeholders with your real schema.
   - Adjust schedule times for your timezone.

4. **Activate flows** when ready.

## Suggested Data Schema (Postgres)

```sql
create table users (
  id uuid primary key,
  email text,
  name text,
  interests text,
  constraints text,
  risk_tolerance text,
  energy_baseline text,
  created_at timestamptz default now()
);

create table goals (
  id uuid primary key,
  user_id uuid references users(id),
  title text,
  priority int,
  created_at timestamptz default now()
);

create table paths (
  id uuid primary key,
  user_id uuid references users(id),
  summary text,
  chosen boolean default false,
  created_at timestamptz default now()
);

create table weekly_plans (
  id uuid primary key,
  user_id uuid references users(id),
  plan_json jsonb,
  week_start date,
  created_at timestamptz default now()
);

create table checkins (
  id uuid primary key,
  user_id uuid references users(id),
  progress text,
  energy text,
  blockers text,
  created_at timestamptz default now()
);

create table reflections (
  id uuid primary key,
  user_id uuid references users(id),
  reflection text,
  created_at timestamptz default now()
);

create table alerts (
  id uuid primary key,
  user_id uuid references users(id),
  alert_type text,
  details text,
  created_at timestamptz default now()
);
```

## Notes
- If you want a **single multi-workflow project export**, I can add that as well.
- If you prefer **Notion or Airtable**, swap the Postgres nodes accordingly.
