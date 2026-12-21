# Paiptree News RSS Auto Agent Rules

## Task Context

For local collection, workflow, or documentation fixes, start with the relevant code and the README sections that describe it. For workflow work, inspect the workflow files currently present under `.github/workflows/` and the scripts they call, including `rss_scraper.py` when applicable.

For monitoring ownership, runner changes, upload boundaries, or cross-system operating decisions, consult the canonical operating context kept outside this repo before changing the boundary.

## Operating Boundary

This repo is the execution engine for Paiptree news RSS collection.

Current baseline:

- The scheduled collector workflow (`.github/workflows/news.yml`) was removed from the current repository in commit `e12dc6e`. Only the manual `initial-collection.yml` remains. Check the present workflow files and, when live status matters, GitHub Actions evidence before claiming that a scheduled runner is active. Older descriptions outside this repo may retain the earlier cron design.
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

Do not print secrets or derived secret values.

## Verification

For scraper changes, run `python3 rss_scraper.py` locally (after `pip install -r requirements.txt`). The script only fetches the feeds and writes `dist/news_payload.json` and `news_data.csv`; it does not upload. The upload is a separate `curl` step in the workflow.
