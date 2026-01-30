# Phase 5 -- Dataset Versioning + Claude Mac Integration

> **Self-contained.** This document covers everything needed to implement Phase 5.
> For project orientation: `INDEX.md` | For architecture: `ARCHITECTURE.md`

---

## Context header

| Key | Value |
|-----|-------|
| **Phase** | 5 of 5 (final) |
| **Depends on** | Phase 4 (full pipeline: SN + Apollo + Research + LLM must be working) |
| **Blocks** | Nothing (this is the last phase) |
| **Goal** | Implement dataset replace + archive + notification; document Apify API usage for Claude Mac consumption |
| **Browser required** | No (Apify SDK operations) |
| **Secrets required** | `APOLLO_IO_API_KEY`, `ANTHROPIC_API_KEY` (existing), optionally `WEBHOOK_URL` |

---

## What this phase delivers

1. **Dataset versioning:** Each run replaces the default dataset, archives the previous one
2. **Notification:** Webhook or Apify notification when new data is available
3. **Claude Mac integration docs:** Step-by-step API usage for triggering, polling, and fetching
4. **Production readiness:** Error reporting, run metadata, clean dataset lifecycle

---

## Implementation steps

### Step 5.1 -- Dataset replace + archive logic

**Current behavior (Phase 1--4):** Actor pushes to default dataset (appends).

**New behavior:**

```
1. Actor run completes with new lead list (50 leads)
2. Check if default dataset exists and has items
3. If yes:
   a. Copy current default dataset → named archive dataset
      Name: "archive-{previousRunId}-{timestamp}"
   b. Clear default dataset
   c. Push new results to default dataset
4. If no (first run):
   a. Push new results to default dataset
5. Store metadata: { runId, timestamp, leadCount, isIncremental, previousRunId }
```

**Implementation (`src/dataset.js`):**
```javascript
async function publishResults(leads, runInfo) {
  const defaultDataset = await Apify.openDataset();

  // Archive previous if exists
  const previousItems = await defaultDataset.getData();
  if (previousItems.count > 0) {
    const archiveName = `archive-${runInfo.previousRunId || 'initial'}-${Date.now()}`;
    const archive = await Apify.openDataset(archiveName);
    await archive.pushData(previousItems.items);
    // Store archive reference in key-value store
    const kvStore = await Apify.openKeyValueStore();
    await kvStore.setValue('LAST_ARCHIVE', {
      datasetName: archiveName,
      archivedAt: new Date().toISOString(),
      leadCount: previousItems.count,
      runId: runInfo.previousRunId
    });
  }

  // Clear and replace default dataset
  // Note: Apify SDK may require creating a new dataset or using drop+recreate
  await defaultDataset.drop();
  const newDataset = await Apify.openDataset();
  await newDataset.pushData(leads);

  return { datasetId: newDataset.id, leadCount: leads.length };
}
```

### Step 5.2 -- Archive retention policy

**Policy (document in README):**
- Keep last 6 archives (6 months if monthly full refresh)
- On each run: check archive count; if > 6, delete oldest
- Archives are named datasets; can be fetched via Apify API by name

**Implementation:**
```javascript
async function cleanOldArchives(maxArchives = 6) {
  const kvStore = await Apify.openKeyValueStore();
  const archiveList = await kvStore.getValue('ARCHIVE_LIST') || [];

  if (archiveList.length > maxArchives) {
    const toDelete = archiveList.slice(0, archiveList.length - maxArchives);
    for (const archive of toDelete) {
      const dataset = await Apify.openDataset(archive.datasetName);
      await dataset.drop();
    }
    await kvStore.setValue('ARCHIVE_LIST', archiveList.slice(-maxArchives));
  }
}
```

### Step 5.3 -- Notification system

**Option A: Webhook (recommended)**
- Actor calls `WEBHOOK_URL` (env var) on successful run with payload:
  ```json
  {
    "event": "dataset_replaced",
    "runId": "...",
    "datasetId": "...",
    "leadCount": 50,
    "timestamp": "2026-01-30T12:00:00Z",
    "isIncremental": false,
    "newLeads": 12,
    "archivedDataset": "archive-xxx-1738234800000"
  }
  ```
- If `WEBHOOK_URL` not set: skip notification (log only)

**Option B: Apify built-in notifications**
- Use Apify's webhook/notification features (configured in Apify console, not in code)
- Actor just ensures dataset is replaced; Apify handles the notification

**Implement both:** Actor sends webhook if URL is configured; user can also set up Apify console notifications independently.

### Step 5.4 -- Run metadata

Store run metadata in Apify Key-Value Store for debugging and audit:

```json
{
  "runId": "...",
  "startedAt": "2026-01-30T12:00:00Z",
  "completedAt": "2026-01-30T12:05:00Z",
  "input": { "salesNavigatorUrl": "...", "maxLeads": 50, "fullRefresh": false },
  "results": {
    "totalLeads": 50,
    "newLeads": 12,
    "enrichedWithApollo": 48,
    "researchCompleted": 45,
    "llmAssessed": 50,
    "errors": []
  },
  "previousRunId": "...",
  "archivedDataset": "archive-xxx-1738234800000"
}
```

### Step 5.5 -- Claude Mac integration documentation

Create `docs/apify-api-usage.md` in the actor repo with step-by-step instructions:

