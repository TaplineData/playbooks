# Tapline Skills

Agent skills built on the [Tapline](https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme) API. Tapline returns structured JSON from LinkedIn, Indeed, Google Maps, news and web search, YouTube, TikTok, Instagram and more.

## Skills

| Skill | Use it to | Output |
|---|---|---|
| [`intent-radar`](skills/intent-radar/) | Find companies with buying signals now. Local mode: businesses in a city that just opened, moved, expanded, renovated, changed owner or started hiring for the work you sell. B2B mode: companies that just raised funding, launched a product or posted jobs that need your offer. | Prioritized leads with the event, date, source and decision-maker, as Markdown and CSV |

## Install

**Skills CLI** (Claude Code, Codex, Cursor, Gemini CLI, OpenCode and others):

```bash
npx skills add TaplineData/skills
```

**Claude Code plugin:**

```bash
claude plugin marketplace add TaplineData/skills
claude plugin install tapline-skills@tapline
```

**Manual install.** Copy `skills/intent-radar` to your agent's skills folder:

| Agent | Project folder | User folder |
|---|---|---|
| Codex, Cursor, Gemini CLI, OpenCode | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

**Agents without skills support.** Give the agent the path or URL of `skills/intent-radar/SKILL.md` and tell it to follow the file.

## Setup

```bash
export TAPLINE_API_KEY=...
```

Get a key at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme). The free plan has 100 credits and needs no card.

## Example prompts

```text
I run a commercial cleaning company in Austin, TX. Find businesses within 25 miles that are hiring cleaners in-house, with the decision-maker.
```

```text
We sell a social-media data API. Find US and UK startups that raised funding or launched a creator product in the last 30 days, with the founder.
```

## Credits

A local run for one city costs about 250 credits, and a hiring-only run about 60. A B2B run for one segment costs about 160. The skill gives its estimate before the first call. See [Tapline pricing](https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=readme#pricing).

## License

MIT
