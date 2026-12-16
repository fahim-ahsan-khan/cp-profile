# CP Profile

Competitive-programming profile for **Fahim Ahsan Khan**. A static dashboard aggregates solved counts, ratings, and contest history from seven online judges, and refreshes itself on a schedule.

**Live site:** [https://fahim-ahsan-khan.github.io/cp-profile/](https://fahim-ahsan-khan.github.io/cp-profile/)

**Source:** [https://github.com/fahim-ahsan-khan/cp-profile](https://github.com/fahim-ahsan-khan/cp-profile)

[![Live](https://img.shields.io/badge/live-github%20pages-00a372)](https://fahim-ahsan-khan.github.io/cp-profile/)
[![Python](https://img.shields.io/badge/python-3.11-3776AB)](https://www.python.org/downloads/release/python-3110/)
[![Refresh](https://img.shields.io/badge/data%20refresh-every%206%20hours-1c2030)](.github/workflows/update.yml)

## Overview

The published site is a single-page application. `index.html` loads `data.json` in the browser and renders:

- A lifetime solved total, with a per-platform breakdown
- Profile cards that link out to each judge
- Contest rating history for Codeforces, CodeChef, and HackerRank (Chart.js)
- Dark and light themes, persisted in `localStorage`

Python fetchers under `scripts/platforms/` collect the numbers. GitHub Actions writes the result back to `data.json` every six hours, and on demand.

Default handle across platforms: `loop_breaker`.

## Platforms

| Platform | Data source | What is stored |
| --- | --- | --- |
| Codeforces | Official API (`user.info`, `user.status`, `user.rating`) | Rating, max rating, rank, unique accepted problems, contest history |
| LeetCode | Public GraphQL API | Accepted counts by difficulty, global ranking |
| CodeChef | Public profile page | Rating, max rating, solved count, contest history |
| UVa Online Judge | uHunt API | User id, accepted problem count |
| Beecrowd | Profile API, with an HTML fallback | Profile URL, solved count, submission count |
| HackerRank | Public REST API | Solved count, badges, stars, contest rating history |
| LightOJ | Public user API | Solved and tried counts, verdict breakdown |

## Repository layout

```text
.
├── index.html                  # Dashboard UI
├── data.json                   # Generated profile snapshot consumed by the page
├── assets/                     # Avatar images
├── .github/workflows/update.yml
└── scripts/
    ├── update_data.py          # Entry point: fetch all platforms, write data.json
    ├── config.py               # Handles and overrides (environment variables)
    ├── platforms/              # One fetcher module per judge
    └── tests/                  # Parser fixtures and unit tests
```

`Backup/` and `helping data/` are local working copies and captured pages used while building the fetchers. They are not part of the published site.

## Tech stack

- **Frontend:** HTML, CSS, and vanilla JavaScript. No build step.
- **Charts:** [Chart.js 4.4](https://www.chartjs.org/) from a CDN
- **Type:** [Sora](https://fonts.google.com/specimen/Sora) and [Space Mono](https://fonts.google.com/specimen/Space+Mono)
- **Data pipeline:** Python 3.11, `requests`, `cloudscraper`, `curl_cffi`
- **Hosting:** GitHub Pages, served from the repository root
- **Automation:** GitHub Actions

## Run locally

Python 3.11 or newer.

```bash
python -m venv .venv
```

Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
pip install requests cloudscraper curl_cffi
python scripts/update_data.py
python -m http.server 8080
```

macOS and Linux:

```bash
source .venv/bin/activate
pip install requests cloudscraper curl_cffi
python scripts/update_data.py
python -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

Serve the folder over HTTP. Opening `index.html` as a `file://` URL blocks the `fetch` of `data.json`.

To preview the page against the committed snapshot, skip `python scripts/update_data.py` and start the static server only.

## Configuration

Handles and numeric overrides are read from the environment in `scripts/config.py`. Unset variables fall back to the defaults below.

| Variable | Default | Purpose |
| --- | --- | --- |
| `CF_HANDLE` | `loop_breaker` | Codeforces handle |
| `LEETCODE_USERNAME` | `loop_breaker` | LeetCode username |
| `CODECHEF_USERNAME` | `loop_breaker` | CodeChef username |
| `UVA_USERNAME` | `loop_breaker` | UVa username, used when `UVA_USER_ID` is empty |
| `UVA_USER_ID` | `833661` | uHunt user id |
| `HACKERRANK_USERNAME` | `loop_breaker` | HackerRank username |
| `LIGHTOJ_USERNAME` | `loop_breaker` | LightOJ username |
| `BEECROWD_PROFILE_ID` | `74808` | Beecrowd profile id |
| `BEECROWD_SOLVED` | unset | Optional solved-count override |
| `BEECROWD_SUBMISSIONS` | `452` | Submission-count override |
| `BEECROWD_API_TOKEN` | unset | Optional Beecrowd API token |

Example (PowerShell):

```powershell
$env:CF_HANDLE = "loop_breaker"
python scripts/update_data.py
```

`BEECROWD_API_TOKEN` is stored as a GitHub Actions secret. Do not commit tokens or put them in the repository.

## Automation

Workflow: [`.github/workflows/update.yml`](.github/workflows/update.yml)

| Trigger | Behavior |
| --- | --- |
| Schedule | `0 */6 * * *` (every six hours, UTC) |
| `workflow_dispatch` | Manual run from the Actions tab |

The job checks out `main`, installs the Python dependencies, runs `scripts/update_data.py`, and commits `data.json` when the snapshot changes. The commit message is `Auto update CP data`. GitHub Pages then serves the updated file.

Repository variables used by the workflow:

- `BEECROWD_SOLVED`
- `BEECROWD_SUBMISSIONS` (falls back to `452` in the workflow when unset)

## Data contract

`scripts/update_data.py` writes a single JSON document:

```json
{
  "meta": { "lastUpdated": "2026-12-16T08:13:37Z" },
  "codeforces": {},
  "leetcode": {},
  "codechef": {},
  "uva": {},
  "beecrowd": {},
  "hackerrank": {},
  "lightoj": {}
}
```

`meta.lastUpdated` is UTC, formatted as `YYYY-MM-DDTHH:MM:SSZ`. The page reads this file with `cache: "no-store"` and shows the timestamp in the header.

Contest series used by the rating chart live on `codeforces.contests`, `codechef.contests`, and `hackerrank.contests`. Each point is `{ "date", "rating", "name" }`.

## Tests

Beecrowd HTML parsing is covered by a fixture under `scripts/tests/`.

```bash
python -m unittest discover -s scripts/tests -v
```

## Deployment

GitHub Pages publishes the repository root. After a data commit lands on `main`, the live site picks up the new `data.json` on the next page load.

Live URL: [https://fahim-ahsan-khan.github.io/cp-profile/](https://fahim-ahsan-khan.github.io/cp-profile/)

## License

Copyright © 2026 Fahim Ahsan Khan. All rights reserved.
