# Apify Lead Actor -- Master Index

> **READ THIS FIRST in every new context window.**
> This is the single entry point for the entire project. It tells you what exists, where to find it, and what to read next based on your task.

**Project:** Apify Lead Generation Actor
**Status:** Planning complete -- implementation not started
**Date:** 2026-01-30

---

## What this project is (30-second summary)

An **Apify actor** (Node.js, browser-based) that:

1. Scrapes **LinkedIn Sales Navigator** via user-provided browser session (no automated login)
2. Enriches leads via **Apollo.io API** (search + enrichment, merge by name+company)
3. Performs **web research** (company site, news, Crunchbase, press, job postings)
4. Runs **pain point + solution fit scoring** via **Anthropic API** (1--5 score + paragraph)
5. Outputs **50-lead JSON dataset** consumed by **Claude for Mac** via Apify REST API

Actor code lives in a **separate GitHub repo** (`apify-lead-actor`). This folder holds planning and baseline only.

---

## Document map

Use this table to decide **which document to read** based on your task. You should rarely need more than INDEX + one or two others.

| Document | Location | Read when you need to... |
|----------|----------|--------------------------|
| **INDEX.md** | `Planning/INDEX.md` | Orientation in any new context window |
| **ARCHITECTURE.md** | `Planning/ARCHITECTURE.md` | Understand tech stack, infrastructure, data flow, secrets, compliance |
| **PHASE-1.md** | `Planning/PHASE-1-apollo-schema.md` | Implement or review Apollo enrichment + output schema |
| **PHASE-2.md** | `Planning/PHASE-2-browser-sales-navigator.md` | Implement or review browser scraping + Sales Navigator |
| **PHASE-3.md** | `Planning/PHASE-3-web-research.md` | Implement or review web research sources |
| **PHASE-4.md** | `Planning/PHASE-4-llm-assessment.md` | Implement or review Anthropic pain/solution scoring |
| **PHASE-5.md** | `Planning/PHASE-5-versioning-integration.md` | Implement or review dataset versioning + Claude Mac integration |
| **lead-list-schema.json** | `../lead-list-schema.json` | Canonical JSON schema (all 43 fields) |
| **lead-list-csv-mapping.md** | `../lead-list-csv-mapping.md` | CSV/Excel export column mapping |
| **REPO_BASELINE.md** | `../REPO_BASELINE.md` | Repo structure, Git workflow, Cursor rules, env vars |
| **HANDOVER_REPORT.md** | `../HANDOVER_REPORT.md` | Quick AI handover with immutable decisions |

---

## Phase overview (at a glance)

```
Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4 ──► Phase 5
Apollo +     Browser +    Web          LLM          Versioning +
Schema       Sales Nav    Research     Assessment   Claude Mac
(no browser) + Merge      Sources      (Anthropic)  Integration
```

| Phase | Goal | Depends on | Key deliverable |
|-------|------|------------|-----------------|
| **1** | Apollo enrichment + validated output schema | Nothing | Actor outputs enriched JSON per schema (API-only, no browser) |
| **2** | Browser + Sales Navigator scraping + merge | Phase 1 | Actor scrapes SN with user session, merges with Apollo data |
| **3** | Web research per company | Phase 2 | Company site, news, Crunchbase, press, jobs data populated |
| **4** | Anthropic LLM assessment | Phase 3 | `pain_point_summary`, `solution_fit_score`, `solution_fit_paragraph` per lead |
| **5** | Dataset versioning + Claude Mac integration | Phase 4 | Replace + archive + notify; documented Apify API usage for Claude Mac |

---

## Immutable decisions (do not change without user approval)

- **Session:** User provides Sales Navigator URL + browser session (locked session). No automated LinkedIn login.
- **Jurisdiction:** EU; legitimate interest for outreach (GDPR).
- **Output:** JSON per `lead-list-schema.json`; 50 leads per run; CSV/Excel exportable.
- **Pain/solution:** 1--5 score + one paragraph per lead; computed inside the actor via Anthropic.
- **Incremental:** Only new leads since last run; monthly full refresh.
- **Dataset lifecycle:** New data replaces current dataset, notifies, archives previous.
- **Runtime:** Browser-based on Apify; local IP (no proxies). Actor code in separate GitHub repo.
- **Secrets:** Apollo API key + Anthropic API key in Apify env; never in code.

---

## How to use this documentation system

**Starting a new context window (AI or human):**
1. Read `Planning/INDEX.md` (this file) -- costs ~200 lines of context
2. Based on your task, read **one** phase doc or `ARCHITECTURE.md`
3. If needed, reference `lead-list-schema.json` for field-level detail

**Implementing a phase:**
1. Read `INDEX.md` for orientation
2. Read the specific `PHASE-N.md` for that phase (each is self-contained with steps, acceptance criteria, and relevant schema fields)
3. Read `REPO_BASELINE.md` only if setting up the repo for the first time

**Reviewing architecture or making design changes:**
1. Read `INDEX.md`
2. Read `ARCHITECTURE.md`

This keeps context window usage to **INDEX + 1 document** for most tasks.
