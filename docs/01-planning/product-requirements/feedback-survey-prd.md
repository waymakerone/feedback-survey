# Feedback & NPS Survey — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

Every company that cares about customer satisfaction eventually pays for a survey tool. The workflow is universal: create a set of questions, share a link, collect responses, and look at the results. Net Promoter Score (NPS) is the gold standard metric — one question ("How likely are you to recommend us to a friend or colleague?") on a 0-10 scale — yet tools like Delighted, Typeform, and SurveyMonkey charge $25-100/month for what amounts to storing a number and doing basic arithmetic on it.

CSAT (Customer Satisfaction Score) is equally simple: "How satisfied are you?" on a 1-5 scale. The calculation is the percentage of respondents who answered 4 or 5. Custom surveys are just a list of questions with typed answers. None of this requires a standalone SaaS tool with its own login, its own contact list, and its own analytics silo.

This blueprint builds a feedback and survey tool as a WaymakerOS app. Surveys, questions, responses, and answers live in Commander Tables (the same database that holds tasks, contacts, and deals). Respondent emails can link to Commander Contacts for a unified customer view. The app is the survey builder, the public survey page, and the analytics layer — Commander is the data layer. The result is a survey tool that's part of the operating system, not another disconnected tool.

## Goals

1. **Survey builder** — Create NPS, CSAT, or custom surveys with multiple question types
2. **Public survey link** — Respondents fill out surveys via a clean URL with no login required
3. **Response collection** — Store every response and answer in structured tables
4. **NPS and CSAT calculation** — Automatic scoring with promoter/passive/detractor classification
5. **Sentiment trends** — Track NPS and response rates over time to spot changes
6. **Respondent management** — Optionally link survey respondents to Commander Contacts

## Non-Goals

- This is NOT a full marketing automation platform — no drip campaigns or audience segmentation
- This is NOT an A/B testing tool — no variant splitting or statistical significance testing
- This is NOT a form builder for internal workflows — this is for external feedback collection
- This is NOT a review aggregator — no Google Reviews, Trustpilot, or social media integrations
- This is NOT a real-time polling tool — no live audience voting or event polling

## Data Model

### Core Objects

**Survey** — A questionnaire that can be shared with respondents.
- Core fields: title, description, survey_type (nps/csat/custom), status (draft/active/paused/closed)
- Public access: slug (unique, for public URL), is_anonymous (boolean)
- Content: welcome_message, thank_you_message
- Tracking: response_count, published_at, closed_at
- Ownership: created_by (Clerk user ID)

**Question** — A single question within a survey.
- Core fields: question_text, question_type, is_required, sort_order
- Question types: nps_score (0-10 scale), rating_1_5 (1-5 stars), rating_1_10 (1-10 scale), text (free text), single_choice (one option from a list), multiple_choice (many options from a list), yes_no (boolean)
- Options: options (jsonb — for choice questions: [{label, value}])

**Response** — One person's submission of a survey.
- Core fields: respondent_email (nullable if anonymous), respondent_name (nullable), submitted_at
- Linking: commander_contact_id (nullable — FK to Commander Contacts)

**Answer** — One answer to one question within a response.
- Core fields: answer_value (text — stores the answer: number as string, text, selected option value)

### Tables Schema (Commander Tables)

```
survey_surveys
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── title (text, required)
├── description (text, nullable)
├── survey_type (text: nps, csat, custom)
├── status (text: draft, active, paused, closed)
├── slug (text, unique — for public URL)
├── welcome_message (text, nullable)
├── thank_you_message (text, nullable)
├── is_anonymous (boolean, default false)
├── response_count (integer, default 0)
├── created_by (text, Clerk user ID)
├── published_at (timestamptz, nullable)
├── closed_at (timestamptz, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

survey_questions
├── id (uuid, PK)
├── survey_id (uuid, FK → survey_surveys)
├── question_text (text, required)
├── question_type (text: nps_score, rating_1_5, rating_1_10, text, single_choice, multiple_choice, yes_no)
├── options (jsonb, nullable — [{label: string, value: string}])
├── is_required (boolean, default true)
├── sort_order (integer, required)
└── created_at (timestamptz)

survey_responses
├── id (uuid, PK)
├── survey_id (uuid, FK → survey_surveys)
├── respondent_email (text, nullable — null if anonymous)
├── respondent_name (text, nullable)
├── commander_contact_id (uuid, nullable — FK to Commander Contacts)
├── submitted_at (timestamptz, required)
└── created_at (timestamptz)

survey_answers
├── id (uuid, PK)
├── response_id (uuid, FK → survey_responses)
├── question_id (uuid, FK → survey_questions)
├── answer_value (text — number as string, free text, or selected option value)
└── created_at (timestamptz)
```

