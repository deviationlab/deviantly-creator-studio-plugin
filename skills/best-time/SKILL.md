---
name: best-time
description: Recommend the best days and hours to post based on historical median views per country and platform.
---

# Best Posting Time

1. Call `get_best_posting_time` with full `country` name and `platform` (`min_samples >= 20`).
2. Convert `hour_utc` to the target country's local timezone and state sample counts clearly.
3. Highlight the top 3 hour windows and top 2 weekdays by `median_views`.

- Always provide full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
