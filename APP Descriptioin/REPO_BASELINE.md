# Apify Lead Actor – Repo baseline (infrastructure and Git integration)

This document defines the **baseline for the separate GitHub repository** that will host the Apify Lead Generation Actor. No code lives in this webdev repo; the actor is developed in its own repo following this baseline.

---

## 1. Repo purpose and scope

- **Name (suggested):** `apify-lead-actor` or `dripin-apify-lead-actor`
- **Contents:** Apify actor source (e.g. Node.js + Puppeteer/Playwright), input/output validation against [lead-list-schema.json](./lead-list-schema.json), Apollo client, Anthropic client, web research steps, Cursor rules, Git workflow, and docs.
- **Deployment:** Actor is deployed to Apify (Apify CLI or GitHub → Apify). No deployment from this webdev repo.

---

## 2. Suggested repository structure

```
apify-lead-actor/
├── .cursor/
│   └── rules/
│       └── apify-actor.mdc          # Cursor rules for this repo
├── .github/
│   └── workflows/
│       └── lint-and-test.yml        # Optional: lint + unit tests
├── src/
│   ├── main.js                     # Actor entry (Apify SDK)
│   ├── input_schema.json            # Apify input schema
│   ├── linkedin/
│   │   └── sales-navigator.js       # SN scraping (browser)
│   ├── apollo/
│   │   └── client.js                # Apollo API (search + enrich)
│   ├── research/
│   │   └── company-research.js      # Web research (company site, news, etc.)
│   ├── llm/
│   │   └── anthropic.js             # Pain/solution assessment
│   ├── merge.js                     # Merge by name+company
│   └── output.js                    # Build lead list JSON
├── schemas/
│   └── lead-list-schema.json        # Copy or submodule from webdev baseline
├── package.json
├── .env.example                     # APOLLO_IO_API_KEY, ANTHROPIC_API_KEY, etc.
├── .gitignore
├── README.md                        # Setup, env, run locally, deploy to Apify
└── docs/
    └── apify-api-usage.md           # For Claude Mac: trigger, poll, get dataset
```

- **Secrets:** Stored in Apify environment (e.g. Apollo API key, Anthropic API key). `.env.example` documents required vars; no secrets in repo.
- **Lead list schema:** Keep `schemas/lead-list-schema.json` in sync with webdev baseline ([lead-list-schema.json](./lead-list-schema.json)); consider copying on release or documenting the canonical source (this doc).

---

## 3. Git workflow (mandatory)

Align with Dripin/webdev conventions:

- **Branches:** Never commit directly to `main`/`master`. Use:
  - `feature/*` – new features (e.g. `feature/apollo-enrichment`)
  - `fix/*` – bug fixes
  - `docs/*` – documentation only
  - `refactor/*` – refactors
- **Commits:** Conventional commits: `type(scope): description`  
  Examples: `feat(apollo): add search and enrich`, `fix(sn): handle pagination`
- **One topic per branch.** Separate branches for unrelated changes.
- **Before pushing:** Verify branch (e.g. `git status`), run lint/tests if present.
- **Releases:** Tag or release from `main` after merge; Apify deployment can follow tags (e.g. `v1.0.0`).

---

## 4. Cursor rules (for the actor repo)

Create `.cursor/rules/apify-actor.mdc` (or equivalent) in the actor repo with at least:

- **Scope:** This repo is for the Apify Lead Generation Actor only (LinkedIn SN, Apollo, web research, Anthropic, lead list output).
- **Output:** All actor output must conform to `schemas/lead-list-schema.json`.
- **Secrets:** No API keys or tokens in code; use Apify env / `process.env` only; document in `.env.example`.
- **Browser:** Use a single browser/session for Sales Navigator (locked session); no automated login to LinkedIn.
- **Rate limits:** Respect Apollo rate limits (backoff, optional max requests per run); document “check Apollo dashboard” for limits.
- **Git:** Follow the Git workflow above (no direct push to main, conventional commits, one topic per branch).
- **Language/runtime:** Node.js; Apify SDK; Puppeteer or Playwright for browser.
- **EU/GDPR:** Document in README: PII stored in Apify; legitimate interest; retention (e.g. archive TTL).

---

## 5. Environment variables and secrets

Document in the actor repo’s `.env.example` and README; configure in Apify actor’s “Environment variables” / “Secrets”:

| Variable | Required | Description |
|----------|----------|--------------|
| `APOLLO_IO_API_KEY` | Yes (for Apollo) | Apollo.io API key |
| `ANTHROPIC_API_KEY` | Yes (for LLM) | Anthropic API key for pain/solution assessment |
| (Optional) `WEBHOOK_URL` | No | URL to call when dataset is replaced (notify Claude Mac) |

Session for LinkedIn: provided via Apify Session Pool or input (e.g. session ref); not an env var. Apify API token is used by Claude Mac, not by the actor.

---

## 6. Apify platform settings (to document in README)

- **Runtime:** Node.js 18+ (or as required by Apify).
- **Build:** `npm install` (or equivalent).
- **Start:** Entry point per Apify (e.g. `node src/main.js`).
- **Memory / timeout:** Sufficient for browser + 50 leads (suggest starting with Apify defaults; tune after first runs).
- **Storage:** Default dataset for current list; named/archived datasets for previous versions (replace + store old).
- **No proxy** for actor runs (user chose local IP).

---

## 7. Integration with this repo (webdev)

- **Canonical planning and schema** stay in **webdev**:
  - [docs/projects/apify-lead-actor/PLAN.md](./PLAN.md)
  - [docs/projects/apify-lead-actor/lead-list-schema.json](./lead-list-schema.json)
  - [docs/projects/apify-lead-actor/REPO_BASELINE.md](./REPO_BASELINE.md) (this file)
- **Actor code** lives only in the **separate GitHub repo**.
- When schema or plan changes, update this doc and the actor repo’s `schemas/` and README so both stay in sync.

---

## 8. Checklist before first implementation

- [ ] Create new GitHub repo (e.g. `apify-lead-actor`).
- [ ] Add this structure (folders, `.cursor/rules`, `.env.example`, `.gitignore`, README stub).
- [ ] Copy or link [lead-list-schema.json](./lead-list-schema.json) into `schemas/`.
- [ ] Add Cursor rules from section 4.
- [ ] Document Git workflow in README (no main push, branches, conventional commits).
- [ ] Implement per [PLAN.md](./PLAN.md) phases (Apollo first, then browser/SN, research, LLM, versioning).