### NPS Calculation

Net Promoter Score is calculated from responses to a question with `question_type = 'nps_score'`:

| Score | Classification | Colour |
|-------|---------------|--------|
| 9-10 | Promoter | Green `#059669` |
| 7-8 | Passive | Yellow `#D97706` |
| 0-6 | Detractor | Red `#DC2626` |

**NPS = % Promoters - % Detractors**

- Range: -100 (all detractors) to +100 (all promoters)
- Example: 60 responses → 30 promoters (50%), 15 passives (25%), 15 detractors (25%) → NPS = 50 - 25 = **+25**

### CSAT Calculation

Customer Satisfaction Score is calculated from responses to a question with `question_type = 'rating_1_5'`:

**CSAT = (Number of 4 and 5 responses / Total responses) x 100**

- Range: 0% to 100%
- Example: 50 responses → 35 rated 4 or 5 → CSAT = 70%

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All survey data | Tables | `commander-table-operations` → CRUD on survey_surveys, survey_questions, survey_responses, survey_answers |
| Respondent linking | Contacts | Match respondent_email to Commander Contact, store commander_contact_id |
| Survey metrics | Metrics | Dashboard queries: NPS score, CSAT score, response rate, trend over time |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete survey and feedback management: survey builder, public survey page (no auth for respondents), response collection, NPS/CSAT calculation, sentiment trends, and respondent management. All data lives in Commander Tables.

The app has two audiences:
1. **Admin (authenticated)** — Creates surveys, views results, manages responses. Requires Clerk auth.
2. **Respondent (public)** — Fills out a survey via a shared link. No auth required.

### Key Views

**Admin Views (authenticated):**

1. **Survey List** (`/`) — Home page. Grid/list of all surveys with title, type badge (NPS/CSAT/Custom), status badge, response count, latest NPS or CSAT score, created date. "New Survey" button.

2. **Survey Builder** (`/surveys/:id/edit`) — Build a survey: title, description, welcome message, thank you message, survey type, anonymous toggle. Add/remove/reorder questions. Each question has: text, type selector, options (for choice types), required toggle. NPS and CSAT presets auto-add the standard question.

3. **Survey Results** (`/surveys/:id/results`) — Analytics for one survey: NPS gauge or CSAT percentage, promoter/passive/detractor breakdown (for NPS), response count, response rate over time, individual responses list, text answer aggregation, rating distribution histograms.

4. **Dashboard** (`/dashboard`) — Active surveys count, latest NPS score (from most recent NPS survey), total responses this month, NPS trend sparkline, recent responses.

**Public Views (no auth):**

5. **Survey Page** (`/s/:slug`) — Clean, branded page showing one question at a time with a progress bar. Respondent optionally enters name and email (unless anonymous). Submits answers. Thank you page on completion.

### User Flow

1. Admin creates a new NPS survey → "Q1 2026 NPS Survey"
2. Chooses NPS preset → standard NPS question auto-added: "How likely are you to recommend us to a friend or colleague?"
3. Optionally adds follow-up questions: "What's the main reason for your score?" (text), "Which product do you use most?" (single choice)
4. Publishes survey → status changes to active, gets a public URL
5. Shares the link with customers via email, Slack, or website
6. Customer opens link → sees clean survey page → rates 0-10 → answers follow-ups → submits
7. Response stored in Commander Tables, response_count incremented
8. Admin views results: NPS gauge shows +42, 45% promoters, 30% passives, 25% detractors
9. Admin drills into text responses to read qualitative feedback
10. Over months, NPS trend shows improvement from +25 to +42

