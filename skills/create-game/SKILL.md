---
name: create-game
description: Use when you have a trend name and category and need to generate a complete self-contained browser game HTML file themed around that trend
---

# Create Game

## Overview

Generates a complete, self-contained browser game as a single `index.html` file. The game type is chosen based on the trend's category. The game is themed around the trend name.

## Game Type Selection

| Category | Game Type | Description |
|----------|-----------|-------------|
| sports | Arcade | Canvas-based keyboard/click game (e.g., catching balls, dodging, timing) |
| politics | Trivia | Multiple-choice Q&A with 5 questions about current events around the trend |
| entertainment | Puzzle | Matching game, word scramble, or tile-flip memory game |
| tech | Puzzle | Code-themed puzzle or a simple clicker/builder game |
| news | Trivia | General knowledge questions related to the trend topic |

## Steps

1. Receive `TREND`, `CATEGORY`, and `CONTEXT` from the fetch-trend skill output.

2. Choose the game type from the table above.

3. Generate a complete `index.html` file. **All CSS and JS must be inline** (no external files except CDN libraries).

4. The game MUST include:
   - A title that includes the trend name
   - A clear **start screen** with the trend name and a "Play" button
   - Playable **game mechanics** appropriate to the type
   - A **score or progress indicator** visible during play
   - A clear **win condition** AND a clear **lose condition** (both must be reachable)
   - A **"Play Again"** or **"Restart"** button on the end screen
   - Basic **responsive design** (works on mobile at 375px width)

5. Save the file to:
   ```
   /home/golanvm/Documents/trend-game-agent/trend-games/games/YYYY-MM-DD-<slug>/index.html
   ```
   Where:
   - `YYYY-MM-DD` is today's date
   - `<slug>` is the trend name lowercased, spaces replaced with hyphens, special chars removed
   - Example: `2026-04-12-taylor-swift/index.html`

## Quality Requirements

- **No external JS files** that may be unavailable. CDN libraries (e.g., from cdnjs.cloudflare.com) are allowed.
- The game must be **playable without a server** (no fetch/XHR calls at start).
- Win and lose states must show different messages — do not reuse the same screen.
- For trivia games: generate the questions yourself based on general knowledge of the topic. Do not make API calls.
- For arcade games: keep it simple — 60-second timer, or 3 lives, or reach a score target.
- The start screen must have the trend name prominently displayed so players know what the game is about.

## Example Output Structure (Trivia)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Trend Name] — Trivia Game</title>
  <style>/* all styles inline */</style>
</head>
<body>
  <!-- start screen, question screen, result screen -->
  <script>/* all game logic inline */</script>
</body>
</html>
```

## After Saving

Output the full path to the saved file:
```
GAME_PATH: /home/golanvm/Documents/trend-game-agent/trend-games/games/YYYY-MM-DD-<slug>/index.html
GAME_TYPE: <arcade|trivia|puzzle>
TREND_NAME: <trend name>
```
