---
sync:
  type: doc
  layer: Feedback Survey
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-analysis-and-nps"]
  started_at: null
  completed_at: null
---

# Phase 3: Trends & Export

**Goal:** NPS trend line chart over time, response rate tracking, survey comparison table, CSV export of responses, respondent linking to Commander Contacts, and response filtering/search.

**PRD Reference:** `docs/01-planning/product-requirements/feedback-survey-prd.md` — Phase 3

---

## What to Build

### 1. NPS Trend Line Chart

Track NPS score over time to spot improvements or declines.

**Location:** Survey Results page (for NPS surveys) and Dashboard

**Chart design:**
- Line chart with time on X-axis, NPS score (-100 to +100) on Y-axis
- Monthly data points: calculate NPS for responses within each month
- Line colour: teal `#0D9488`
- Data points: dots on the line with hover tooltips showing exact NPS + response count for that month
- Y-axis range: -100 to +100 with gridlines at -50, 0, +50, +100
- Horizontal zones (background shading):
  - Green tint above +50 (Excellent)
  - Light green tint +0 to +50 (Good)
  - Light red tint below 0 (Needs improvement)
- Time range: last 12 months (or all time if less than 12 months of data)
- Minimum: need at least 2 months with data to show a trend

**Use `recharts` LineChart component.**

**Calculation per month:**
- Filter responses by submitted_at within the calendar month
- Calculate NPS for that subset
- If zero responses in a month, show gap in line (no data point)

### 2. Response Rate Over Time

Track how many responses come in per time period.

**Chart design:**
- Bar chart with time on X-axis, response count on Y-axis
- Granularity options: Daily (last 30 days), Weekly (last 12 weeks), Monthly (last 12 months)
- Bar colour: teal `#0D9488`
- Hover: show exact count and date/week/month
- Use `recharts` BarChart component

**Location:** Survey Results page, below the NPS trend (or in a tabbed section)

**Summary stats alongside:**
- Total responses (all time)
- Average responses per month
- Peak response day/week/month

### 3. Survey Comparison Table

Compare multiple surveys side by side to see how metrics change over time.

**Location:** Accessible from the survey list page — "Compare Surveys" button

**Table layout:**
- Rows: each survey (sorted by created date, newest first)
- Columns:
  - Survey title
  - Type (NPS/CSAT/Custom badge)
  - Status (Active/Closed badge)
  - Created date
  - Response count
  - NPS score (for NPS surveys, dash for others)
  - CSAT score (for CSAT surveys, dash for others)
  - Average rating (for surveys with rating questions)

**Filtering:**
- Filter by survey type (NPS, CSAT, Custom)
- Filter by status (Active, Closed)
- Sort by any column

**Highlighting:**
- Highest NPS highlighted in green
- Lowest NPS highlighted in red
- Trend arrow if comparing sequential NPS surveys (up/down from previous)

### 4. CSV Export

Export survey responses as a CSV file for analysis in spreadsheets.

**Export options:**
- "Export Responses" button on Survey Results page
- Export all responses or filtered responses (if date filter is active)

**CSV format — one row per response, columns per question:**
```
Response ID,Submitted At,Respondent Name,Respondent Email,Q1: How likely are you to recommend us?,Q1 Classification,Q2: What's the main reason for your score?,Q3: Which product do you use most?
uuid-1,2026-03-01T10:30:00Z,Jane Smith,jane@example.com,9,Promoter,Great customer support,Product A
uuid-2,2026-03-02T14:15:00Z,Anonymous,,6,Detractor,Pricing is too high,Product B
```

**Column mapping:**
- Fixed columns: Response ID, Submitted At, Respondent Name, Respondent Email
- Dynamic columns: one column per question, header = "Q{n}: {question_text}"
- For NPS questions: additional "Q{n} Classification" column (Promoter/Passive/Detractor)
- For multiple choice: comma-separated selected values

**Implementation:**
- Generate CSV in the browser (no server-side needed)
- Use `Blob` + `URL.createObjectURL` + `<a download>`
- Filename: `{survey-title}-responses-{date}.csv`
- Show toast: "Exported X responses to CSV"