## Scope

### Phase 1 (MVP) — Builder & Responses

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: survey_surveys, survey_questions, survey_responses, survey_answers
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Survey list page with type and status badges
- [ ] Survey builder: create/edit survey with title, description, type, messages
- [ ] Question builder: add, edit, remove, reorder questions
- [ ] Question types: nps_score (0-10), rating_1_5 (stars), rating_1_10, text, single_choice, multiple_choice, yes_no
- [ ] NPS preset: auto-add "How likely are you to recommend us?" question
- [ ] CSAT preset: auto-add "How satisfied are you with our service?" question
- [ ] Publish/pause/close survey status management
- [ ] Public survey page: clean layout, one question at a time with progress bar, no auth required
- [ ] Response submission: store response + answers in tables, increment response_count
- [ ] Response list: table of responses with timestamp, respondent info, answer preview

### Phase 2 — Analysis & NPS

- [ ] NPS gauge chart (-100 to +100 scale)
- [ ] Promoter/passive/detractor count and percentage bars (green/yellow/red)
- [ ] CSAT score display (percentage with visual indicator)
- [ ] Response detail view: all answers for one respondent
- [ ] Text answer aggregation: list with search/filter
- [ ] Rating distribution histograms (bar chart per question showing distribution of scores)
- [ ] Filter responses by date range
- [ ] Response count summary stats

### Phase 3 — Trends & Export

- [ ] NPS trend line chart (monthly, last 12 months)
- [ ] Response rate over time (responses per day/week/month)
- [ ] Survey comparison table (multiple surveys side by side: NPS, response count, CSAT)
- [ ] CSV export (one row per response, columns per question)
- [ ] Link respondent email to Commander Contact (auto-match or manual)
- [ ] Response filtering and search (by email, name, score range, date)

### Phase 4 — Distribution & Polish

- [ ] Shareable link with social preview (og:title, og:description, og:image)
- [ ] Email distribution: compose message + send survey link to contact list or CSV email upload
- [ ] Survey templates: 1-click NPS, 1-click CSAT (create survey with preset questions in one action)
- [ ] Auto-close rules: close after X responses or after a date
- [ ] Dashboard: active surveys, latest NPS score, total responses, trend sparkline
- [ ] Mobile-responsive: survey page must be beautiful on phone (critical — many respondents are on mobile)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Conditional logic (show question B only if question A answer is X)
- Multi-language survey translations
- White-label or custom domain for survey pages
- Payment collection within surveys
- File upload questions (attachments from respondents)
- Real-time collaboration on survey editing
- Integration with external email marketing tools (Mailchimp, SendGrid)

## Success Criteria

| Metric | Target |
|--------|--------|
| Survey creation | < 2 minutes to create and publish an NPS survey |
| Public survey completion | < 60 seconds for respondent to complete NPS survey |
| NPS calculation | Accurate NPS score displayed within 1 second of viewing results |
| Response storage | 100% of submissions stored with all answers |
| Public page load | < 2 seconds on mobile |
| Build time (with AI) | < 3 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- (Optional) Commander Contacts for respondent linking
- (Optional) Commander Metrics for dashboard queries
- Public-facing edge function endpoint for unauthenticated survey submissions

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Spam submissions on public surveys | Medium | Medium | Rate limiting on public endpoint; optional CAPTCHA; email verification |
| Large response volumes | Low | Low | Pagination on response list; aggregation queries for analytics |
| Public page performance | Medium | High | Minimal JS, static-like page, CDN caching for survey definition |
| NPS calculation edge cases | Low | Low | Handle zero responses gracefully; minimum response threshold for display |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — admin side internal, survey page is public (no auth)**
- [x] Anonymous surveys? **Yes — optional toggle per survey**
- [x] Question branching/logic? **Out of scope — linear surveys only**
- [ ] CAPTCHA for public surveys? **Optional — consider for Phase 4 if spam is an issue**
