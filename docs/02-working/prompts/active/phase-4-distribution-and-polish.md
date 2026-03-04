---
sync:
  type: doc
  layer: Feedback Survey
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-trends-and-export"]
  started_at: null
  completed_at: null
---

# Phase 4: Distribution & Polish

**Goal:** Shareable link with social preview, email distribution to contacts, 1-click survey templates, auto-close rules, a dashboard pulling together all survey data, mobile-responsive layouts (especially the public survey page), and deploy-ready configuration.

**PRD Reference:** `docs/01-planning/product-requirements/feedback-survey-prd.md` — Phase 4

---

## What to Build

### 1. Shareable Link with Social Preview

When someone shares the survey link on Slack, Teams, LinkedIn, or social media, show a rich preview.

**Meta tags on public survey page (`/s/:slug`):**
```html
<meta property="og:title" content="Q1 2026 NPS Survey — {Organization Name}" />
<meta property="og:description" content="We'd love your feedback. Take 2 minutes to share your thoughts." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://{host}/s/{slug}" />
<meta property="og:image" content="https://{host}/og-survey-preview.png" />
<meta name="twitter:card" content="summary_large_image" />
```

**OG image:**
- Generate a static or dynamic OG image showing the survey title and organization name
- Simple approach: a branded template image with the survey title rendered on it
- Or: use a static generic image that says "Share your feedback"

**Copy link button:**
- On survey builder and results page: "Copy Link" button
- Copies the full public URL to clipboard
- Toast: "Survey link copied to clipboard"

### 2. Email Distribution

Send the survey link to a list of contacts via email.

**Distribution flow:**
1. On survey results or builder page: "Send Survey" button
2. Opens distribution modal:
   - **Option A: Commander Contacts** — Select contacts from Commander Contact list (search + multi-select)
   - **Option B: CSV Upload** — Upload a CSV with email addresses (one column: email)
   - **Option C: Manual entry** — Paste email addresses (comma or newline separated)
3. Compose message:
   - Subject line (text input, default: "We'd love your feedback — {Survey Title}")
   - Message body (textarea, default template with survey link placeholder `{{survey_link}}`)
   - Preview: show rendered email with the actual survey link
4. "Send" button → sends via email delivery (edge function or Journeys)

**Email template:**
```
Hi {name},

{custom_message}

Take the survey: {survey_link}

It takes less than 2 minutes.

Thank you,
{organization_name}
```

**Tracking:**
- Record which emails were sent (store in a `survey_distributions` table or jsonb on survey)
- Show "Sent to X recipients" count on survey results
- Track opens/clicks if the email delivery system supports it (optional)

**Implementation notes:**
- Use Commander Journeys if available, or a simple email edge function
- If email delivery is not yet available, implement the UI but show "Email delivery coming soon" and allow copying the email list + message for manual sending

### 3. Survey Templates

1-click creation of common survey types.

**Template buttons on "New Survey" page or modal:**

**Quick NPS:**
- Creates survey with:
  - Title: "NPS Survey — {Month} {Year}"
  - Type: nps
  - Question 1: "How likely are you to recommend us to a friend or colleague?" (nps_score, required)
  - Question 2: "What's the primary reason for your score?" (text, optional)
  - Status: draft (user can edit before publishing)
- One click → survey created, redirects to builder for review

**Quick CSAT:**
- Creates survey with:
  - Title: "Customer Satisfaction Survey — {Month} {Year}"
  - Type: csat
  - Question 1: "How satisfied are you with our service?" (rating_1_5, required)
  - Question 2: "What could we do to improve?" (text, optional)
  - Status: draft
- One click → survey created, redirects to builder for review

**Template gallery (optional enhancement):**
- Grid of template cards: NPS, CSAT, Product Feedback, Onboarding Feedback, Event Feedback
- Each card: title, description, question count, preview of questions
- Click → creates survey from template

### 4. Auto-Close Rules

Automatically close a survey after a condition is met.

**Settings on survey builder (under "Advanced" or "Settings" section):**

**Close after X responses:**
- Number input: "Close survey after __ responses"
- When response_count reaches the threshold, set status to `closed` and record `closed_at`
- Show progress: "42 / 100 responses (close at 100)"

**Close after a date:**
- Date picker: "Close survey on __"
- When the date passes, set status to `closed`
- Check on survey page load (public page shows "This survey is now closed" if past the date)
- Also check periodically or via a cron/scheduled function

**Close manually:**
- Already exists from Phase 1 (close button on builder)

**Public page behaviour when closed:**
- Show a friendly message: "This survey is now closed. Thank you for your interest."
- Do not show questions or accept submissions
- Optionally show the thank you message

### 5. Dashboard (/dashboard)

A summary view pulling together all survey data across the organization.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- Active Surveys: count of surveys with status = active
- Latest NPS Score: NPS from the most recent NPS survey with responses (show score + survey title)
- Total Responses This Month: count of responses with submitted_at in current month
- Response Rate: average responses per active survey this month

