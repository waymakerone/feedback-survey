---
sync:
  type: doc
  layer: Feedback Survey
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-builder-and-responses"]
  started_at: null
  completed_at: null
---

# Phase 2: Analysis & NPS

**Goal:** NPS gauge chart, promoter/passive/detractor breakdown with colour-coded bars, CSAT score display, response detail view, text answer aggregation, rating distribution histograms, and date filtering.

**PRD Reference:** `docs/01-planning/product-requirements/feedback-survey-prd.md` — Phase 2

---

## What to Build

### 1. NPS Calculation Utility

Build a utility for NPS-related calculations.

**File:** `src/lib/nps.ts`

```typescript
interface NPSResult {
  score: number;            // -100 to +100
  promoterCount: number;
  passiveCount: number;
  detractorCount: number;
  promoterPercentage: number;
  passivePercentage: number;
  detractorPercentage: number;
  totalResponses: number;
}

interface CSATResult {
  score: number;            // 0 to 100 (percentage)
  satisfiedCount: number;   // Ratings 4 and 5
  totalResponses: number;
}

function calculateNPS(answers: { answer_value: string }[]): NPSResult;
function calculateCSAT(answers: { answer_value: string }[]): CSATResult;
function classifyNPSScore(score: number): 'promoter' | 'passive' | 'detractor';
function getNPSLabel(npsScore: number): string;  // "Excellent" (70+), "Great" (50-69), "Good" (30-49), "Needs improvement" (0-29), "Critical" (<0)
```

**Classification:**
- 9-10 → Promoter (green `#059669`)
- 7-8 → Passive (yellow `#D97706`)
- 0-6 → Detractor (red `#DC2626`)

### 2. NPS Gauge Chart

A semicircular gauge showing the NPS score from -100 to +100.

**Location:** Survey Results page, top section (for NPS surveys)

**Gauge design:**
- Semicircle arc from -100 (left) to +100 (right)
- Arc colour gradient: red (left) → yellow (center) → green (right)
- Needle pointing to the current NPS score
- Large number in the center: "+42" or "-15"
- Label below: "Net Promoter Score" and the quality label (e.g., "Great")
- Use `recharts` or a custom SVG gauge

**Below the gauge — three stat cards in a row:**
- Promoters: count + percentage, green background/accent
- Passives: count + percentage, yellow background/accent
- Detractors: count + percentage, red background/accent

### 3. Promoter/Passive/Detractor Breakdown

A horizontal stacked bar showing the proportion of each group.

**Stacked bar:**
- Single horizontal bar, full width
- Three segments: green (promoters), yellow (passives), red (detractors)
- Percentage labels on each segment (if segment is wide enough)
- Legend below: coloured dots with labels and counts

**Individual bars (alternative or additional):**
- Three horizontal bars, one per group
- Bar fill represents the percentage
- Label: "Promoters — 45% (27 responses)"
- Colour: green, yellow, red respectively

### 4. CSAT Score Display

For CSAT surveys, show the satisfaction score prominently.

**Location:** Survey Results page, top section (for CSAT surveys)

**Display:**
- Large percentage: "78%"
- Label: "Customer Satisfaction Score"
- Visual: filled circle or progress ring (78% filled in teal)
- Below: "39 of 50 respondents rated 4 or 5 stars"

**Star distribution (below CSAT score):**
- 5 rows, one per star rating (5 stars at top, 1 star at bottom)
- Each row: star count label, horizontal bar (width = percentage), count
- Example: "5 stars ████████████ 25 (50%)"

### 5. Response Detail View

Click a response in the list to see all answers from that respondent.

**Layout:**
- Header: respondent name + email (or "Anonymous"), submitted at timestamp
- Commander Contact link (if linked — clickable to open in Commander)
- List of question-answer pairs:
  - Question text (grey, smaller)
  - Answer (black, prominent)
  - For NPS: show the number + classification badge (Promoter/Passive/Detractor)
  - For rating: show filled stars or number
  - For choice: show selected option(s)
  - For text: show full text
  - For yes/no: show "Yes" or "No" with icon

