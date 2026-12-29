---
name: find-hooks
description: Find high-breakout short-form videos to inspect for effective opening 3–5 second hooks.
---

# Find Hooks

1. Call `find_hook_candidates` (or query breakout short-form videos from `serving.video_radar`).
2. Do not fabricate spoken opening hooks from caption text alone — label caption-only insights clearly and recommend inspecting the opening 3–5s video/audio.
3. Return ranked candidates with URL, duration, creator followers, views, ER, and `breakout_score`.

- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
