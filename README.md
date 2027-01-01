# Virginia legislature: 2026, 1st Special Session (2026S1)

**A finished legislative session, archived.** 2026-04-23 to 2026-05-01 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped daily by Govbot from 2026-12-07 to 2026-12-31, after the
session had ended, until it was archived. It was `govbot-data/va-2026s1` until it moved here.
Before the first scrape, the session's bills were copied in from Govbot's older repo
(`govbot-history/va-legislation-data`, see [SEED.md](SEED.md)), so its record goes back to 2026-07-02.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrapes it was built from | [govbot-archive/va-2026s1-scraper](https://github.com/govbot-archive/va-2026s1-scraper) |
| Its record before the seed | [govbot-history/va-legislation-data](https://github.com/govbot-history/va-legislation-data) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- 14 bills are incomplete: 13 have no actions and SR 2011 is missing. Virginia's data file stopped updating on 2026-07-30, so nothing after 2026-07-01 is here.
- No bill text: Virginia's bill pages fill in their text with JavaScript, so text extraction found only an empty page for each of the 312 bills. Every bill lists its `versions` in `metadata.json`, with links to the official text.

## Layout
`country:us/state:va/sessions/2026S1/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2026-07-13 here; see PROVENANCE.md).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `substance.jsonl`: what the bill says, part by part, and where each part came from

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
