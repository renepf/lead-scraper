# Architecture Reference

> **Self-contained.** Read this document alone to understand the full technical architecture.
> For phase-specific implementation details, see `PHASE-{1-5}.md` in this folder.
> For project orientation, see `INDEX.md`.

---

## 1. System overview

```
┌─────────────────────────────────────────────────────────────────┐
│  USER SIDE                                                       │
│                                                                   │
│  Claude for Mac ──► Apify REST API (trigger / poll / fetch)      │
│  Browser Helper ──► Captures LinkedIn session → Apify Session    │
└─────────────────────────────────────────────────────────────────┘
          │                        │
          ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│  APIFY PLATFORM                                                   │
│                                                                   │
│  ┌──────────────────────────────────────────────────────┐        │
│  │  ACTOR (Node.js + Puppeteer/Playwright)              │        │
│  │                                                       │        │
│  │  1. Browser → Sales Navigator (user session)          │        │
│  │  2. Apollo.io API → search + enrich                   │        │
│  │  3. HTTP → web research (company, news, jobs...)      │        │
│  │  4. Anthropic API → pain/solution assessment          │        │
│  │  5. Merge all data → JSON output                      │        │
│  └──────────────────────────────────────────────────────┘        │
│                     │                                             │
│                     ▼                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐           │
│  │ Default      │  │ Archive      │  │ Session Pool  │           │
│  │ Dataset      │  │ Datasets     │  │ (LinkedIn)    │           │
│  │ (current)    │  │ (versioned)  │  │               │           │
│  └─────────────┘  └──────────────┘  └───────────────┘           │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│  EXTERNAL SERVICES                                                │
│                                                                   │
│  LinkedIn Sales Navigator  (browser only, no API)                │
│  Apollo.io API             (search + enrichment, Basic tier)     │
│  Anthropic API             (Claude, pain/solution LLM)           │
│  Web sources               (company sites, Crunchbase, news,    │
│                              press releases, job postings)       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Technology stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Language** | Node.js 18+ | Apify SDK native support |
| **Browser automation** | Puppeteer or Playwright | Required for Sales Navigator (no API). User-provided locked session. |
| **Platform** | Apify | Actor hosting, dataset storage, session pool, webhooks, REST API |
| **Lead enrichment** | Apollo.io API (Basic tier) | Search by name+company, enrich with email/phone/company data |
| **Web research** | HTTP fetches (Cheerio or similar for parsing) | Company site, Crunchbase, news, press, job boards |
| **LLM** | Anthropic API (Claude) | Pain point summary + solution fit scoring (1--5 + paragraph) |
| **Consumer** | Claude for Mac | Triggers actor, polls status, fetches dataset via Apify REST API |
| **Schema** | JSON Schema (draft 2020-12) | `lead-list-schema.json` -- 43 fields per lead |
| **VCS** | Git / GitHub | Separate repo, conventional commits, branch workflow |
| **Dev tooling** | Cursor IDE | `.cursor/rules/apify-actor.mdc` scoped to this actor |

---

## 3. Data flow (step by step)

```
INPUT                    PROCESSING                          OUTPUT
─────                    ──────────                          ──────
salesNavigatorUrl    →   1. Open SN in browser           →   leads[] (raw SN data)
sessionId/Ref        →      with user session
sinceRunId           →   2. For each lead:
fullRefresh          →      a. Apollo search+enrich      →   leads[] + Apollo data
targetCriteria       →      b. Web research              →   leads[] + research data
maxLeads (def: 50)   →      c. Merge by name+company     →   leads[] (unified)
                         3. Batch: Anthropic assessment   →   leads[] + pain/solution
                         4. Validate vs schema            →   JSON dataset
                         5. Write to Apify dataset        →   Default dataset (replace)
                         6. Archive previous dataset      →   Named archive dataset
                         7. Notify (webhook, optional)    →   Claude Mac notified
