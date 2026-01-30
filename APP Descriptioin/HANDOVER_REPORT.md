# AI Handover Report -- Apify Lead Generation Actor

> **START HERE.** This is the entry point for any new AI or developer context window.
> Read this file (~80 lines), then read `Planning/INDEX.md` for navigation.

**Project:** Apify Lead Generation Actor
**Status:** Planning complete -- implementation not started
**Date:** 2026-01-30

---

## 1. What this is

An **Apify actor** (separate GitHub repo) that:
- Scrapes **LinkedIn Sales Navigator** via user-provided browser session
- Enriches leads via **Apollo.io API** (merge by name + company)
- Does **web research** (company site, news, Crunchbase, press, jobs)
- Runs **pain/solution assessment** via **Anthropic** (1--5 score + paragraph per lead)
- Outputs **50-lead JSON dataset** for **Claude for Mac** to consume via Apify API

**This folder** holds planning and baseline only. No actor code.

---

## 2. Documentation structure

**Routing table -- read the minimum needed for your task:**

| Your task | Read these files (in order) |
|-----------|-----------------------------|
| **First time / orientation** | This file → `Planning/INDEX.md` |
| **Implement a specific phase** | `Planning/INDEX.md` → `Planning/PHASE-{N}-*.md` |
| **Understand architecture / make design changes** | `Planning/INDEX.md` → `Planning/ARCHITECTURE.md` |
| **Check output schema / field details** | `lead-list-schema.json` |
| **Check CSV export mapping** | `lead-list-csv-mapping.md` |
| **Set up the actor repo** | `REPO_BASELINE.md` |
| **Review full plan (legacy)** | `PLAN.md` (original planning doc; now superseded by Planning/ folder) |

**File locations:**

```
APP Descriptioin/
├── HANDOVER_REPORT.md              ← YOU ARE HERE (entry point)
├── PLAN.md                         ← Original plan (reference/legacy)
├── REPO_BASELINE.md                ← Actor repo structure, Git workflow, env vars
├── lead-list-schema.json           ← Canonical JSON schema (43 fields)
├── lead-list-csv-mapping.md        ← CSV/Excel column mapping
└── Planning/                       ← PHASE PLAN DOCUMENTATION
    ├── INDEX.md                    ← Master navigation (read after this file)
    ├── ARCHITECTURE.md             ← Tech stack, infra, data flow, services, compliance
    ├── PHASE-1-apollo-schema.md    ← Apollo enrichment + output schema
    ├── PHASE-2-browser-sales-navigator.md  ← Browser + SN scraping + merge
    ├── PHASE-3-web-research.md     ← Web research sources
    ├── PHASE-4-llm-assessment.md   ← Anthropic pain/solution scoring
    └── PHASE-5-versioning-integration.md   ← Dataset versioning + Claude Mac
```

---

## 3. Immutable decisions (do not change without user approval)

- **Session:** User provides Sales Navigator URL + browser session. No automated LinkedIn login.
- **Jurisdiction:** EU; legitimate interest for outreach (GDPR).
- **Output:** JSON per `lead-list-schema.json`; 50 leads/run; CSV/Excel exportable.
- **Pain/solution:** 1--5 score + paragraph per lead; inside actor via Anthropic.
- **Incremental:** Only new leads since last run; monthly full refresh.
- **Dataset lifecycle:** Replace current, notify, archive previous.
- **Runtime:** Browser on Apify; local IP (no proxies). Code in separate GitHub repo.
- **Secrets:** Apollo + Anthropic API keys in Apify env; never in code.

---

## 4. Phase summary

```
Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4 ──► Phase 5
Apollo +     Browser +    Web          LLM          Versioning +
Schema       Sales Nav    Research     Assessment   Claude Mac
```

| Phase | Status | What it delivers |
|-------|--------|-----------------|
| 1 | Not started | Apollo enrichment + validated JSON output (no browser) |
| 2 | Not started | SN scraping with user session + merge with Apollo |
| 3 | Not started | Company website, news, Crunchbase, press, jobs research |
| 4 | Not started | Anthropic pain/solution assessment per lead |
| 5 | Not started | Dataset replace + archive + notify + Claude Mac API docs |

---

## 5. If you are an AI

1. **Read `Planning/INDEX.md` next** -- it tells you exactly which document to open for your task
2. **Do not** implement actor code in this repo; use `REPO_BASELINE.md` for the separate actor repo
3. **Do** respect `lead-list-schema.json` as the canonical schema
4. **Do** follow Git workflow in `REPO_BASELINE.md` (branches, conventional commits, no main push)
5. **Each phase doc is self-contained** -- you should not need to read all docs for a single phase
