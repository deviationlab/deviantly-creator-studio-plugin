---
name: post-ideas
description: Generate actionable short-form video ideas grounded in breakout formats from Deviantly.
---

# Post Ideas

1. Call `get_post_ideas` (or query breakout `serving.video_radar` videos with small/mid creators).
2. Exclude `news_drama` clip-farming and algorithm-bait tags (`#creatorsearchinsights`, `#musteatinmycity`).
3. Output 5–10 concrete, filmable ideas: Hook concept, Format, Why it works, Reference breakout URL.

- For a single round-trip brief (ideas + best posting time + optional topic saturation), call `get_creator_brief`.
- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
