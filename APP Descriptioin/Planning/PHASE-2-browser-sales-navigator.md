# Phase 2 -- Browser + Sales Navigator Scraping

> **Self-contained.** This document covers everything needed to implement Phase 2.
> For project orientation: `INDEX.md` | For architecture: `ARCHITECTURE.md`

---

## Context header

| Key | Value |
|-----|-------|
| **Phase** | 2 of 5 |
| **Depends on** | Phase 1 (Apollo + schema must be working) |
| **Blocks** | Phase 3 (web research) |
| **Goal** | Add browser automation to scrape LinkedIn Sales Navigator using user-provided session, merge SN data with Apollo enrichment |
| **Browser required** | Yes (Puppeteer or Playwright) |
| **Secrets required** | `APOLLO_IO_API_KEY` (from Phase 1) |
| **Session required** | User-provided LinkedIn browser session via Apify Session Pool or input |

---

## What this phase delivers

The actor now:
1. Accepts a Sales Navigator URL + browser session reference
2. Opens SN in a real browser with the user's session (no automated login)
3. Extracts lead/company data from SN search results or lead lists
4. Merges SN data with Apollo enrichment (by name + company)
5. Outputs unified JSON per `lead-list-schema.json`
6. Supports incremental runs (`sinceRunId`)

---

## Implementation steps

### Step 2.1 -- Extend input schema
Add browser/session fields to `src/input_schema.json`:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `salesNavigatorUrl` | string | Yes | SN lead list or search URL |
| `sessionId` / `sessionRef` | string | Yes | Reference to stored Apify session (browser session with LinkedIn login) |
| `sinceRunId` | string | No | Previous run ID for incremental mode |
| `fullRefresh` | boolean | No | Ignore incremental, pull all leads |
| `targetCriteria` | object | No | Filtering metadata (industry, jobTitles, geography, size, revenue) |
| `maxLeads` | number | No | Default 50 |

Phase 1 `searchCriteria` becomes optional (Apollo can still be called standalone or as enrichment-only).

### Step 2.2 -- Session handling
**How the user session works:**
1. User logs into LinkedIn in a regular browser
2. User (or browser helper/extension) exports session cookies
3. Session is stored in Apify Session Pool or passed as actor input (cookie JSON)
4. Actor loads session into Puppeteer/Playwright browser context

**Implementation (`src/linkedin/session.js`):**
- Load session from Apify Session Pool by `sessionId`, OR parse cookie input
- Inject cookies into browser context before navigating
- After navigation, verify login state (check for SN UI elements)
- If session is expired/invalid: fail early with clear error message ("Session expired, please provide a fresh session")

### Step 2.3 -- Sales Navigator scraper (`src/linkedin/sales-navigator.js`)
**Navigation flow:**
1. Launch browser (Puppeteer/Playwright, headless or headful per Apify config)
2. Load user session (Step 2.2)
3. Navigate to `salesNavigatorUrl`
4. Wait for SN lead list / search results to load

**Data extraction:**
For each lead on the SN page (up to `maxLeads`):
- Full name
- Job title / headline
- Company name
- Location
- LinkedIn profile URL
- Company LinkedIn URL (if available)
- Any additional visible fields (employee count, industry from SN cards)

**Pagination:**
- SN shows ~25 leads per page
- For 50 leads: navigate to page 2
- Respect `maxLeads` cap
- Add delay between page navigations (2--5s random) to reduce detection risk

**Incremental mode:**
- If `sinceRunId` provided: fetch previous run's dataset from Apify
- Compare leads by `linkedin_profile` URL (unique identifier)
- Skip leads already in previous dataset
- If `fullRefresh: true`: ignore previous run, scrape all

### Step 2.4 -- Merge logic (`src/merge.js`)
Merge SN-scraped data with Apollo enrichment:

**Merge key:** `first_name` + `last_name` + `company_domain` (normalized lowercase, trimmed)

