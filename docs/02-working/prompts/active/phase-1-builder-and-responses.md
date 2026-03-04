---
sync:
  type: doc
  layer: Feedback Survey
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Builder & Responses

**Goal:** App scaffold with auth, data schema, survey CRUD, question builder with all types, NPS/CSAT presets, a public survey page (no auth for respondents), response collection, and a response list.

**PRD Reference:** `docs/01-planning/product-requirements/feedback-survey-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/surveys/:id/edit`, `/surveys/:id/results`, `/dashboard`, `/s/:slug` (public)
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/public-api.ts` — Unauthenticated fetch helper for public survey submission
- `src/lib/types.ts` — TypeScript interfaces for Survey, Question, Response, Answer
- `src/lib/nps.ts` — NPS and CSAT calculation utilities
- `src/index.css` — Tailwind base + design tokens

**Auth pattern (admin):**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'survey_surveys', filters: {} } }),
})
```

**Public submission (no auth):**
```typescript
// Public survey page — NO Bearer token
const res = await fetch(`${SUPABASE_URL}/functions/v1/survey-public-submit`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    survey_slug: slug,
    respondent_email: email,  // nullable
    respondent_name: name,    // nullable
    answers: [
      { question_id: 'uuid', answer_value: '9' },
      { question_id: 'uuid', answer_value: 'Great product!' },
    ],
  }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**survey_surveys:**

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK |
| organization_id | text | Clerk org ID |
| title | text | Required |
| description | text | Nullable |
| survey_type | text | `nps`, `csat`, `custom` |
| status | text | `draft`, `active`, `paused`, `closed` |
| slug | text | Unique, for public URL |
| welcome_message | text | Nullable — shown before first question |
| thank_you_message | text | Nullable — shown after submission |
| is_anonymous | boolean | Default false |
| response_count | integer | Default 0 |
| created_by | text | Clerk user ID |
| published_at | timestamptz | Nullable |
| closed_at | timestamptz | Nullable |
| created_at | timestamptz | Auto |
| updated_at | timestamptz | Auto |

**survey_questions:**

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK |
| survey_id | uuid | FK → survey_surveys |
| question_text | text | Required |
| question_type | text | `nps_score`, `rating_1_5`, `rating_1_10`, `text`, `single_choice`, `multiple_choice`, `yes_no` |
| options | jsonb | Nullable — `[{label: string, value: string}]` for choice types |
| is_required | boolean | Default true |
| sort_order | integer | Required |
| created_at | timestamptz | Auto |

**survey_responses:**

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK |
| survey_id | uuid | FK → survey_surveys |
| respondent_email | text | Nullable if anonymous |
| respondent_name | text | Nullable |
| commander_contact_id | uuid | Nullable — FK to Contacts |
| submitted_at | timestamptz | Required |
| created_at | timestamptz | Auto |

**survey_answers:**

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK |
| response_id | uuid | FK → survey_responses |
| question_id | uuid | FK → survey_questions |
| answer_value | text | Number as string, text, or selected option value |
| created_at | timestamptz | Auto |

### 3. API Layer

Create service modules for each entity:

```
src/services/
├── surveys.ts       — list, get, create, update, delete, publish, pause, close
├── questions.ts     — list, get, create, update, delete, reorder
├── responses.ts     — list, get (with answers), count
└── publicSubmit.ts  — submit response (unauthenticated)
```

All admin table operations go through `commander-table-operations` edge function with the appropriate table name and action.

Public submissions need a dedicated edge function or an unauthenticated endpoint that:
1. Validates the survey slug exists and status is `active`
2. Validates all required questions have answers
3. Creates a `survey_responses` record
4. Creates `survey_answers` records for each answer
5. Increments `response_count` on the survey

### 4. Survey List (/)

The home page. A grid of survey cards with summary info and quick actions.

**Card layout (each survey):**
- Title (prominent)
- Type badge: NPS (teal), CSAT (blue), Custom (grey)
- Status badge: Draft (grey), Active (green), Paused (yellow), Closed (red)
- Response count: "42 responses"
- Created date
- Quick actions: Edit, View Results, Copy Link (if active)

**Actions:**
- "New Survey" button → opens create survey flow
- Click card → navigate to survey results (if active/closed) or builder (if draft)

**Empty state:** "No surveys yet. Create your first survey to start collecting feedback." with New Survey button.

### 5. Survey Builder (/surveys/:id/edit)

Full survey editor with question management.

**Survey settings (top section):**
- Title (text input, required)
- Description (textarea, optional)
- Survey type selector: NPS, CSAT, Custom (radio buttons or tabs)
- Welcome message (textarea, optional — shown before first question)
- Thank you message (textarea, optional — shown after submission)
- Anonymous toggle (checkbox: "Allow anonymous responses — don't ask for name or email")

**NPS preset (when type = NPS):**
- Auto-add question: "How likely are you to recommend us to a friend or colleague?"
- Type: nps_score (0-10 scale)
- Required: true
- This question cannot be deleted (it IS the NPS question), but text can be edited
- User can add additional follow-up questions below

**CSAT preset (when type = CSAT):**
- Auto-add question: "How satisfied are you with our service?"
- Type: rating_1_5 (1-5 stars)
- Required: true
- Same rules as NPS preset

**Question list (main section):**
- Draggable list of questions (drag handle on left)
- Each question card shows: question text, type badge, required indicator
- Click to expand/edit inline
- "Add Question" button at bottom

**Question editor (expanded):**
- Question text (text input, required)
- Question type selector (dropdown):
  - `nps_score` — "NPS (0-10 scale)" — renders 0-10 number buttons
  - `rating_1_5` — "Rating (1-5 stars)" — renders 5 star icons
  - `rating_1_10` — "Rating (1-10 scale)" — renders 1-10 number buttons
  - `text` — "Free text" — renders textarea
  - `single_choice` — "Single choice" — renders radio buttons
  - `multiple_choice` — "Multiple choice" — renders checkboxes
  - `yes_no` — "Yes / No" — renders two buttons
- Options editor (visible for single_choice and multiple_choice):
  - List of options with label + value inputs
  - "Add Option" button
  - Drag to reorder options
  - Delete option (X button)
- Required toggle
- Delete question button (with confirmation)

**Preview panel (right side or toggle):**
- Live preview of how the survey looks to respondents
- Updates as admin edits questions

**Actions:**
- "Save Draft" — saves without publishing
- "Publish" — sets status to active, generates slug, records published_at
- "Back to Surveys" — navigate to list

### 6. Slug Generation

When a survey is published, generate a unique slug for the public URL.

**Rules:**
- Lowercase, alphanumeric + hyphens
- Derived from title: "Q1 2026 NPS Survey" → `q1-2026-nps-survey`
- If slug exists, append a random 4-character suffix: `q1-2026-nps-survey-a3f2`
- Slug is editable by admin (with uniqueness validation)

### 7. Public Survey Page (/s/:slug)

The respondent-facing survey page. Clean, focused, no navigation chrome. NO authentication required.

**Layout:**
- Centered container, max-width 640px
- Organization branding (name from survey org)
- Progress bar at top (question X of Y)

**Flow:**
1. **Welcome screen** (if welcome_message is set):
   - Survey title
   - Welcome message
   - "Start" button
2. **Respondent info** (if survey is NOT anonymous):
   - Name (text input, optional)
   - Email (text input, optional but encouraged: "Enter your email so we can follow up")
   - "Continue" button
3. **Questions — one at a time:**
   - Question text (large, clear)
   - Answer input (depends on question_type — see below)
   - "Next" button (disabled until required question answered)
   - "Back" button (to go to previous question)
   - Progress bar updates
4. **Thank you screen:**
   - Thank you message (or default: "Thank you for your feedback!")
   - Option to close or return to start

**Question renderers:**

**nps_score (0-10):**
- Row of 11 buttons labeled 0 through 10
- Left label: "Not at all likely"
- Right label: "Extremely likely"
- Selected button highlighted in teal
- Below: classification text updates as user selects (0-6: "Detractor", 7-8: "Passive", 9-10: "Promoter") — or omit this to avoid biasing the respondent

**rating_1_5 (stars):**
- 5 star icons in a row
- Click to select rating (1-5)
- Stars fill from left: 3 selected = first 3 stars filled
- Hover effect: stars light up as cursor moves

**rating_1_10 (scale):**
- Row of 10 buttons labeled 1 through 10
- Selected button highlighted

**text:**
- Textarea, 3-4 rows
- Character count indicator (optional)
- Placeholder: "Share your thoughts..."

**single_choice:**
- Radio button list with option labels
- Click to select one

**multiple_choice:**
- Checkbox list with option labels
- Click to select multiple

**yes_no:**
- Two large buttons: "Yes" and "No"
- Selected button highlighted

**On submit:**
1. Collect all answers
2. POST to public submission endpoint (no auth)
3. Show loading state
4. On success: show thank you screen
5. On error: show friendly error message with retry button

**Design for public page:**
- Background: `#F9FAFB` (light grey)
- Card: white, rounded corners, subtle shadow
- Primary button: teal `#0D9488`
- Progress bar: teal fill on grey track
- Text: `#111827` (near-black)
- Font: Geist
- Mobile-first: works beautifully on phone screens

