---
name: deploy-game
description: Use when a game has passed QA and needs to be committed to git and deployed to GitHub Pages, and the gallery index.html updated
---

# Deploy Game

## Overview

Commits the new game to the `mrgoroz/trend-games` repo, updates the gallery `index.html`, and pushes to GitHub. The game becomes live at `https://mrgoroz.github.io/trend-games/` within minutes.

## Input

Receive from create-game skill:
- `GAME_PATH`: full path to the game file (e.g., `.../trend-games/games/2026-04-12-taylor-swift/index.html`)
- `TREND_NAME`: the display name of the trend
- `GAME_TYPE`: arcade, trivia, or puzzle

## Steps

### 1. Extract the game directory name

From `GAME_PATH`, extract the subdirectory name (e.g., `2026-04-12-taylor-swift`).
Extract the date part (first 10 chars) and the slug (everything after the date + hyphen).

### 2. Rebuild the gallery index.html

Read all subdirectories inside `/home/golanvm/Documents/trend-game-agent/trend-games/games/`.

For each directory (sorted newest first by directory name), create a game card:
```html
<div class="game-card">
  <div class="trend-name">TREND_NAME</div>
  <div class="game-type">GAME_TYPE</div>
  <div class="date">DATE</div>
  <a href="games/DIRNAME/">Play Game</a>
</div>
```

Where:
- `TREND_NAME` = slug with hyphens replaced by spaces, title-cased (e.g., `taylor-swift` → `Taylor Swift`)
- `GAME_TYPE` = from the directory's metadata OR infer from slug
- `DATE` = format as `April 12, 2026` from the YYYY-MM-DD prefix
- `DIRNAME` = the subdirectory name

Replace the content between `<!-- GAMES_START -->` and `<!-- GAMES_END -->` in `index.html` with the generated cards.

**Important:** Preserve the `<!-- GAMES_START -->` and `<!-- GAMES_END -->` comment markers — they are used for future updates.

### 3. Commit and push

```bash
cd /home/golanvm/Documents/trend-game-agent/trend-games
git add games/<DIRNAME>/
git add index.html
git commit -m "Add game: <TREND_NAME> (<DATE>)"
git push origin main
```

### 4. Output result

```
DEPLOYED: https://mrgoroz.github.io/trend-games/games/<DIRNAME>/
GALLERY: https://mrgoroz.github.io/trend-games/
```

## Notes

- If `git push` fails due to conflicts (another run pushed simultaneously), do `git pull --rebase` then `git push` again.
- The gallery card trend name should use the original `TREND_NAME` (with proper casing), not the slug.
- Game type label in the card should be the value from `GAME_TYPE` (e.g., "Trivia", "Arcade", "Puzzle").