**Merge priority (per field):**
| Field | Priority source | Fallback |
|-------|----------------|----------|
| `first_name`, `last_name`, `full_name` | SN (authoritative for LinkedIn data) | Apollo |
| `linkedin_profile` | SN | Apollo |
| `job_title` | SN | Apollo `title` |
| `work_email`, `phone` | Apollo (SN doesn't expose these) | null |
| `merchant_name` | SN company name | Apollo org name |
| `domain`, `company_domain` | Apollo (more reliable) | SN |
| `employee_count`, `industry`, `annual_revenue` | Apollo | SN |
| `location`, `address`, `region`, `country_code` | Apollo (structured) | SN |

**Merge flow:**
1. Scrape leads from SN → array of raw SN leads
2. For each SN lead: search Apollo by name+company → enrich
3. Merge SN + Apollo data using priority table
4. Output unified lead object per schema

### Step 2.5 -- Update actor entry point (`src/main.js`)
```
1. Read input from Apify
2. IF salesNavigatorUrl provided:
   a. Load session, launch browser
   b. Scrape SN leads (with pagination, incremental check)
   c. For each lead: Apollo enrich + merge
   d. Close browser
3. ELSE (Phase 1 mode):
   a. Apollo search with criteria (no browser)
4. Map to lead schema, validate
5. Push to Apify dataset
6. Log summary
```

### Step 2.6 -- Error handling and resilience
- **Session expired:** Detect within first 30s; fail with actionable error
- **SN page structure changed:** Log selector failures; fail gracefully with partial results
- **Browser crash:** Apify SDK retry mechanism; save partial results before crash
- **Rate limiting (LinkedIn):** Random delays (2--5s between actions); no concurrent page loads
- **Partial results:** If some leads fail Apollo enrichment, still include them with null fields

### Step 2.7 -- Testing
- Test with a real SN URL and session (manual; cannot automate LinkedIn login)
- Verify merge correctness: SN name matches Apollo enrichment
- Verify incremental: run twice, second run returns only new leads
- Verify output schema compliance (all 43 fields, correct types)

---

## Acceptance criteria

- [ ] Actor accepts `salesNavigatorUrl` + `sessionId` and scrapes SN in a real browser
- [ ] No automated LinkedIn login -- session is user-provided only
- [ ] Extracts lead data from SN search results / lead lists (up to 50 per run)
- [ ] Pagination works (page 1 + page 2 for 50 leads)
- [ ] Merges SN data with Apollo enrichment by name + company
- [ ] Incremental mode works (`sinceRunId` skips known leads)
- [ ] Full refresh mode works (`fullRefresh: true`)
- [ ] Session expiry detected early with clear error message
- [ ] Random delays between SN page loads (2--5s)
- [ ] Output JSON conforms to `lead-list-schema.json`
- [ ] Phase 1 mode (Apollo-only, no browser) still works

---

## Risks specific to this phase

| Risk | Mitigation |
|------|-----------|
| LinkedIn blocks session reuse | Low request rate; random delays; user guidance on run frequency (max 1/day recommended) |
| SN page structure changes (selectors break) | Use resilient selectors (data attributes > CSS classes); log failures clearly |
| Session expires mid-run | Detect auth state before scraping; fail fast with partial save |
| Merge conflicts (name mismatch between SN and Apollo) | Normalize names (lowercase, trim, strip accents); fuzzy match as fallback |
| Browser memory on Apify | Single browser instance; close pages after extraction; monitor memory |

---

## Schema fields populated by this phase

**New fields from SN (not available in Phase 1):**
- `linkedin_profile` (authoritative from SN)
- `company_linkedin` (from SN company card)
- More accurate `full_name`, `job_title`, `merchant_name` (SN is source of truth for LinkedIn data)

**Fields still null after this phase:**
- `pain_point_summary`, `solution_fit_score`, `solution_fit_paragraph` → Phase 4
- `company_table_data`, `product_images`, `growth_indication`, social links → Phase 3
- `loom_video` → manual/downstream

---

## Files referenced

- `../lead-list-schema.json` -- canonical output schema
- `PHASE-1-apollo-schema.md` -- prerequisite phase
- `../REPO_BASELINE.md` -- repo structure