**1. Trigger a run:**
```
POST https://api.apify.com/v2/acts/{actorId}/runs
Headers: { "Authorization": "Bearer {APIFY_API_TOKEN}" }
Body: {
  "salesNavigatorUrl": "https://www.linkedin.com/sales/lists/...",
  "sessionId": "{stored-session-id}",
  "maxLeads": 50,
  "fullRefresh": false
}
Response: { "data": { "id": "{runId}", "status": "RUNNING" } }
```

**2. Poll run status:**
```
GET https://api.apify.com/v2/actor-runs/{runId}
Headers: { "Authorization": "Bearer {APIFY_API_TOKEN}" }
Response: { "data": { "status": "SUCCEEDED" | "RUNNING" | "FAILED", "defaultDatasetId": "..." } }

Poll every 30 seconds until status != "RUNNING"
```

**3. Fetch dataset (lead list):**
```
GET https://api.apify.com/v2/datasets/{datasetId}/items?format=json
Headers: { "Authorization": "Bearer {APIFY_API_TOKEN}" }
Response: [ { lead1 }, { lead2 }, ... ] (per lead-list-schema.json)
```

**4. Export to CSV (optional):**
```
GET https://api.apify.com/v2/datasets/{datasetId}/items?format=csv
(Column mapping per lead-list-csv-mapping.md)
```

**5. Fetch archive (optional):**
```
GET https://api.apify.com/v2/datasets?name=archive-{runId}-{timestamp}
(Then fetch items from that dataset)
```

### Step 5.6 -- Error reporting

On run failure, store error details in Key-Value Store:
```json
{
  "runId": "...",
  "status": "FAILED",
  "error": "Session expired: LinkedIn returned login page",
  "phase": "Phase 2 - Sales Navigator scraping",
  "partialResults": 12,
  "timestamp": "2026-01-30T12:02:00Z"
}
```

Claude Mac can fetch this via: `GET /v2/key-value-stores/{storeId}/records/RUN_STATUS`

### Step 5.7 -- Final integration test

Full end-to-end test:
1. Trigger run with real SN URL + session
2. Verify SN scraping works
3. Verify Apollo enrichment works
4. Verify web research populates fields
5. Verify LLM assessment produces scores
6. Verify default dataset is replaced
7. Verify previous dataset is archived
8. Verify webhook fires (if configured)
9. Verify Claude Mac can fetch results via API
10. Verify CSV export matches `lead-list-csv-mapping.md`

---

## Acceptance criteria

- [ ] Default dataset is replaced (not appended) on each successful run
- [ ] Previous dataset is archived with name `archive-{runId}-{timestamp}`
- [ ] Archive retention: max 6 archives; oldest auto-deleted
- [ ] Webhook fires on successful run (if `WEBHOOK_URL` configured)
- [ ] Run metadata stored in Key-Value Store
- [ ] Error details stored on failure with clear phase identification
- [ ] `docs/apify-api-usage.md` documents trigger, poll, fetch, CSV export, archive access
- [ ] Claude Mac can trigger, poll, and fetch results using documented API calls
- [ ] `.env.example` updated with optional `WEBHOOK_URL`
- [ ] Full end-to-end pipeline works: Input → SN → Apollo → Research → LLM → Dataset → Archive → Notify
- [ ] Output conforms to `lead-list-schema.json`
- [ ] CSV export matches `lead-list-csv-mapping.md`

---

## Schema fields -- final state

After Phase 5, all 43 fields in `lead-list-schema.json` are populated where source data exists:

| Source | Fields |
|--------|--------|
| Sales Navigator (Phase 2) | `full_name`, `first_name`, `last_name`, `linkedin_profile`, `job_title`, `merchant_name`, `company_linkedin` |
| Apollo (Phase 1) | `work_email`, `phone`, `domain`, `company_domain`, `employee_count`, `industry`, `annual_revenue`, `location`, `address`, `region`, `country_code` |
| Web Research (Phase 3) | `description`, `product_images`, `platform`, `growth_indication`, `company_table_data`, social links |
| Anthropic LLM (Phase 4) | `pain_point_summary`, `solution_fit_score`, `solution_fit_paragraph` |
| Manual/downstream | `loom_video` (populated by user after outreach) |
| Computed/merged | `title`, `location_1`, `rank`, `rank_percentile`, `currency_code`, `legal_entity`, `company_size`, `profile_history`, `estimated_sales_*`, `estimated_visits_*` |

---

## Risks specific to this phase

| Risk | Mitigation |
|------|-----------|
| Apify dataset drop+recreate loses dataset ID | Document that `defaultDatasetId` changes per run; Claude Mac should use run's `defaultDatasetId` |
| Archive storage costs on Apify | Retention policy (6 archives max); monitor storage usage |
| Webhook delivery failure | Log webhook errors; Claude Mac should poll regardless (webhook is optional optimization) |
| Claude Mac integration complexity | Provide copy-paste API examples; keep it REST-only (no SDKs required) |

---

## Files referenced

- `../lead-list-schema.json` -- canonical output schema
- `../lead-list-csv-mapping.md` -- CSV export column mapping
- `PHASE-4-llm-assessment.md` -- prerequisite phase
- `ARCHITECTURE.md` -- Apify API contracts (section 6), data lifecycle (section 8)