**Row 2: NPS Trend (full width)**
- Line chart: NPS score from the most active NPS survey, last 6 months
- Or: aggregate NPS across all NPS surveys
- Same chart style as Phase 3 trend, but compact

**Row 3: Activity (2 cards)**
- Recent Responses: last 5 responses across all surveys with survey title, respondent, time
- Survey Status: list of all surveys with status badges and response counts (compact table)

**Row 4: Quick Actions**
- "New NPS Survey" button (uses Quick NPS template)
- "New CSAT Survey" button (uses Quick CSAT template)
- "New Custom Survey" button
- "View All Surveys" link

### 6. Mobile-Responsive Layouts

Ensure all views work well on mobile devices. The public survey page is the highest priority — many respondents will be on their phone.

**Public survey page (CRITICAL — must be beautiful on mobile):**
- Full-width layout, no side padding wasted
- NPS 0-10 buttons: wrap to two rows on small screens (0-5 top, 6-10 bottom) or use a compact layout
- Rating stars: large tap targets (44px minimum)
- Choice options: full-width tappable rows
- Text input: full width, comfortable typing
- Progress bar: thin, top of screen
- Buttons: full-width, large touch targets
- Welcome/thank you screens: centered, generous spacing

**Survey list (admin):**
- Card view on mobile (instead of grid)
- Each card: title, type badge, status badge, response count
- Tap → navigate to results or builder

**Survey results (admin):**
- Single column layout
- NPS gauge: full width, slightly smaller
- Charts: full width, scroll-friendly
- Response list: card view instead of table
- Filters: collapsible filter drawer (tap filter icon → slide-in panel)

**Survey builder (admin):**
- Single column layout
- Question cards: full width, stacked
- Drag-to-reorder: may use long-press + drag or up/down arrow buttons on mobile
- Options editor: full width

**Dashboard (admin):**
- Single column layout
- Metric cards: 2x2 grid on mobile
- Charts: full width
- Quick actions: stacked buttons

### 7. Loading & Error States

Polish all views with proper loading and error handling.

**Loading states:**
- Skeleton loaders on survey list cards
- Skeleton on results page (gauge placeholder, chart placeholder)
- Spinner on public survey submission
- Progress indicator on CSV export

**Error states:**
- "Survey not found" page for invalid slugs (public page)
- "Something went wrong" with retry button on API failures
- Inline validation on survey builder (title required, at least one question)
- Toast notifications for all actions: survey created, published, response deleted, CSV exported, link copied

**Empty states:**
- Survey list: "No surveys yet. Create your first survey to start collecting feedback."
- Response list: "No responses yet. Share your survey link to start collecting feedback."
- Dashboard: "Create your first survey to see your feedback dashboard."
- NPS trend: "Need at least 2 months of data to show a trend."

### 8. Final Polish

- [ ] Loading skeletons for all data-fetching views
- [ ] Error boundaries with friendly error messages
- [ ] Toast notifications for all actions (created, published, exported, copied, deleted, etc.)
- [ ] Keyboard shortcuts: Cmd+N (new survey), Cmd+S (save survey)
- [ ] URL-based filters on results page (from Phase 3 — verify working)
- [ ] Favicon and page title updates per route
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Verify public survey submission works end-to-end without auth
- [ ] Verify NPS calculation is correct with edge cases (zero responses, all same score, one response)
- [ ] Test public page on mobile devices (iOS Safari, Android Chrome)

---

## Acceptance Criteria

- [ ] Public survey page has og:title, og:description, og:image meta tags
- [ ] Sharing link on Slack/LinkedIn shows rich preview
- [ ] "Copy Link" button copies URL to clipboard with toast
- [ ] Email distribution modal opens with three input options (Contacts, CSV, manual)
- [ ] Compose message with subject, body, and survey link placeholder
- [ ] Preview shows rendered email
- [ ] Send triggers email delivery (or shows "coming soon" fallback with copy)
- [ ] Quick NPS template creates survey with standard NPS question + follow-up
- [ ] Quick CSAT template creates survey with standard CSAT question + follow-up
- [ ] Template surveys created as draft for review before publishing
- [ ] Auto-close after X responses works: survey closes when threshold reached
- [ ] Auto-close after date works: public page shows "closed" message
- [ ] Closed survey rejects new submissions gracefully
- [ ] Dashboard shows 4 metric cards with correct data
- [ ] Dashboard NPS trend chart shows last 6 months
- [ ] Dashboard recent responses list shows last 5 across all surveys
- [ ] Dashboard quick action buttons create surveys from templates
- [ ] Public survey page is beautiful and functional on mobile
- [ ] NPS 0-10 buttons are tappable on small screens
- [ ] Rating stars are large enough for touch
- [ ] Admin views are usable on mobile (card layouts, collapsible filters)
- [ ] Skeleton loaders on all data views
- [ ] Error boundaries with retry
- [ ] Toast notifications on all user actions
- [ ] Empty states for all views
- [ ] Deploy succeeds to Waymaker Host
