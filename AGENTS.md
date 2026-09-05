# Paiptree News RSS Auto Agent Rules

Scope: `/Users/zoro/company/paiptree-news-rss-auto`

## Task Context

For local collection, workflow, or documentation fixes, start with the relevant code and the README sections that describe it. For workflow work, inspect the workflow files currently present under `.github/workflows/` and the scripts they call, including `rss_scraper.py` when applicable.

For monitoring ownership, runner changes, upload boundaries, or cross-system operating decisions, read `/Users/zoro/vault/_index/map.md` and `/Users/zoro/vault/company/systems/paiptree-news-rss-auto-monitoring.md`. If those dependencies emerge during a local task, consult the canonical context before changing the boundary.

## Operating Boundary

This repo is the execution engine for Paiptree news RSS collection.

Current baseline:

- The scheduled collector workflow was removed from the current repository in commit `e12dc6e`. Check the present workflow files and, when live status matters, guarded GitHub Actions evidence before claiming that a scheduled runner is active. README and vault descriptions may retain the earlier cron design.
- Naver News RSS and Google News RSS keyword feeds are the source.
- `dist/news_payload.json` is the scrape success artifact.
- Upload targets `${PAIPTREE_API_URL}/api/batch/collect-news`.
- `NEWS_INGEST_SECRET` is required for API ingestion.
- Hermes is the monitoring/review layer, not the primary runner.

## Success Criteria

Do not treat zero collected articles as failure by itself.

The healthy no-op case is:

```text
payload generated
upload succeeded
0 payload / 0 upsert
```

Treat failures as scrape chain failure, missing payload artifact, upload failure, authentication failure, or workflow/runtime breakage.

## Approval Boundary

Ask before changing GitHub Actions schedules, repository secrets, ingestion target URLs, production upload behavior, Discord/company notification routes, or any DB/API write path.

Do not print secrets or derived secret values. Do not run raw GitHub CLI `gh`; use `/Users/zoro/.local/bin/gh-safe` only after guard verification.

## Verification

For scraper or workflow changes, run the nearest local check first when practical. Use `python3 rss_scraper.py` only when it is safe for the current environment and will not upload to production.

For GitHub workflow state, prefer guarded `gh-safe` checks and report the workflow status without exposing secrets.

