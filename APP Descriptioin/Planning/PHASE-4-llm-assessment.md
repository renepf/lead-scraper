# Phase 4 -- LLM Pain/Solution Assessment

> **Self-contained.** This document covers everything needed to implement Phase 4.
> For project orientation: `INDEX.md` | For architecture: `ARCHITECTURE.md`

---

## Context header

| Key | Value |
|-----|-------|
| **Phase** | 4 of 5 |
| **Depends on** | Phase 3 (web research data needed as LLM input) |
| **Blocks** | Phase 5 (versioning + integration) |
| **Goal** | For each lead, call Anthropic API to produce pain point summary + solution fit score (1--5) + solution fit paragraph |
| **Browser required** | No (API-only step) |
| **Secrets required** | `ANTHROPIC_API_KEY` (new), `APOLLO_IO_API_KEY` (existing) |

---

## What this phase delivers

The actor now additionally:
1. Sends each lead's aggregated data (SN + Apollo + research) to Anthropic API
2. Receives structured assessment: pain points, solution fit score, fit rationale
3. Populates the final 3 AI-generated fields in the lead schema
4. Produces fully complete lead records (all 43 fields populated where data exists)

---

## Implementation steps

### Step 4.1 -- Anthropic client (`src/llm/anthropic.js`)

**Setup:**
- Use Anthropic SDK (`@anthropic-ai/sdk` npm package) or direct HTTP
- API key from `process.env.ANTHROPIC_API_KEY`
- Model: Claude (select appropriate model at implementation -- balance cost vs quality)

**Core function:**
```javascript
async function assessLead(leadData) → {
  pain_point_summary: string,
  solution_fit_score: number (1-5),
  solution_fit_paragraph: string
}
```

### Step 4.2 -- Prompt design

The prompt must produce **consistent, structured output** for every lead. Design a system prompt + per-lead user prompt:

**System prompt (set once per run):**
```
You are a B2B sales intelligence analyst. For each lead, you receive:
- Person info (name, title, company, location)
- Company info (industry, size, revenue, domain, description)
- Research data (news, growth signals, job postings, press)

Your task:
1. Identify the lead's likely PAIN POINTS based on their role, company situation, industry trends, and growth signals.
2. Score SOLUTION FIT from 1 to 5:
   - 1 = No fit (company/role has no relevant pain points)
   - 2 = Low fit (minor relevance)
   - 3 = Moderate fit (some relevant pain points)
   - 4 = Good fit (clear pain points that align with outreach)
   - 5 = High fit (strong signals of need, decision-maker role, growing company)
3. Write a SOLUTION FIT PARAGRAPH explaining why this score, what pain points exist, and how to approach this lead.

Respond ONLY in this exact JSON format:
{
  "pain_point_summary": "...",
  "solution_fit_score": N,
  "solution_fit_paragraph": "..."
}
```

**Per-lead user prompt:**
```
Assess this lead:

Name: {full_name}
Title: {job_title}
Company: {merchant_name}
Domain: {company_domain}
Industry: {industry}
Company size: {company_size} employees
Annual revenue: {annual_revenue}
Location: {location}
Description: {description}
Growth signals: {growth_indication}
Profile history: {profile_history}
```

### Step 4.3 -- Response parsing and validation

**Parse response:**
1. Extract JSON from Anthropic response (handle markdown code blocks if present)
2. Validate structure:
   - `pain_point_summary`: non-empty string
   - `solution_fit_score`: integer 1--5
   - `solution_fit_paragraph`: non-empty string
3. On parse failure: retry once with same input; on second failure, set fields to `null` and log warning

**Score validation:**
- Must be integer between 1 and 5 (per `lead-list-schema.json`)
- If LLM returns float (e.g., 3.5): round to nearest integer
- If out of range: clamp to 1--5

### Step 4.4 -- Batching and cost management

**Per-lead calling:**
- Default: one Anthropic API call per lead
- For 50 leads: 50 API calls per run

