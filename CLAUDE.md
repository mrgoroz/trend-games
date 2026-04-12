# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an autonomous agent that generates browser-based games from Google Trends and publishes them to GitHub Pages. It runs on a schedule (hourly), picks the #1 US trend, generates a self-contained HTML game, QA-tests it with Playwright, and deploys it.

The live gallery is at `https://mrgoroz.github.io/trend-games/`.

## Repository Structure

```
trend-game-agent/           ← this repo (agent config, not published)
  trend-games/              ← git repo: mrgoroz/trend-games (published to GitHub Pages)
    index.html              ← gallery page (auto-updated by deploy-game skill)
    style.css               ← gallery stylesheet
    games/
      YYYY-MM-DD-<slug>/
        index.html          ← self-contained game file
    skills/                 ← local copies of skill files (synced from ~/.claude/skills/)
```

## Pipeline Skills

The full pipeline is orchestrated by the `run-trend-game` skill:

1. **`fetch-trend`** — curls the Google Trends RSS feed (`https://trends.google.com/trending/rss?geo=US`), extracts the #1 trend name and infers a category (sports/politics/entertainment/tech/news).

2. **`create-game`** — generates a single `index.html` game file with all CSS/JS inline. Category determines game type: sports→arcade, politics/news→trivia, entertainment/tech→puzzle. Saves to `trend-games/games/YYYY-MM-DD-<slug>/index.html`.

3. **`qa-game`** — dispatched as the `qa-game-agent` subagent. Uses Playwright to open the file, check for JS errors, confirm start screen exists, test mobile at 375×667px, verify win/lose state DOM elements exist, and confirm the page doesn't freeze. Returns `QA RESULT: PASS` or `QA RESULT: FAIL`.

4. **`deploy-game`** — rebuilds the gallery `index.html` (between `<!-- GAMES_START -->` and `<!-- GAMES_END -->` markers), commits the game + updated gallery, and pushes to `origin main`.

## Key Constraints for Games

- All CSS and JS must be **inline** in `index.html` — no external JS files (CDN libraries allowed).
- Games must be **playable without a server** (no fetch/XHR at start).
- Must have: start screen with trend name, score/progress indicator, reachable win condition, reachable lose condition, and a Play Again button.
- Mobile responsive at 375px width.

## Deployment

```bash
cd /home/golanvm/Documents/trend-game-agent/trend-games
git add games/<DIRNAME>/ index.html
git commit -m "Add game: <TREND_NAME> (<DATE>)"
git push origin main
```

If push fails due to concurrent runs: `git pull --rebase && git push origin main`.

## Error Logging

QA failures and fetch errors are logged to `~/.trend-game-agent/errors.log`. Do not delete this file.

## Skills Location

The canonical skill files live in `~/.claude/skills/`. The copies in `trend-games/skills/` are synced via pre-approved `cp` commands in `.claude/settings.local.json`. When modifying skills, update the source in `~/.claude/skills/`.
