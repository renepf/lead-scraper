# Apify Lead Generation Actor – Planning Document

**Status:** Baseline / Planning only (no implementation)  
**Last updated:** 2026-01-30  
**Scope:** LinkedIn Sales Navigator scraping, Apollo enrichment, company research, Claude (Mac) integration for lead list building.

---

## 1. Summary of decisions (from discovery)

| Area | Decision |
|------|----------|
| **Product names** | Claude (Mac), Apify; LinkedIn Sales Navigator Personal; Apollo.io Basic with API |
| **Session / auth** | Locked session: user provides Sales Navigator URL + browser session; dedicated helper (similar to existing extension). Actor extracts data from that context. |
| **Jurisdiction** | EU (GDPR applies). Legitimate interest for outreach; no explicit consent requirement for the data used. |
| **LinkedIn ToS** | Manual / user-assisted actor to reduce automation risk; user drives browser session. |
| **Per-lead fields** | Name, position, company name, legal entity, title, company domain, LinkedIn URL, email, phone, company size, industry, location, pain point summary, profile history, fitting score (1–5), annual revenue, growth indication. See [lead-list-schema.json](./lead-list-schema.json). |
| **Pain / solution** | 1–5 score (1 = no fit, 5 = high fit) + one paragraph per lead. Done **inside** the actor. |
| **Output** | JSON; easy to consume by API or convert to CSV/Excel. 50 leads per run. |
| **Targeting** | Mix: industry, job title, geography, company size, revenue. Medium companies: 50–500 employees or 2M–50M revenue/year; branch/industry. |
| **Incremental** | Only new leads since last run. Monthly full refresh of the list. |
| **Web research** | Company website, news, Crunchbase, press releases, job postings, company URL. |
| **LLM** | Anthropic (inside actor) for pain/solution assessment. |
| **Apollo** | Enrichment + search; merge with LinkedIn by name+company. Rate limit TBD. |
| **Claude Mac** | Trigger actor via Apify API → poll for results; API token configured by user. |
| **Runtime** | Pure browser (no server-side HTTP-only path for SN). Local IP; no proxies. |
| **Code location** | Separate GitHub repo with Cursor rules and Git workflow. |
| **Dataset versioning** | When new data arrives: replace current dataset, send notification, **store** the old dataset (archive). |

---

## 2. Goals and non-goals

**Goals**

- Build an Apify actor that:
  - Uses a **user-provided browser session** (locked session + Sales Navigator URL) to scrape lead and company data from LinkedIn Sales Navigator.
  - Enriches leads via **Apollo.io API** (search + enrichment) and merges by name + company.
  - Performs **web research** (company site, news, Crunchbase, press, job postings) for profiling.
  - Runs **pain point and solution assessment** inside the actor using **Anthropic** LLM (1–5 score + paragraph per lead).
  - Outputs a **JSON lead list** conforming to [lead-list-schema.json](./lead-list-schema.json), consumable by APIs or CSV/Excel.
- Integrate with **Claude for Mac**: user triggers the actor via Apify API, polls for completion, retrieves dataset; API token configured in the app.
- Support **incremental** runs (only new leads since last run) and **monthly full refresh**.
- On new data: **replace** current dataset, **notify**, and **archive** the previous dataset.

**Non-goals (for this plan)**

- No implementation in this repo; actor code lives in a **separate GitHub repo** (see [REPO_BASELINE.md](./REPO_BASELINE.md)).
- No proxy infrastructure; use local IP only.
- No automated login to LinkedIn; session is provided by the user (helper/extension).
- No CRM or email-sending inside the actor; output is data only.

---

## 3. High-level architecture

```mermaid
flowchart LR
  subgraph user [User / Claude Mac]
    Mac[Claude Mac App]
    Helper[Browser Helper / Extension]
  end
  subgraph apify [Apify]
    Actor[Actor Run]
    Store[Dataset Store]
    Archive[Dataset Archive]
  end
  subgraph external [External]
    SN[LinkedIn Sales Navigator]
    Apollo[Apollo.io API]
    Web[Web Research Sources]
    Anthropic[Anthropic API]
  end
  Helper -->|"Session + URL"| Actor
  Mac -->|"Trigger + Token"| Apify
  Actor --> SN
  Actor --> Apollo
  Actor --> Web
  Actor --> Anthropic
  Actor --> Store
  Store -->|"Replace + notify"| Archive
  Apify -->|"Poll / Get dataset"| Mac
```

