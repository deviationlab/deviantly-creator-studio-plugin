---
name: topic-check
description: Check whether a video topic still has breakout upside or is already saturated.
---

# Topic Check

1. Call `check_topic_saturation` for the topic (14-day window by default).
2. Weigh supply (`total_videos`, `unique_creators`, `saturated_count`) against demand (`median_views`, `breakout_hit_rate_pct`, `small_creator_wins`).
3. Give a direct recommendation: `Green (open)`, `Yellow (competitive — need sharp angle)`, or `Red (saturated)`.

- Always provide full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
