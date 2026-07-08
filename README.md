# Studio AI Hiring — where AI is actually entering Hollywood

A small static site that shows the findings of a single-day hiring census: **every
open job in the film divisions of all seven major studios** (Disney, Netflix, Amazon
MGM, Universal, Paramount, Warner Bros., Sony), and where genuine AI work shows up in
the hiring.

**Live:** https://nileshchristopher.github.io/studio-ai-hiring/

## What's here
- `index.html` — the whole site (one self-contained page: trends at a glance + an
  interactive explorer of all 30 AI roles). No frameworks, no dependencies.
- `data.js` — the data the page reads (`window.DATA`), **auto-generated** — don't edit
  by hand.
- `build_data.py` — regenerates `data.js` from the two CSVs.
- `ai_roles_all_studios_FINAL.csv` — the 30 genuine AI roles, each with a literal
  evidence quote and a link to the original posting.
- `all_film_roles_FINAL.csv` — all 253 film roles, tagged make / sell / support.

## Method (one line)
On a single day in late June 2026, every permanent open posting in each studio's film
division was captured (its total cross-checked against the careers site's own count),
then each description was read for genuine AI content and backed with a literal quote.
Full analysis and per-studio provenance live in a separate private repository.

## Update the site
1. Edit the CSVs (or the analysis repo), then `python3 build_data.py` to refresh `data.js`.
2. `git add -A && git commit -m "update" && git push`.
GitHub Pages redeploys automatically within a minute.

## Run locally
Just open `index.html` in a browser — it works by double-click, no server needed.
