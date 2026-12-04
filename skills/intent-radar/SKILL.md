---
name: intent-radar
description: Use when the user wants a prospect list of companies showing buying signals right now. Local mode finds businesses in a city that just opened, moved, expanded, renovated, changed owner or started hiring in-house for the work the user sells. B2B mode finds companies that just raised funding, launched a product or posted jobs that need the user's offer. Each lead comes with the event, its date, the source URL and the likely decision-maker, plus a priority.
license: MIT
compatibility: Any agent that can run curl with network access to api.tapline.sh. Needs the TAPLINE_API_KEY environment variable.
allowed-tools: Bash Read Write WebFetch
metadata:
  author: Tapline
  version: "1.0.0"
  homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=intent-radar
  repository: https://github.com/TaplineData/playbooks
  openclaw:
    requires:
      env:
        - TAPLINE_API_KEY
    primaryEnv: TAPLINE_API_KEY
    homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=intent-radar
    tags:
      - gtm
      - lead-generation
      - buying-signals
      - prospecting
      - tapline
---

# Intent Radar

A buying signal is a dated, sourced event that gives a company a reason to buy now. Find these events, tie each one to a company, and find the person who decides. Keep the observed event separate from the sales angle you infer from it.

## Set up

1. Create a free account at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=intent-radar) (100 credits, no card) and copy an API key from the dashboard.
2. `export TAPLINE_API_KEY=<your key>`
3. Every call is a GET to `https://api.tapline.sh` with the header `X-API-Key`. Values hold spaces and commas, so let curl encode them:

```bash
curl -sS -G https://api.tapline.sh/v1/indeed/jobs/search \
  -H "X-API-Key: $TAPLINE_API_KEY" \
  --data-urlencode "query=janitor OR custodian" \
  --data-urlencode "location=Manchester, NH"
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A response that says the resource does not exist costs nothing, and so does a `5xx` error: wait a few seconds and retry once. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=intent-radar).

## Budget

Tell the user the estimate before the first call:

| Run | Credits |
|---|---:|
| Local: one city and 25 miles, 30 days, all events | about 250 |
| Local: hiring events only | about 60 |
| B2B: one segment, 30 days | about 160 |

A free account starts with 100 credits, so on a free account run hiring events only. When no user is present, as in a scheduled run, stop when the budget is spent and report the credits used. Reading an article with your own web fetch tool costs no credits.

## Pick the mode

Agree these with the user first:

- the offer, and who competes with it;
- the area: a city and a radius for local mode, or countries and regions for B2B mode;
- the company types to keep;
- the events that matter;
- the window, 30 days by default, counting today.

Then read one file and follow it:

- **Local mode:** [references/local.md](references/local.md), for an offer that is sold to sites in one area, such as cleaning, catering, signage, security or fit-out.
- **B2B mode:** [references/b2b.md](references/b2b.md), for an offer that is sold to companies anywhere, such as software, data or agency services.

Do not mix the two files' sources in one run.

## Find the decision-maker

LinkedIn hides most titles from logged-out visitors, so search engines find most buyers. The mode file lists the buyer titles. Work in this order, and stop when a source names a person with a buyer title at this company:

1. **The event source.** Articles, press releases and job posts often name the owner, the founder or the hiring manager.
2. **DuckDuckGo web search:** `/v1/duckduckgo/search?query=<company> <town> <title> linkedin` (2 credits). Try this first.
3. **Brave people search:** `/v1/brave-search/search?query=site:www.linkedin.com/in <company> <town> <title>` (5 credits). Write `www.`: Brave refuses `site:linkedin.com/in`. Result titles read "Name - Company".
4. **DuckDuckGo title search** for a name that has no title yet: `<name> <company> linkedin`. DuckDuckGo rejects quotes and `site:`.
5. **The company's own website:** its about, team or leadership page.
6. **LinkedIn profile:** `/v1/linkedin/profile?url=` (2 credits), only for a person you will contact. The current employer is `experience[0].name` and the location is `location`. The title is hidden.

Check that the person's town matches the company: town names repeat across states and countries. At a large company, look for the person who owns the function the offer serves, not the CEO. Record where each name came from. Leave the contact blank when no source names a person; do not guess one.

## Read what they post

For priority A rows only:

- the `posts[]` on `/v1/linkedin/company?url=` (no extra call: the company response holds the 10 newest posts);
- the buyer's `recentPosts` on their profile (text in `title`, date in `datePublished`, link in `link`).

Keep a post when it names a plan, a problem, a tool the offer replaces, or a need the offer meets. Quote the line and keep the URL. To read a post's comments, call `/v1/linkedin/post?url=` (1 credit; the text is in `description`, and up to 10 comments have `author`, `authorHeadline`, `linkedinUrl` and `text`). Read comments only when a commenter's `authorHeadline` names the company.

## Priority

| Priority | Rule |
|---|---|
| A | A dated event in the window, a named buyer, and a company type the user wants most |
| B | A dated event in the window and a wanted company type, but no named buyer yet |
| C | A dated event in the window at a company type the user marked as a weaker fit, such as public bodies or large groups |

Leave out rows that have no date or no source URL, competitors and their staff, and companies the user already works with.

## Freshness

| Signal | Mention in a message when |
|---|---|
| Job post | 30 days old or newer, still open, and not a repost of an older job |
| Article, post or announcement | 30 days old or newer, and checked again within 7 days of sending |

## Output

Write three files and show the summary.

````markdown
# Intent Radar: {offer} in {area}

## Summary
- Mode: {local | b2b}
- Window: {start} to {end}
- Events: {n} at {companies} companies; priority A {a}, B {b}, C {c}
- Dropped: {competitors} competitor rows, {undated} undated, {other} other
- Credits used: {credits}

## Leads
| Priority | Company | Event | Date | Decision-maker | Inferred angle | Source |
|---|---|---|---|---|---|---|
````

`leads.csv`:

```csv
lead_id,priority,company,domain,town,company_type,size,contact_name,contact_title,contact_linkedin,contact_source,phone,inferred_angle,notes
```

`signals.csv`, one row for each event, with the event date in `signal_date` and the day you checked it in `verified_date`:

```csv
lead_id,signal_type,signal_detail,signal_date,verified_date,evidence_url,quote,notes
```

`signal_type` is one of `hiring`, `opening`, `relocation`, `expansion`, `renovation`, `ownership_change`, `funding`, `launch`, `post`.
