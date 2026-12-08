# Tapline Playbooks

Agent skills built on the [Tapline](https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme) API. Tapline returns structured JSON from LinkedIn, Indeed, Google Maps, news and web search, YouTube, TikTok, Instagram and more.

## Skills

| Skill | Use it to | Output |
|---|---|---|
| [`intent-radar`](skills/intent-radar/) | Find companies with buying signals now. Local mode: businesses in a city that just opened, moved, expanded, renovated, changed owner or started hiring for the work you sell. B2B mode: companies that just raised funding, launched a product or posted jobs that need your offer. | Prioritized leads with the event, date, source and decision-maker, as Markdown and CSV |
| [`local-business-leads`](skills/local-business-leads/) | Find local businesses on Google Maps with a gap your offer fills: no website, a Facebook page as the website, an unclaimed listing, few reviews or photos, no replies to reviews, or customers who complain about something you fix. | Prioritized leads with the gap, the proof, the phone and the owner, as Markdown and CSV |
| [`outlier-post-finder`](skills/outlier-post-finder/) | See which posts of any account did far better or worse than its normal post, on YouTube, TikTok, Instagram, LinkedIn or X, and what the winners have in common. | Outliers with their lift, patterns, hooks to test and content ideas, as Markdown and CSV |
| [`influencer-prospecting`](skills/influencer-prospecting/) | Find creators in your niche on TikTok, Instagram or YouTube at the size you want, from nano and micro up to mega. Drops inactive creators and brand accounts. | Ranked creators with fit score, engagement, public contact and risk flags, as Markdown and CSV |
| [`youtube-digest`](skills/youtube-digest/) | Read YouTube videos instead of watching them. Digest the new uploads of the channels you follow, once or every day or week, summarize one video, or ask about any topic and get an answer from the best videos on it. Optionally keep only what is said about one focus. | Notes per video with linked timestamps and quotes, and the themes across videos, as Markdown and CSV |

## Install

**Skills CLI** (Claude Code, Codex, Cursor, Gemini CLI, OpenCode and others):

```bash
npx skills add TaplineData/playbooks
```

**Claude Code plugin:**

```bash
claude plugin marketplace add TaplineData/playbooks
claude plugin install playbooks@tapline
```

**Manual install.** Copy a folder from `skills/` to your agent's skills folder:

| Agent | Project folder | User folder |
|---|---|---|
| Codex, Cursor, Gemini CLI, OpenCode | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

**Agents without skills support.** Give the agent the path or URL of the skill's `SKILL.md` and tell it to follow the file.

## Setup

```bash
export TAPLINE_API_KEY=...
```

Get a key at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme). The free plan has 100 credits and needs no card.

## Example prompts

```text
I run a commercial signage company in Denver, CO. Find businesses within 25 miles that opened, moved or rebranded in the last 30 days, with the decision-maker.
```

```text
We sell a social-media data API. Find US and UK startups that raised funding or launched a creator product in the last 30 days, with the founder.
```

```text
I sell an AI phone receptionist to home-service companies. Find plumbers in Westerville, Dublin, Hilliard and Grove City, Ohio, whose customers complain about missed calls or no call back.
```

```text
Which Duolingo TikToks from the last 3 months did far better than usual, and what do they have in common?
```

```text
We sell a no-pull dog harness in the US. Find 15 micro-influencers on TikTok who post dog training.
```

```text
Give me a digest of @Fireship and @TwoMinutePapers for the last 7 days. Focus on anything about AI.
```

```text
What should a small SaaS company do about post-quantum encryption right now? Use YouTube videos from the last 3 months.
```

## Credits

**intent-radar:** a local run for one city costs about 250 credits, and a hiring-only run about 60. A B2B run for one segment costs about 160.

**local-business-leads:** search costs 2 credits per 20 places, and each review check 3. Four towns with reviews for 40 places cost about 260.

**outlier-post-finder:** 90 days of a TikTok account cost about 10 credits with the winners read. Instagram costs about 30, and YouTube about 35.

**influencer-prospecting:** about 1–2 credits a candidate on TikTok, 3–4 on Instagram and 6 on YouTube, plus the searches. 15 micro creators on TikTok cost about 50.

**youtube-digest:** a digest costs 3 credits per channel plus 2 per new video, so 5 channels with 10 new videos cost about 35. A daily schedule pays the 3 credits per channel on every run.

Each skill gives its estimate before the first call. See [Tapline pricing](https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme#pricing).

## License

MIT
