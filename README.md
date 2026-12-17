# 📣 Brand Reputation Monitor

**Live app: https://knarf24.github.io/brand-monitor/**

Small businesses rarely know what people say about them online, and checking every news site and forum by
hand takes hours. Type a brand, product or name and this app gathers what **news sites (GDELT), Reddit,
Hacker News and Mastodon** said about it, **scores every mention by mood** and shows:

- a **mood score** from 0 to 100 (50 = neutral) and the share of positive, neutral and negative mentions
- mood **per source** and **per day**
- what people **praise** and what they **complain about** (most used words and phrases)
- the most positive and most negative mentions, with links
- an **early warning** when complaints rise (or fall) in the last 24 hours
- a CSV download of every mention
- **Score your own text**: paste reviews or posts from places the app can't read (X, Facebook, Google reviews)

A scheduled GitHub Actions job checks the names in [`watchlist.json`](watchlist.json) twice a day (adding
Google News) and keeps their history in [`data/`](data), so the page can show how the mood changes over weeks.

## Python everywhere

| Where | What runs |
|---|---|
| Web page | `monitor.py` + VADER in the browser with [Pyodide](https://pyodide.org) (`web/`) |
| Scheduled job | `python collect.py --watchlist` (`.github/workflows/pages.yml`) |
| Your computer | `python collect.py "Spotify" --days 7` prints a report (no installs needed) |

`monitor.py` builds the search links, reads each source's reply into one "mention" format, scores each mention
with [VADER](https://github.com/cjhutto/vaderSentiment) (a sentiment model made for social media text, bundled
in `vaderSentiment/`, MIT) plus business words it doesn't know (recall, lawsuit, outage, layoffs, soars,
award…), and sums it all up.

## Tools used

Python (running in the browser with Pyodide), VADER sentiment scoring, public data from GDELT, Reddit, Hacker News, Mastodon and Google News, JavaScript, and GitHub Actions.

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture/architecture-dark.svg">
  <img src="docs/architecture/architecture-light.svg" alt="Brand Monitor architecture: a small business types a brand name on the web page served by GitHub Pages. The page asks monitor.py with VADER (in Pyodide) for search links, fetches GDELT, Reddit, Hacker News and Mastodon live from the browser, and sends the replies back to Python for mood scoring. Twice a day a GitHub Actions job runs collect.py for the watchlist with the same monitor.py, also reads Google News, and writes the mood history that is published with the site." width="640">
</picture>

The live check runs entirely in the visitor's browser. The twice-daily watchlist job uses the same `monitor.py` and keeps the history the page charts.
Every box is linked to the code it describes in the [interactive version](https://frank-ncube-portfolio.vercel.app/architecture/brand-monitor.html).
The diagram was made with [Archify](https://github.com/tt-a1i/archify) from `docs/architecture/architecture.archify.json`, checked against commit `619e95f`.

## Honest notes

- **X (Twitter) is not included**: its API is paid. Mastodon is a free alternative, and you can paste X posts
  into "Score your own text". Bluesky's public search now needs a login, so it is left out.
- Reddit blocks requests from GitHub's servers (403), so the scheduled job usually has no Reddit data; the web
  page still tries Reddit from your browser.
- Google News has no "allow other websites" header, so only the scheduled job reads it.
- Free services may limit how often they are asked. If one fails, the rest still count.
- Mood scoring is English only, news is scored on the headline, and sarcasm fools it. Use it as a quick pulse.

## Run the tests

```
pip install pytest
python -m pytest -q tests
```

## Fast loading

The page shows straight away and Python starts in the background, so nothing waits on a
"Starting Python" screen. Anything that needs Python simply waits for it if you are quicker.

- **Saved on the device** (`web/sw.js`): after the first visit, Python (Pyodide) and its packages are kept in
  the browser, so a refresh or a later visit doesn't download them again. Every app on the same site shares
  that one saved copy. The app's own files are still fetched fresh, so updates show up right away.
- **Quick restart** (`web/pyfast.js`): the first visit also saves a snapshot of a freshly started Python.
  Later visits restore it instead of starting Python from scratch (about 1.2 s down to 0.3 s on a laptop).
  If the snapshot can't be used (for example after a Pyodide upgrade), Python starts normally and a new one
  is saved.
- `build_site.sh` writes the Pyodide version into `sw.js`, so upgrading `web/pyodide/` needs no other change.