**Flow (simplified)**

1. User (or Claude Mac) triggers the actor with **input** (target criteria, optional “since” run ID, Sales Navigator URL/session reference).
2. Actor runs in **browser** with the provided session, opens Sales Navigator, extracts lead/company list (up to 50 leads per run).
3. For each lead/company: call **Apollo** (enrichment + search), scrape **web research** sources (company site, news, Crunchbase, press, jobs).
4. Actor calls **Anthropic** to produce pain point summary + solution fit (1–5 + paragraph).
5. Actor **merges** all data by name + company, builds JSON output per [lead-list-schema.json](./lead-list-schema.json).
6. Actor writes result to Apify **dataset**; if this run is “new data”, **replace** default dataset, **notify** (webhook or Apify notification), **archive** previous dataset.
7. Claude Mac **polls** Apify for run completion and **fetches** dataset via Apify API.

---

## 4. Input schema (actor)

To be implemented in the actor repo; suggested shape:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `salesNavigatorUrl` | string | Yes | Sales Navigator lead list or search URL to scrape. |
| `sessionId` / `sessionRef` | string | Yes | Reference to stored Apify session (browser session with user logged into LinkedIn). |
| `sinceRunId` | string | No | Last run ID; actor returns only leads not present in that run (incremental). |
| `fullRefresh` | boolean | No | If true, ignore incremental and do full pull; use for monthly refresh. |
| `targetCriteria` | object | No | Optional: industry, jobTitles[], geography, companySizeMin/Max, revenueMin/Max (for filtering/logging). |
| `maxLeads` | number | No | Default 50; cap leads per run. |

Session handling: “Locked session with URL and browser” = user (or helper) logs into LinkedIn in a browser, saves session into Apify (e.g. Session Pool or input cookie/session). Actor reuses that session and navigates to `salesNavigatorUrl`.

---

## 5. Output schema and lead list structure

Output is a **JSON dataset** that conforms to [lead-list-schema.json](./lead-list-schema.json). The canonical lead list structure (columns / fields) is:

- **Loom Video** → `loom_video`
- **Merchant Name** → `merchant_name`
- **domain** → `domain`
- **First Name** → `first_name`
- **Last Name** → `last_name`
- **Full Name** → `full_name`
- **LinkedIn Profile** → `linkedin_profile`
- **Job Title** → `job_title`
- **Location** → `location`
- **Address** → `address`
- **Company Table Data (Find companies)** → `company_table_data`
- **Estimated Sales Yearly Adjusted** → `estimated_sales_yearly_adjusted`
- **Estimated Sales Monthly Adjusted** → `estimated_sales_monthly_adjusted`
- **Estimated Visits/month** → `estimated_visits_per_month`
- **Employee Count** → `employee_count`
- **Rank Percentile** → `rank_percentile`
- **Product Images** → `product_images`
- **currency_code** → `currency_code`
- **Country Code** → `country_code`
- **Description** → `description`
- **Work Email** → `work_email`
- **youtube_link** → `youtube_link`
- **general_email** → `general_email`
- **instagram_link** → `instagram_link`
- **facebook_link** → `facebook_link`
- **pinterest** → `pinterest`
- **twitter** → `twitter`
- **Platform** → `platform`
- **Location - 1** → `location_1`
- **Region** → `region`
- **Title** → `title`
- **Rank** → `rank`
- **Company Domain** → `company_domain`
- **Company LinkedIn** → `company_linkedin`
- **Phone (2)** → `phone`

Additional fields from discovery (pain/solution, revenue, growth):

- **pain_point_summary** (string)
- **solution_fit_score** (1–5)
- **solution_fit_paragraph** (string)
- **annual_revenue** (number or string)
- **growth_indication** (string)
- **legal_entity** (e.g. LLC, GmbH)
- **company_size** (string/number)
- **industry** (string)
- **profile_history** (string)

Exact mapping and any renames (e.g. “Merchant Name” vs “Company Name”) should stay consistent with [lead-list-schema.json](./lead-list-schema.json) and REPO_BASELINE.

---