### 8. Response List (/surveys/:id/results — initial version)

A table of all responses for a survey. (Analytics come in Phase 2.)

**Table columns:**
- Submitted at (datetime, sortable, newest first)
- Respondent name (or "Anonymous")
- Respondent email (or "—")
- Answer preview (first question's answer, truncated)
- Response count badge

**Actions:**
- Click row → view full response detail (all answers)
- Pagination (20 per page)

**Summary bar at top:**
- Total responses
- Latest response time
- Survey status badge

### 9. Design Tokens

Use a clean, survey-focused design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#0D9488` (teal) — primary buttons, links, active states, progress bar
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, public page background
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Promoter Green: `#059669` — NPS 9-10 indicators
- Passive Yellow: `#D97706` — NPS 7-8 indicators
- Detractor Red: `#DC2626` — NPS 0-6 indicators
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required for admin pages)
- [ ] Survey list shows all surveys with type and status badges
- [ ] Create survey with title, description, type, messages, and anonymous toggle
- [ ] NPS preset auto-adds the standard NPS question
- [ ] CSAT preset auto-adds the standard CSAT question
- [ ] Add questions with all 7 question types
- [ ] Choice questions support adding/removing/reordering options
- [ ] Drag to reorder questions
- [ ] Edit and delete questions
- [ ] Publish survey generates a unique slug
- [ ] Public survey page loads WITHOUT authentication
- [ ] Public page shows one question at a time with progress bar
- [ ] All 7 question type renderers display correctly
- [ ] NPS 0-10 buttons render with "Not at all likely" and "Extremely likely" labels
- [ ] Rating 1-5 renders as clickable stars
- [ ] Required question validation prevents skipping
- [ ] Respondent info collected (name/email) unless anonymous
- [ ] Response submission stores response + all answers in tables
- [ ] response_count incremented on survey after submission
- [ ] Thank you screen shown after submission
- [ ] Response list shows all submissions with timestamp and preview
- [ ] Click response shows full answer detail
- [ ] Empty states for survey list and response list
- [ ] Mobile-responsive: public survey page works on phone