```

---

## 4. Actor input schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `salesNavigatorUrl` | string | Yes | Sales Navigator lead list or search URL |
| `sessionId` / `sessionRef` | string | Yes | Reference to Apify-stored browser session (user logged into LinkedIn) |
| `sinceRunId` | string | No | Previous run ID for incremental mode (only new leads) |
| `fullRefresh` | boolean | No | Ignore incremental, do full pull (monthly refresh) |
| `targetCriteria` | object | No | Filtering: `industry`, `jobTitles[]`, `geography`, `companySizeMin/Max`, `revenueMin/Max` |
| `maxLeads` | number | No | Default 50. Cap leads per run. |

**Session handling:** User logs into LinkedIn in a browser, saves session to Apify (Session Pool or input cookie). Actor reuses that session and navigates to `salesNavigatorUrl`.

---

## 5. Actor output schema

Output is a JSON dataset conforming to `../lead-list-schema.json` (43 fields per lead).

**Field categories:**

| Category | Fields | Source |
|----------|--------|--------|
| **Identity** | `first_name`, `last_name`, `full_name`, `linkedin_profile`, `job_title`, `title` | Sales Navigator |
| **Company** | `merchant_name`, `domain`, `company_domain`, `company_linkedin`, `legal_entity`, `industry` | SN + Apollo + Research |
| **Contact** | `work_email`, `general_email`, `phone` | Apollo |
| **Location** | `location`, `address`, `location_1`, `region`, `country_code` | SN + Apollo |
| **Metrics** | `estimated_sales_yearly_adjusted`, `estimated_sales_monthly_adjusted`, `estimated_visits_per_month`, `employee_count`, `rank_percentile`, `rank`, `annual_revenue`, `company_size` | Apollo + Research |
| **Social** | `youtube_link`, `instagram_link`, `facebook_link`, `pinterest`, `twitter` | Research |
| **Research** | `description`, `company_table_data`, `product_images`, `growth_indication`, `profile_history`, `platform` | Research |
| **AI assessment** | `pain_point_summary`, `solution_fit_score` (1--5), `solution_fit_paragraph` | Anthropic |
| **Outreach** | `loom_video`, `currency_code` | Manual / downstream |

Full field-level detail: `../lead-list-schema.json`
CSV column mapping: `../lead-list-csv-mapping.md`

---

## 6. External service contracts

### Apollo.io API (Basic tier)
- **Endpoints used:** People Search, People Enrichment
- **Merge key:** `first_name` + `last_name` + `company_domain`
- **Rate limits:** Backoff on 429; configurable max requests per run
- **Auth:** `APOLLO_IO_API_KEY` in Apify env

### Anthropic API
- **Model:** Claude (version TBD at implementation)
- **Usage:** One call per lead (or batched) for pain/solution assessment
- **Output:** `pain_point_summary` (string), `solution_fit_score` (1--5 int), `solution_fit_paragraph` (string)
- **Auth:** `ANTHROPIC_API_KEY` in Apify env

### LinkedIn Sales Navigator
- **Access method:** Browser automation with user-provided session (no API, no automated login)
- **Session:** Stored in Apify Session Pool or passed as input
- **Risk:** Session may expire; actor should fail gracefully and report

### Apify REST API (consumed by Claude Mac)
- **POST** `/v2/acts/{actorId}/runs` -- trigger run with input JSON + API token
- **GET** `/v2/actor-runs/{runId}` -- poll status until SUCCEEDED/FAILED
- **GET** `/v2/datasets/{datasetId}/items` -- fetch lead list JSON
- **Auth:** Apify API token configured by user in Claude Mac

---

## 7. Infrastructure requirements

### Apify platform
- Actor deployment (Apify CLI or GitHub integration)
- Default dataset (current lead list)
- Named/archive datasets (versioned by run ID or timestamp)
- Session Pool (LinkedIn browser session storage)
- Optional webhook for "dataset replaced" notification
- Memory/timeout: defaults, tune after first runs
- No proxy (local IP only)

### GitHub repository
- Separate repo: `apify-lead-actor`
- Structure: see `../REPO_BASELINE.md`
- Git workflow: branch-based (`feature/*`, `fix/*`, `docs/*`, `refactor/*`), conventional commits, no direct main push

### Secrets (Apify environment variables)

| Variable | Required | Service |
|----------|----------|---------|
| `APOLLO_IO_API_KEY` | Yes | Apollo.io |
| `ANTHROPIC_API_KEY` | Yes | Anthropic |
| `WEBHOOK_URL` | No | Notification endpoint |

Apify API token is user-side (Claude Mac config), not stored in actor.

### User-side prerequisites
- LinkedIn Sales Navigator Personal subscription
- Browser helper/extension to capture session into Apify
- Claude for Mac with Apify API token configured

---

## 8. Data lifecycle

```
Run N-1 (previous)          Run N (current)
──────────────────          ───────────────
Default Dataset ──────┐
                      │    Actor produces new dataset
                      │         │
                      ▼         ▼
               Archive      Default Dataset (replaced)
               (named by       │
                run ID)        ▼
                           Notify (webhook / Apify notification)
                               │
                               ▼
                           Claude Mac fetches via API
```

- **Incremental:** `sinceRunId` provided → actor returns only new leads (output is still the full current list)
- **Full refresh:** `fullRefresh: true` → monthly, re-pull all leads
- **Archive retention:** Define TTL policy for old datasets (GDPR)

---

## 9. Compliance (EU / GDPR)

| Requirement | Implementation |
|-------------|---------------|
| Legal basis | Legitimate interest for B2B outreach |
| Data storage | Apify platform (EU region if available) |
| Data retention | Archive datasets with TTL; document in actor README |
| Data subject rights | Document process for deletion requests |
| No automated login | User provides session manually; reduces LinkedIn ToS risk |

---

## 10. Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| LinkedIn blocks/restricts session reuse | High | Manual session + low request rate; document run frequency guidance |
| Apollo Basic rate limit exceeded | Medium | Backoff on 429; configurable max requests per run |
| Apify free tier limits (runtime, storage) | Medium | 50 leads/run cap; archive cleanup policy |
| Session expiry mid-run | Medium | Detect auth failure early; fail gracefully with partial results |
| Schema drift between planning docs and actor | Low | Canonical schema in this folder; copy to actor on release |
| Anthropic API cost per lead | Low | Monitor token usage; batch prompts where possible |