**Actions:**
- "Back to Results" navigation
- "Delete Response" (with confirmation — for spam cleanup)

### 6. Text Answer Aggregation

For text questions, show all answers in a browsable, searchable list.

**Location:** Survey Results page, per text question

**Display:**
- Question text as header
- Search bar: filter text answers by keyword
- List of answers:
  - Answer text (full text, wrapped)
  - Respondent name or "Anonymous"
  - Submitted at timestamp
- Sort: newest first (default), or oldest first
- Pagination or infinite scroll (if > 50 answers)

**Word cloud (optional enhancement):**
- Extract common words/phrases from text answers
- Display as a word cloud (size = frequency)
- Click a word to filter answers containing that word
- Use a lightweight library or skip for MVP

### 7. Rating Distribution Histograms

For rating questions (nps_score, rating_1_5, rating_1_10), show how answers are distributed.

**Bar chart per rating question:**
- X-axis: each possible value (0-10 for NPS, 1-5 for stars, 1-10 for scale)
- Y-axis: count of responses
- Bar colour: for NPS, colour bars by classification (0-6 red, 7-8 yellow, 9-10 green). For other ratings, use teal.
- Hover: show exact count and percentage
- Use `recharts` BarChart component

**Per-question placement:**
- Below each rating question in the results view
- Collapsible: click question text to expand/collapse the histogram

### 8. Date Range Filter

Filter responses by date range across the results page.

**Filter bar (top of results page):**
- Date range picker: "From" and "To" date inputs
- Presets: "Last 7 days", "Last 30 days", "Last 90 days", "All time"
- "Apply" button (or auto-apply on change)

**Behaviour:**
- All metrics (NPS, CSAT, counts, histograms) recalculate based on filtered responses
- Response list filters to the selected date range
- Clear filter returns to all-time view

### 9. Results Page Layout

Organize the survey results page into a clear structure.

**For NPS surveys:**
1. NPS gauge chart + stat cards (promoters/passives/detractors)
2. Stacked breakdown bar
3. Date range filter
4. NPS score distribution histogram (0-10)
5. Follow-up question results (text aggregation, choice breakdowns)
6. Response list table

**For CSAT surveys:**
1. CSAT percentage + star distribution
2. Date range filter
3. Star rating histogram (1-5)
4. Follow-up question results
5. Response list table

**For custom surveys:**
1. Response count + date range filter
2. Per-question results (histogram for ratings, list for text, bar chart for choices)
3. Response list table

---

## Acceptance Criteria

- [ ] NPS calculation returns correct score, counts, and percentages
- [ ] CSAT calculation returns correct percentage
- [ ] NPS gauge chart renders with needle at correct position
- [ ] Gauge colour gradient: red → yellow → green from -100 to +100
- [ ] Quality label shows (Excellent/Great/Good/Needs improvement/Critical)
- [ ] Three stat cards show promoter/passive/detractor counts and percentages
- [ ] Stacked breakdown bar shows correct proportions with colour coding
- [ ] CSAT percentage displays with progress ring
- [ ] Star distribution bars show count per star rating
- [ ] Response detail shows all answers with correct formatting per type
- [ ] NPS answers show classification badge (Promoter/Passive/Detractor)
- [ ] Text answer aggregation lists all text answers with search
- [ ] Rating distribution histograms show correct bar heights
- [ ] NPS histogram colours bars by classification (red/yellow/green)
- [ ] Date range filter recalculates all metrics
- [ ] Presets (7 days, 30 days, 90 days, all time) work correctly
- [ ] Response list filters by date range
- [ ] Results page layout differs appropriately for NPS, CSAT, and custom surveys
- [ ] Delete response works with confirmation
- [ ] Empty state for surveys with zero responses
