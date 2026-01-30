# Phase 3 -- Web Research

> **Self-contained.** This document covers everything needed to implement Phase 3.
> For project orientation: `INDEX.md` | For architecture: `ARCHITECTURE.md`

---

## Context header

| Key | Value |
|-----|-------|
| **Phase** | 3 of 5 |
| **Depends on** | Phase 2 (browser + SN + Apollo merge working) |
| **Blocks** | Phase 4 (LLM assessment needs research data as input) |
| **Goal** | Enrich each lead with web research data from company website, news, Crunchbase, press releases, and job postings |
| **Browser required** | Possibly (reuse existing browser for JS-rendered pages; HTTP for static) |
| **Secrets required** | `APOLLO_IO_API_KEY` (existing) |

---

## What this phase delivers

For each lead/company, the actor now additionally:
1. Scrapes the **company website** (about page, product info, team)
2. Fetches **news mentions** (Google News or news APIs)
3. Fetches **Crunchbase** data (funding, growth, key people)
4. Finds **press releases** (company PR page or aggregators)
5. Checks **job postings** (company careers page or job boards)
6. Populates research-related schema fields with structured data

---

## Implementation steps

### Step 3.1 -- Research module structure (`src/research/`)

```
src/research/
├── company-research.js    # Orchestrator: runs all research for one company
├── website.js             # Company website scraping
├── news.js                # News mentions
├── crunchbase.js          # Crunchbase data
├── press.js               # Press releases
└── jobs.js                # Job postings
```

Each module exports a single async function: `async function research(companyDomain, companyName) → object`

### Step 3.2 -- Company website scraper (`website.js`)
**Input:** `company_domain` (from Apollo/SN merge)

**Process:**
1. Fetch homepage (`https://{domain}`)
2. Look for About page (`/about`, `/about-us`, `/company`)
3. Extract:
   - Company description / tagline → `description`
   - Product info / screenshots → `product_images` (comma-separated URLs)
   - Team size indicators → supplement `company_size`
   - Platform/tech stack mentions → `platform`
4. Parse with Cheerio (static HTML) or browser (JS-rendered, reuse actor browser)

**Error handling:** If domain unreachable or 404, set fields to `null`, log, continue.

### Step 3.3 -- News research (`news.js`)
**Input:** `company_name`, `company_domain`

**Process:**
1. Search for recent news (Google News search, or use a news API if available)
2. Query: `"{company_name}" OR site:{domain}` (last 12 months)
3. Extract top 3--5 results:
   - Headlines, dates, source
   - Growth signals (funding, expansion, new product, hiring)
4. Summarize into `growth_indication` (e.g., "Recently raised Series B", "Expanding to EU", "Hiring 50+ roles")

**Approach options (choose at implementation):**
- Google News scraping (fragile, may block)
- News API (newsapi.org or similar -- may need additional key)
- SerpAPI or similar search wrapper
- Simple Google search scrape as fallback

### Step 3.4 -- Crunchbase research (`crunchbase.js`)
**Input:** `company_domain`, `company_name`

**Process:**
1. Search Crunchbase for company (by domain or name)
2. Extract (from public profile or API):
   - Funding rounds / total funding → supplement `annual_revenue`
   - Founded date
   - Employee count → supplement `employee_count`, `company_size`
   - Industry category → supplement `industry`
   - Key people (CEO, founders)
3. Map to schema fields

**Access options:**
- Crunchbase Basic API (free tier -- limited)
- Public Crunchbase profile scraping (with browser)
- Skip if no data found (set to `null`)

### Step 3.5 -- Press releases (`press.js`)
**Input:** `company_domain`, `company_name`

**Process:**
1. Check company website for `/press`, `/news`, `/blog`
2. Search PR aggregators (e.g., PR Newswire, Business Wire) for company name
3. Extract recent press releases (last 6 months)
4. Identify growth signals, partnerships, product launches
5. Feed into `growth_indication`, `company_table_data`

### Step 3.6 -- Job postings (`jobs.js`)
**Input:** `company_name`, `company_domain`

