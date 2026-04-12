---
name: qa-game
description: Use when you have a newly created game HTML file and need to verify it loads correctly, has no JS errors, is responsive, and has reachable win/lose states
---

# QA Game

## Overview

Tests a game's `index.html` using Playwright. Checks for console errors, mobile responsiveness, and the presence of win/lose states. Reports PASS or FAIL with specific details.

## Input

Receive `GAME_PATH` from the create-game skill — the full path to the game's `index.html`.

## Steps

### 1. Open the game

Use Playwright to navigate to the game file:
```
file://<GAME_PATH>
```

Take a screenshot and a DOM snapshot to confirm it loaded.

### 2. Check: No JS console errors on load

Monitor console messages during load. Fail if any `console.error` or uncaught exceptions appear.

- Warnings are acceptable — only errors count as failures.

### 3. Check: Start screen visible

Confirm there is a visible "Play", "Start", or "Begin" button on the initial screen.
If no start button exists, check if the game starts automatically (also acceptable).

### 4. Check: Mobile responsiveness

Resize the viewport to **375 × 667** (iPhone SE size).
- Check that no content overflows horizontally (no horizontal scrollbar)
- Check that the main game element is visible and not cut off
- Take a screenshot at mobile size

### 5. Check: Win/lose states exist in DOM

Click the start/play button to begin the game.

Then check the DOM (or page source) for elements that contain any of these texts (case-insensitive):
- "you win", "you won", "winner", "congratulations", "great job"
- "game over", "you lose", "you lost", "try again", "better luck"

These elements may be hidden (display:none) — that is fine. They just need to exist in the DOM.

### 6. Check: Page does not freeze

After clicking start, wait **5 seconds**. Then interact with the page (click somewhere, press a key). Confirm the page is still responsive (no infinite loop / hang).

## Output

If all checks pass:
```
QA RESULT: PASS
```

If any check fails:
```
QA RESULT: FAIL
FAILURES:
- [check name]: [specific reason]
- [check name]: [specific reason]
```

## Notes

- A missing win/lose DOM element is a FAIL — the game must have visible end states.
- A missing start button is only a FAIL if the game also does not auto-start.
- Take screenshots at each major step for debugging.
- If Playwright cannot open the file at all, report: `QA RESULT: FAIL - Could not open game file`.