### 5. Respondent Linking to Commander Contacts

Match survey respondents to existing Commander Contacts for a unified customer view.

**Auto-match on submission:**
- When a response is submitted with an email, query Commander Contacts for a matching email
- If found: set `commander_contact_id` on the response record
- If not found: leave null (manual linking available)

**Manual linking (admin):**
- On the response detail page, if no Contact linked:
  - "Link to Contact" button → opens a search modal
  - Search Commander Contacts by name or email
  - Select a contact → updates `commander_contact_id`
- If Contact is linked:
  - Show contact name with link to open in Commander
  - "Unlink" button to remove the association

**Contact enrichment:**
- On the Contact's page in Commander, show a "Survey Responses" section
- Lists all responses from this contact across all surveys
- Quick NPS history: their NPS scores over time

### 6. Response Filtering and Search

Advanced filtering on the response list.

**Filter controls (response list):**
- Search: text search across respondent name, email, and text answers
- Date range: from/to date picker (same as Phase 2, but on response list)
- NPS score range: slider or input for min/max score (for NPS surveys)
- Classification filter: checkboxes for Promoter, Passive, Detractor (for NPS surveys)
- Rating range: min/max for rating questions
- Has email: toggle to show only responses with an email address
- Contact linked: toggle to show only responses linked to a Commander Contact

**Sort options:**
- Newest first (default)
- Oldest first
- Highest NPS score
- Lowest NPS score

**URL-based filters:**
- Persist filter state in URL query params so filtered views can be shared
- Example: `/surveys/:id/results?from=2026-01-01&to=2026-03-31&classification=detractor`

### 7. Trend Calculations Utility

Build a utility for time-series calculations.

**File:** `src/lib/trends.ts`

```typescript
interface MonthlyNPS {
  month: string;       // "2026-01"
  monthLabel: string;  // "Jan 2026"
  nps: number;
  responseCount: number;
  promoters: number;
  passives: number;
  detractors: number;
}

interface ResponseRate {
  period: string;      // Date string or "Week 12" or "Mar 2026"
  count: number;
}

function calculateMonthlyNPS(responses: Response[], answers: Answer[], npsQuestionId: string): MonthlyNPS[];
function calculateResponseRate(responses: Response[], granularity: 'daily' | 'weekly' | 'monthly'): ResponseRate[];
function calculateNPSTrend(monthlyData: MonthlyNPS[]): { direction: 'up' | 'down' | 'stable'; change: number };
```

---

## Acceptance Criteria

- [ ] NPS trend line chart shows monthly NPS scores over last 12 months
- [ ] Chart has colour zones (green/light green/light red) for score ranges
- [ ] Hover tooltips show exact NPS + response count per month
- [ ] Gaps in months with no data (no artificial zero)
- [ ] Minimum 2 data points required to show trend line
- [ ] Response rate bar chart shows response volume over time
- [ ] Granularity toggle: daily, weekly, monthly
- [ ] Summary stats: total, average per month, peak period
- [ ] Survey comparison table shows all surveys with metrics side by side
- [ ] Comparison table sortable by any column
- [ ] NPS trend arrows show direction from previous survey
- [ ] CSV export generates correct file with one row per response
- [ ] Dynamic columns map to survey questions
- [ ] NPS classification column included for NPS questions
- [ ] CSV opens correctly in Excel and Google Sheets
- [ ] Export respects active date filter
- [ ] Auto-match respondent email to Commander Contact on submission
- [ ] Manual "Link to Contact" search and select works
- [ ] Linked contact shows as clickable link on response detail
- [ ] "Unlink" removes the contact association
- [ ] Text search filters responses by name, email, and text answers
- [ ] NPS score range filter works
- [ ] Classification filter (Promoter/Passive/Detractor checkboxes) works
- [ ] "Has email" and "Contact linked" toggles work
- [ ] Sort by date and NPS score works
- [ ] Filters persist in URL query params
