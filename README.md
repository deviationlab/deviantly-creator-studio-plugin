# Reelbait - Creator Studio for Claude

**Pick better video topics, hooks, and posting times with live short-form creator data.**

Reelbait (by Deviantly) helps TikTokers, YouTubers, and Reels creators discover winning video ideas from small and mid-sized channels, check topic saturation, inspect opening hooks, break down individual videos, optimize local posting hours, and benchmark creators.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `post-ideas` | Find high-performing short-form video ideas from smaller creators in your niche | *"Give me 10 TikTok video ideas in the United States from channels under 150K followers."* |
| `topic-check` | Check whether a topic still has room to grow or is already saturated | *"Is 'pickleball' still rising or already oversaturated in the United States?"* |
| `find-hooks` | Pull top short-form videos to study effective 3–5 second opening hooks | *"Find top short skincare videos under 60 seconds in the United States so I can inspect their hooks."* |
| `video-breakdown` | Break down why one video outperformed its creator's 30-day baseline | *"Break down why this video took off compared to the creator's normal views."* |
| `best-time` | Find optimal posting days and local hours ranked by median views | *"What are the best days and local hours to post TikToks for United States viewers?"* |
| `compare-creators` | Compare 2–10 creators on views, engagement, and posting cadence | *"Compare these 3 creators over the last 30 days on views, engagement, and posting frequency."* |

### Example prompts

- Give me 10 TikTok video ideas in the United States that small channels under 150K followers are winning with right now.
- Check whether "pickleball" in the United States still has low competition or is saturated.
- Find short skincare videos under 60 seconds so I can study strong opening hooks.
- Suggest the best posting days and hours for United States TikTok audiences.
- Compare these 3 creators side by side over the last 30 days.

## Who it is for

TikTok creators, YouTube Shorts creators, Instagram Reels creators, content strategists, talent managers, and social media agencies.

## How to use

1. Enable **Reelbait - Creator Studio** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install deviantly-creator-studio --marketplace deviationlab/reelbait-claude-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask for ideas, saturation checks, hooks, posting hours, video breakdowns, or creator benchmarks in plain language.

## Good to know

- Country filters accept full English country names (such as `United States`, `Vietnam`, or `United Kingdom`) as well as ISO-2 codes (`US`, `VN`, `GB`).
- Best posting times use median views rather than averages so a single outlier video does not skew the schedule.
- Hook discovery returns top candidate video links and metadata; it does not auto-edit or publish videos.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/creator-studio` via OAuth. It reads public creator and video performance data available to your Deviantly account and sends your research questions to that service.
- **Read-only research**: All research tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
