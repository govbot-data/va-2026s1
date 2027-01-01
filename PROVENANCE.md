# Provenance: Virginia 2026, 1st Special Session

This repo is the archive of one finished legislative session: **Virginia 2026, 1st Special Session**
(OpenStates session id `2026S1`, 2026-04-23 to 2026-05-01). It holds only that session's folder:

    country:us/state:va/sessions/2026S1/

| | |
|---|---|
| Bills | 312 |
| Bills with roll-call votes | 299 |
| Roll-call votes | 762 |
| Bills with extracted text | 0 |
| Checked against | Virginia's Legislative Information System (2027-01-01): its `HISTORY.CSV` last changed on 2026-07-30, and the latest action here is from 2026-07-01. 14 bills are incomplete (see Known gaps in README.md) |
| Seeded | 2026-12-06: 299 bills copied unchanged from [`govbot-history/va-legislation-data`](https://github.com/govbot-history/va-legislation-data) @ [`80b7fb2c`](https://github.com/govbot-history/va-legislation-data/tree/80b7fb2c7fd5ba17b308ce983b8e01e4ad831303) ([SEED.md](SEED.md)) |
| Scraped | daily, 2026-12-07 to 2026-12-31 (25 runs, all green), on GitHub-hosted runners: OpenStates' `va` scraper, `csv_bills`; the last run [52967105175](https://github.com/govbot-archive/va-2026s1-scraper/actions/runs/52967105175) |
| Raw scrape | [`govbot-archive/va-2026s1-scraper`](https://github.com/govbot-archive/va-2026s1-scraper) @ [`edeafc5f`](https://github.com/govbot-archive/va-2026s1-scraper/tree/edeafc5f42bb8587dced5480e37346ddf43bd6fc) (the last) |
| Formatted | after each scrape, by Govbot's formatter (`actions/format`). The bill data was last rebuilt on 2026-12-11, into Govbot's current layout (commit [`a9ab2953`](https://github.com/govbot-archive/va-2026s1/commit/a9ab2953)); later scrapes brought nothing new |
| Moved here | 2027-01-01: this repo from `govbot-data/va-2026s1`, the scraper repo from `govbot-openstates-scrapers/va-2026s1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a daily pair ([chihacknight/govbot#449](https://github.com/chihacknight/govbot/pull/449)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/va-2026s1-scraper` and `govbot-data/va-2026s1`.
- Before the first scrape, the session's folder was copied unchanged from `govbot-history/va-legislation-data` (SEED.md),
  so its bills' earlier action and vote logs carry on here with their `first_seen` dates.
- The scraper ran daily from 2026-12-07 to 2026-12-31, after the session had ended. It reads Virginia's bulk data
  files, which stopped updating on 2026-07-30, so it found nothing new after the first runs.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date).
- The extract-text workflow found only empty pages: Virginia's bill pages fill in their text with JavaScript
  (see Known gaps in README.md).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