## 6. Integration: Claude for Mac and Apify API

- **Trigger:** Claude Mac (or user) calls Apify REST API to **start actor run** (POST) with input JSON and Apify API token.
- **Polling:** Claude Mac polls **run status** (GET run) until status = SUCCEEDED/FAILED.
- **Fetch:** Claude Mac **gets dataset** (GET dataset items) and builds the lead list (e.g. for display, export to CSV/Excel, or further processing).
- **Token:** Apify API token is **configured by the user** (e.g. in Claude Mac extension settings); not hardcoded.
- **Notification (optional):** Actor can call a **webhook** on “dataset replaced” so Claude Mac can show a notification; alternatively rely on polling only.

No code in this repo for Claude Mac; this plan only defines the contract (input, output, Apify API usage).

---

## 7. Infrastructure and code location

- **Actor runtime:** Apify (browser-based).
- **Actor code:** Separate **GitHub repository**; see [REPO_BASELINE.md](./REPO_BASELINE.md) for:
  - Repo structure
  - Cursor rules
  - Git workflow (branches, commits, no direct push to main)
  - Required env/secrets (Apify, Apollo, Anthropic)
- **This repo (webdev):** Holds **planning and baseline only**: PLAN.md, lead-list-schema.json, REPO_BASELINE.md. No actor source code here.

---

## 8. Data lifecycle and versioning

- **Each run** produces one dataset (e.g. default dataset for the actor).
- **If run is “new data”** (incremental or full refresh that changes the list):
  - **Replace** the current default dataset with the new run’s result.
  - **Notify** (e.g. webhook or Apify notification).
  - **Store** the previous dataset (e.g. copy to a named “archive” dataset or keyed storage with run ID / timestamp) so the old list is retained.
- **Incremental:** When `sinceRunId` is provided, actor returns only leads that are new since that run; output is still full list for “current” (or only delta, to be defined in actor spec; recommendation: output full current list, filtering done inside actor).

---

## 9. Phases (implementation later)

Suggested phases for the **separate actor repo** (not executed in this plan):

1. **Phase 1 – Apollo + schema**
   - Implement input/output per lead-list-schema.
   - Apollo-only: input = list of companies/contacts (or search params); output = enriched JSON. No browser.
2. **Phase 2 – Browser + Sales Navigator**
   - Add browser, session handling, and Sales Navigator URL scraping (with locked session + URL).
   - Merge SN data with Apollo; output same schema.
3. **Phase 3 – Web research**
   - Add company website, news, Crunchbase, press, job postings.
   - Map into `company_table_data`, `description`, etc.
4. **Phase 4 – LLM**
   - Integrate Anthropic; pain point summary + solution fit (1–5 + paragraph).
5. **Phase 5 – Versioning and Claude Mac**
   - Replace + notify + archive previous dataset.
   - Document Apify API usage for Claude Mac; optional small “usage doc” in actor repo.

---

## 10. Risks and open points

| Risk / Open point | Mitigation / Next step |
|-------------------|-------------------------|
| LinkedIn blocks or restricts session reuse | Rely on manual session + low request rate; document user guidance (e.g. run frequency). |
| Apollo Basic rate limit unknown | Implement backoff and optional “max requests per run”; document “check Apollo dashboard” in REPO_BASELINE. |
| Apify Free tier limits (run time, storage) | Design for 50 leads/run; monitor storage for archived datasets; consider cleanup policy for old archives. |
| GDPR (EU): storing PII in Apify | Document in actor README: data stored in Apify (EU if available); legitimate interest; retention (e.g. archive TTL). |
| “Location - 1” vs “Location” | Keep both in schema as provided; clarify in actor spec if they mean different things (e.g. city vs full address). |

---

## 11. References

- [lead-list-schema.json](./lead-list-schema.json) – Canonical JSON schema for the lead list.
- [lead-list-csv-mapping.md](./lead-list-csv-mapping.md) – CSV/Excel column mapping from JSON keys.
- [REPO_BASELINE.md](./REPO_BASELINE.md) – Separate actor repo structure, Cursor rules, Git workflow, env vars.
- Apify API: https://docs.apify.com/api/v2  
- Apollo API: https://apolloio.github.io/apollo-api-docs/  
- Anthropic API: https://docs.anthropic.com/
