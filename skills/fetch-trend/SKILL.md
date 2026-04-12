---
name: fetch-trend
description: Use when you need to get the current #1 trending topic from Google Trends in the US, including the topic name and its category
---

# Fetch Trend

## Overview

Fetches the top trending topic from Google Trends (US) using the public RSS feed. Returns the trend name and an inferred category for use in game generation.

## Steps

1. Run this command:
   ```bash
   curl -s "https://trends.google.com/trending/rss?geo=US"
   ```

2. Parse the XML response. The structure is:
   ```xml
   <channel>
     <item>
       <title>Trend Name Here</title>
       <ht:approx_traffic>500K+</ht:approx_traffic>
       <ht:news_item_title>Related news headline</ht:news_item_title>
       ...
     </item>
     ...
   </channel>
   ```
   Take only the **first `<item>`** — that is the #1 trend.

3. Extract:
   - **Trend name**: content of the first `<title>` tag inside the first `<item>`
   - **Context**: content of `<ht:news_item_title>` to understand what the trend is about

4. Infer the category from the trend name and news context:
   - Sports, athletics, game, match, championship, player, team → **sports**
   - Politics, election, president, congress, senate, law, policy, government → **politics**
   - Music, celebrity, actor, actress, singer, TV show, movie, award → **entertainment**
   - Tech, AI, software, startup, phone, app → **tech**
   - Anything else → **news**

5. Output clearly:
   ```
   TREND: <trend name>
   CATEGORY: <sports|politics|entertainment|tech|news>
   CONTEXT: <one sentence about what this trend is>
   ```

## Notes

- If curl fails or returns empty XML, retry once. If it fails again, output `ERROR: Could not fetch trends`.
- Strip any HTML entities from the trend name (e.g., `&amp;` → `&`).
- The trend name should be used as-is (proper casing, no modification).
