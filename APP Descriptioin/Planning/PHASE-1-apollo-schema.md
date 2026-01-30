# Phase 1 -- Apollo Enrichment + Output Schema

> **Self-contained.** This document covers everything needed to implement Phase 1.
> For project orientation: `INDEX.md` | For architecture: `ARCHITECTURE.md`

---

## Context header

| Key | Value |
|-----|-------|
| **Phase** | 1 of 5 |
| **Depends on** | Nothing (first phase) |
| **Blocks** | Phase 2 (browser + SN) |
| **Goal** | Actor accepts company/contact search params, calls Apollo API, outputs enriched JSON conforming to the lead list schema |
| **Browser required** | No (API-only phase) |
| **Secrets required** | `APOLLO_IO_API_KEY` |

---

## What this phase delivers

A working Apify actor that:
1. Accepts input (company names, domains, or search criteria)
2. Calls Apollo.io API to search and enrich leads
3. Outputs a validated JSON dataset per `lead-list-schema.json`
4. Handles rate limits with exponential backoff
5. Establishes the project repo structure per `REPO_BASELINE.md`

This phase proves the data pipeline end-to-end **without** browser complexity.

---

## Implementation steps

### Step 1.1 -- Repository setup
- Create GitHub repo `apify-lead-actor`
- Apply folder structure from `../REPO_BASELINE.md`:
  ```
  src/main.js, src/apollo/client.js, src/merge.js, src/output.js
  schemas/lead-list-schema.json
  .cursor/rules/apify-actor.mdc
  .env.example, .gitignore, package.json
  ```
- Initialize Apify SDK (`apify` npm package)
- Set up Cursor rules per `../REPO_BASELINE.md` section 4
- Branch: `feature/phase-1-apollo-schema`

### Step 1.2 -- Input schema (Phase 1 subset)
Define `src/input_schema.json` for Phase 1 (browser fields added in Phase 2):

```json
{
  "title": "Lead Actor Input (Phase 1)",
  "type": "object",
  "properties": {
    "searchCriteria": {
      "type": "object",
      "description": "Apollo search params: company names, domains, job titles, industry, geography",
      "properties": {
        "companyDomains": { "type": "array", "items": { "type": "string" } },
        "companyNames": { "type": "array", "items": { "type": "string" } },
        "jobTitles": { "type": "array", "items": { "type": "string" } },
        "industry": { "type": "string" },
        "geography": { "type": "string" },
        "companySizeMin": { "type": "number" },
        "companySizeMax": { "type": "number" }
      }
    },
    "maxLeads": { "type": "number", "default": 50 }
  }
}
```

### Step 1.3 -- Apollo API client (`src/apollo/client.js`)
Implement two functions:

**`searchPeople(criteria)`**
- Calls Apollo People Search API
- Input: search criteria (job titles, company, geography, etc.)
- Output: array of person objects (name, email, phone, company, title, etc.)
- Pagination: iterate until `maxLeads` reached or results exhausted

**`enrichPerson(person)`**
- Calls Apollo People Enrichment API
- Input: person identifier (email, LinkedIn URL, or name+company)
- Output: enriched person object with additional fields

**Rate limiting:**
- Track requests per minute
- On HTTP 429: exponential backoff (1s, 2s, 4s, 8s... max 60s)
- Configurable `maxApolloRequests` per run (default: unlimited within rate limits)
- Log rate limit events

### Step 1.4 -- Data mapping (Apollo → lead schema)
Map Apollo API response fields to `lead-list-schema.json` keys:

| Apollo field | Schema key |
|-------------|-----------|
| `first_name` | `first_name` |
| `last_name` | `last_name` |
| `name` | `full_name` |
| `linkedin_url` | `linkedin_profile` |
| `title` | `job_title` |
| `email` | `work_email` |
| `phone_numbers[0]` | `phone` |
| `organization.name` | `merchant_name` |
| `organization.primary_domain` | `domain`, `company_domain` |
| `organization.linkedin_url` | `company_linkedin` |
| `organization.estimated_num_employees` | `employee_count`, `company_size` |
| `organization.industry` | `industry` |
| `organization.annual_revenue` | `annual_revenue` |
| `city` / `state` / `country` | `location`, `location_1`, `region`, `country_code` |

Fields not available from Apollo in Phase 1 (populated in later phases):
- `pain_point_summary`, `solution_fit_score`, `solution_fit_paragraph` → Phase 4
- `company_table_data`, `product_images`, `growth_indication` → Phase 3
- `loom_video` → manual/downstream
- Social links (`youtube_link`, `instagram_link`, etc.) → Phase 3

### Step 1.5 -- Output builder (`src/output.js`)
- Takes array of mapped lead objects
- Validates each against `schemas/lead-list-schema.json` (use `ajv` or similar)
- Sets missing/unavailable fields to `null`
- Returns clean array ready for Apify dataset

### Step 1.6 -- Actor entry point (`src/main.js`)
```
1. Read input from Apify
2. Call Apollo search with criteria
3. For each result, call Apollo enrich
4. Map to lead schema
5. Validate output
6. Push to Apify default dataset
7. Log summary (leads found, leads enriched, errors)
```

### Step 1.7 -- Local testing + deploy
- Test locally with `apify run` and sample input
- Verify output matches schema (all 43 fields present, correct types)
- Deploy to Apify platform
- Verify dataset is accessible via Apify API

---

## Acceptance criteria

- [ ] Repo created with structure per `REPO_BASELINE.md`
- [ ] Actor accepts search criteria input and calls Apollo API
- [ ] Apollo rate limiting works (backoff on 429, respects limits)
- [ ] Output JSON conforms to `lead-list-schema.json` (all fields present, correct types, nulls for unavailable)
- [ ] Dataset is written to Apify and fetchable via API
- [ ] Up to 50 leads per run (configurable via `maxLeads`)
- [ ] `.env.example` documents `APOLLO_IO_API_KEY`
- [ ] No secrets in code
- [ ] Conventional commit history on `feature/phase-1-apollo-schema` branch

---

## Risks specific to this phase

| Risk | Mitigation |
|------|-----------|
| Apollo Basic tier rate limits unknown | Implement conservative backoff; add `maxApolloRequests` config; document "check Apollo dashboard" |
| Apollo field mapping may not cover all schema fields | Set unmapped fields to `null`; document which fields come from which phase |
| Schema validation too strict for nullable fields | Use `["type", "null"]` pattern already defined in schema |

---

## Files referenced

- `../lead-list-schema.json` -- canonical output schema
- `../REPO_BASELINE.md` -- repo structure, Git workflow, env vars
- `../lead-list-csv-mapping.md` -- CSV column mapping (for verification)