**Process:**
1. Check company careers page (`/careers`, `/jobs`)
2. Count open positions (indicator of growth)
3. Note key roles being hired (e.g., "hiring VP Sales" = sales growth focus)
4. Search job boards (LinkedIn Jobs public listings, Indeed) as fallback
5. Feed into `growth_indication` (e.g., "15 open positions, hiring sales team")

### Step 3.7 -- Research orchestrator (`company-research.js`)
```javascript
async function researchCompany(companyDomain, companyName, browser) {
  const [website, news, crunchbase, press, jobs] = await Promise.allSettled([
    scrapeWebsite(companyDomain, browser),
    fetchNews(companyName, companyDomain),
    fetchCrunchbase(companyDomain, companyName),
    fetchPress(companyDomain, companyName),
    fetchJobs(companyName, companyDomain)
  ]);
  return mergeResearchResults(website, news, crunchbase, press, jobs);
}
```

- Run all 5 research sources **in parallel** per company (they are independent)
- Use `Promise.allSettled` so one failure doesn't block others
- Merge results into a single research object
- Set failed sources to `null`

### Step 3.8 -- Integrate into main pipeline
Update `src/main.js` flow:
```
1. Read input
2. Browser + SN scrape (Phase 2)
3. Apollo enrich + merge (Phase 1/2)
4. NEW: For each lead's company → researchCompany()
5. Merge research data into lead objects
6. Validate, push to dataset
```

**Concurrency:** Research multiple companies in parallel (limit: 3--5 concurrent to avoid blocks). Use a semaphore or `p-limit`.

### Step 3.9 -- Testing
- Test with 5 known companies (verify website, news, Crunchbase data)
- Test with unreachable domains (verify graceful null fallback)
- Verify no new fields break schema validation
- Verify full pipeline: SN → Apollo → Research → output

---

## Acceptance criteria

- [ ] Company website scraped: `description`, `product_images`, `platform` populated where available
- [ ] News research: `growth_indication` populated with recent news signals
- [ ] Crunchbase data supplements `annual_revenue`, `employee_count`, `industry` where Apollo data is missing
- [ ] Press releases and job postings feed into `growth_indication`, `company_table_data`
- [ ] Social links populated where found: `youtube_link`, `instagram_link`, `facebook_link`, `pinterest`, `twitter`
- [ ] All research runs in parallel per company (Promise.allSettled)
- [ ] Failed research sources fall back to `null` without blocking other sources
- [ ] Concurrency limited (3--5 companies researched simultaneously)
- [ ] Output JSON still conforms to `lead-list-schema.json`
- [ ] Previous phases (SN + Apollo) still work correctly

---

## Schema fields populated by this phase

| Field | Source |
|-------|--------|
| `description` | Company website about page |
| `product_images` | Company website product pages |
| `platform` | Company website tech mentions |
| `company_table_data` | Aggregated research data |
| `growth_indication` | News + press + job postings signals |
| `youtube_link` | Company website / social links |
| `instagram_link` | Company website / social links |
| `facebook_link` | Company website / social links |
| `pinterest` | Company website / social links |
| `twitter` | Company website / social links |
| `estimated_visits_per_month` | Web analytics tools (if accessible) |
| `rank`, `rank_percentile` | Web ranking tools (if accessible) |

**Fields still null after this phase:**
- `pain_point_summary`, `solution_fit_score`, `solution_fit_paragraph` → Phase 4
- `loom_video` → manual/downstream

---

## Risks specific to this phase

| Risk | Mitigation |
|------|-----------|
| Company websites block scraping | Use browser with realistic UA; fallback to `null` |
| News search blocked (Google rate limit) | Use news API if available; implement backoff; cache results |
| Crunchbase restricts access | Public profile scraping as fallback; skip if unavailable |
| Research adds significant runtime per lead | Parallel execution; timeout per source (10s); skip slow sources |
| Low-quality research data | Phase 4 LLM will synthesize and score; raw data is best-effort |

---

## Files referenced

- `../lead-list-schema.json` -- canonical output schema
- `PHASE-2-browser-sales-navigator.md` -- prerequisite phase
- `PHASE-4-llm-assessment.md` -- next phase (consumes research data)
