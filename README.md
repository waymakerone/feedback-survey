# Feedback & NPS Survey

A complete survey and NPS tool built on WaymakerOS. Create surveys, share a public link, collect responses, calculate NPS and CSAT scores, and track customer sentiment over time — all integrated with Commander Tables and Contacts.

## What You Get

- **Survey Builder** — Create NPS, CSAT, or custom surveys with multiple question types (rating scales, text, single/multiple choice, yes/no)
- **Public Survey Link** — Share a clean URL with respondents — no login needed to fill out a survey
- **Response Collection** — Responses stored in Commander Tables with timestamps and optional respondent details
- **NPS Score Calculation** — Automatic Promoter/Passive/Detractor classification with NPS gauge (-100 to +100)
- **Sentiment Trends Over Time** — Monthly NPS trend line, response rate tracking, survey comparison
- **Respondent Management** — Link survey respondents to Commander Contacts for a unified customer view

## Commander Tools Used

| Tool | How the Feedback Survey Uses It |
|------|------|
| **Tables** | All survey data (surveys, questions, responses, answers) |
| **Contacts** | Link respondent emails to existing contacts |
| **Metrics** | NPS score, CSAT score, response rate, sentiment trends |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 2-3 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Builder & Responses | App scaffold, schema, survey CRUD, question types, NPS/CSAT presets, public survey page, response collection |
| 2 — Analysis & NPS | NPS gauge chart, promoter/passive/detractor breakdown, CSAT score, response detail, rating histograms |
| 3 — Trends & Export | NPS trend over time, response rate tracking, survey comparison, CSV export, Contact linking |
| 4 — Distribution & Polish | Shareable link with preview, email distribution, survey templates, auto-close rules, dashboard, mobile responsive |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- (Optional) Commander Contacts for respondent linking
