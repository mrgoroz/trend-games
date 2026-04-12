---
name: run-trend-game
description: Use when you want to run the full trend game pipeline: fetch the current top Google Trend, generate a web game for it, test it, and deploy it to GitHub Pages
---

# Run Trend Game

## Overview

Orchestrates the full pipeline: fetch trend → create game → QA test → deploy. QA is handled by the autonomous `qa-game-agent`, which loops through checks and fixes until the game passes or hits its attempt limit.

## Pipeline

```
fetch-trend → create-game → qa-game-agent → [pass] → deploy-game → done
                                           ↓ [fail after 5 attempts]
                                     log error → exit cleanly
```

## Steps

### Step 1 — Fetch the trend

Use the `fetch-trend` skill.

If you get `ERROR: Could not fetch trends`, log it and stop:
```
echo "[$(date)] ERROR: fetch-trend failed" >> ~/.trend-game-agent/errors.log
```

### Step 2 — Create the game

Use the `create-game` skill with the TREND, CATEGORY, and CONTEXT from Step 1.

### Step 3 — QA the game

Dispatch the `qa-game-agent` with `GAME_PATH` from Step 2. The agent will autonomously run all checks, fix any failures it finds, and loop until the game passes or hits its 5-attempt limit. It returns either `QA RESULT: PASS` or `QA RESULT: FAIL`.

### Step 4 — Handle QA result

**If QA RESULT: PASS** → go to Step 5.

**If QA RESULT: FAIL:**
```bash
mkdir -p ~/.trend-game-agent
echo "[$(date)] FAILED QA. Trend: <TREND_NAME>. Failures: <FAILURES>" >> ~/.trend-game-agent/errors.log
```
Then exit cleanly. Do not deploy a failing game.

### Step 5 — Deploy

Use the `deploy-game` skill with GAME_PATH, TREND_NAME, and GAME_TYPE from Step 2.

### Step 6 — Report

Output a summary:
```
✅ Done!
Trend: <TREND_NAME>
Game type: <GAME_TYPE>
Live at: https://mrgoroz.github.io/trend-games/games/<DIRNAME>/
Gallery: https://mrgoroz.github.io/trend-games/
```

## Notes

- Always run all steps in order — do not skip QA even if the game looks correct.
- The error log at `~/.trend-game-agent/errors.log` accumulates over time — do not delete it.
- Each run should complete in one session regardless of how many QA retries are needed.
