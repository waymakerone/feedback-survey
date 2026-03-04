# Feedback & NPS Survey

Create surveys, collect NPS scores, and track customer sentiment over time — powered by Commander Tables and Contacts.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) — admin side only |
| Data | Commander Tables (Supabase PostgreSQL) |
| Contacts | Commander Contacts (link respondents) |
| Charts | recharts |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, NPS calculation, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Builder & Responses | `docs/02-working/prompts/active/phase-1-builder-and-responses.md` | todo |
| 2 — Analysis & NPS | `docs/02-working/prompts/active/phase-2-analysis-and-nps.md` | todo |
| 3 — Trends & Export | `docs/02-working/prompts/active/phase-3-trends-and-export.md` | todo |
| 4 — Distribution & Polish | `docs/02-working/prompts/active/phase-4-distribution-and-polish.md` | todo |

## Data Model (Quick Reference)

```
survey_surveys ──< survey_questions
     │
survey_responses ──< survey_answers ──> survey_questions
     │
     └── commander_contact_id (optional link to Contacts)
```

- **Survey** defines the questionnaire — title, type (NPS/CSAT/custom), status, public slug
- **Question** belongs to a survey — question text, type (nps_score, rating, text, choice), sort order
- **Response** is one person's submission — email, name, optional Contact link, timestamp
- **Answer** is one answer to one question within a response — stores the value as text

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All survey data | Tables | `commander-table-operations` → CRUD |
| Respondent linking | Contacts | Match respondent email to Commander Contact |
| Survey metrics | Metrics | Dashboard queries (NPS score, response rate, trends) |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls (admin side)
- **Public survey pages require NO authentication** — respondents just open a link and fill it out
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Public survey submission uses an unauthenticated edge function endpoint
- NPS calculation: Promoters (9-10) minus Detractors (0-6), Passives (7-8) excluded
- CSAT calculation: percentage of responses that are 4 or 5 out of 5
- Design tokens: Teal `#0D9488` primary, Green `#059669` promoters (9-10), Yellow `#D97706` passives (7-8), Red `#DC2626` detractors (0-6)
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/feedback-survey-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Contacts API | `commander-contact-operations` → match respondent email |
| Public survey | Unauthenticated endpoint — no Bearer token required |