**Optimization options (implement if cost/speed is a concern):**
- Batch multiple leads per prompt (5--10 leads in one call) -- reduces API calls but increases complexity
- Use smaller/cheaper model for initial scoring, larger model for high-score leads only
- Cache results by `linkedin_profile` URL -- skip re-assessment if lead data hasn't changed

**Cost estimation (document in README):**
- ~500--1000 input tokens per lead (context data)
- ~200--400 output tokens per lead (assessment)
- 50 leads × ~1500 tokens avg = ~75K tokens per run
- At Claude pricing: estimate and document per-run cost

**Concurrency:**
- Process leads in parallel (3--5 concurrent API calls)
- Use `p-limit` or similar semaphore
- Respect Anthropic rate limits (requests per minute)

### Step 4.5 -- Integration into main pipeline

Update `src/main.js` flow:
```
1. Read input
2. Browser + SN scrape (Phase 2)
3. Apollo enrich + merge (Phase 1/2)
4. Web research per company (Phase 3)
5. NEW: For each lead → assessLead(leadData)
6. Merge AI assessment into lead objects
7. Validate full schema, push to dataset
```

### Step 4.6 -- Error handling

| Scenario | Handling |
|----------|---------|
| Anthropic API down | Retry 3x with exponential backoff; if all fail, output leads without AI fields (null) |
| Rate limit (429) | Exponential backoff (1s, 2s, 4s...); reduce concurrency |
| Malformed JSON response | Retry once; on second failure, set AI fields to null |
| API key invalid | Fail entire run with clear error message |
| Timeout per lead | 30s timeout per API call; skip on timeout |

### Step 4.7 -- Testing

- Test with 5 diverse leads (different industries, sizes, roles)
- Verify JSON output is parseable and valid
- Verify scores are 1--5 integers
- Verify pain points are relevant to the lead's context
- Test error handling: invalid API key, timeout, malformed response
- Run full pipeline: SN → Apollo → Research → LLM → output

---

## Acceptance criteria

- [ ] Anthropic API called for each lead with structured prompt
- [ ] `pain_point_summary` populated with relevant pain points per lead
- [ ] `solution_fit_score` is integer 1--5 per schema
- [ ] `solution_fit_paragraph` explains the score and approach
- [ ] Response parsing handles JSON extraction from LLM output
- [ ] Retry logic works (1 retry on parse failure)
- [ ] Rate limit backoff works
- [ ] Leads without AI assessment (on failure) still output with null AI fields
- [ ] Concurrent API calls limited (3--5 parallel)
- [ ] `.env.example` updated with `ANTHROPIC_API_KEY`
- [ ] Full pipeline works: SN → Apollo → Research → LLM → validated output
- [ ] All 43 schema fields now populated (where source data exists)

---

## Schema fields populated by this phase

| Field | Type | Description |
|-------|------|-------------|
| `pain_point_summary` | string | Pain points identified from role + company + research data |
| `solution_fit_score` | integer (1--5) | 1 = no fit, 5 = high fit |
| `solution_fit_paragraph` | string | Explanation of score + recommended approach |

**After this phase:** All 43 schema fields are populated (source data permitting). Only `loom_video` remains manual/downstream.

---

## Risks specific to this phase

| Risk | Mitigation |
|------|-----------|
| LLM output inconsistency (format varies) | Strict system prompt; JSON-only response format; parse + validate |
| API cost at scale | Document cost per run; offer batch mode; consider model selection |
| Rate limits (Anthropic) | Backoff + concurrency limiting |
| Assessment quality depends on research quality | Phase 3 best-effort data is sufficient; LLM handles sparse input gracefully |
| Prompt injection from scraped data | Sanitize lead data before inserting into prompt (strip special chars from descriptions) |

---

## Files referenced

- `../lead-list-schema.json` -- canonical output schema (AI fields: lines 44--46)
- `PHASE-3-web-research.md` -- prerequisite phase (provides research data for LLM input)
- `ARCHITECTURE.md` -- Anthropic API contract details (section 6)
