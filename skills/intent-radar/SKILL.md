---
name: intent-radar
description: Use when the user wants a prospect list of companies showing buying signals right now. It asks what the user sells, to whom and where, then picks triggers from a general catalogue (openings, moves, expansions, new owners or leaders, hiring, complaints in reviews, contract ends, public bids, licences and inspections, incidents, funding, launches, competitor customers) and adds any trigger the user names. Local mode covers one area; B2B mode covers companies anywhere. Each lead comes with the event, its date, the source URL and the likely decision-maker, plus a priority.
license: MIT
argument-hint: "[--offer <what you sell>] [--icp <who buys>] [--area <city and radius, or countries>] [--competitors <names>] [--triggers <events>] [--window <days>]"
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
  --data-urlencode "location=Denver, CO"
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A response that says the resource does not exist costs nothing, and so does a `5xx` error: wait a few seconds and retry once. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=intent-radar).

## Cost

Typical credits for a run:

| Run | Credits |
|---|---:|
| Local: one city and 25 miles, 30 days, all chosen triggers | about 350 |
| Local: add Maps reviews for complaints | about 3 a place |
| Local: hiring events only | about 60 |
| B2B: one segment, 30 days | about 160 |

Each response has an `x-credits-charged` header. Add them up to report the credits used.

A free account starts with 100 credits, so on a free account run one or two triggers. Report the credits used at the end. Reading an article with your own web fetch tool costs no credits.

## Ask the user

The user can answer up front with arguments. Each one answers the question with the same number:

| Argument | Example |
|---|---|
| `--offer` | `--offer "commercial cleaning"` |
| `--icp` | `--icp "restaurants and clinics, 5-50 staff, owner or office manager"` |
| `--area` | `--area "Manchester, NH, 25 miles"` or `--area "US, UK"` |
| `--competitors` | `--competitors "Jani-King, ServiceMaster"` |
| `--triggers` | `--triggers "new locations, contract renewals, complaints"` |
| `--window` | `--window 60` (days) |

The user can also write freely, or mix the two. Take every answer you can from the request first. Then ask the questions that are still open, in one message, before the first call.

Examples:

- `/intent-radar --offer "commercial cleaning" --icp "offices and clinics" --area "Manchester, NH, 25 miles" --window 60`
- "I sell professional cooking equipment to restaurants around Phoenix. Find the ones with a reason to buy now." (Ask about competitors and known triggers.)
- "We install commercial AC. Find businesses in Austin whose customers complain about the heat, and new buildings that need units." (The triggers are complaints and openings.)
- `/intent-radar --offer "payroll software" --icp "restaurant groups with 3+ sites, CFO or owner" --area "US" --triggers "funding, new locations"`
- "Find me leads for my signage company in Denver." (Ask who buys, how far they travel, and the window.)

1. What do you sell?
2. Who buys it: the type of business, its size, and the role that decides?
3. Where do you sell: a city and how far you travel, or which countries and regions?
4. Who competes with you?
5. Which events already tell you that a business needs you now? (It is fine not to know.)
6. How far back to look? (30 days by default, counting today.)

When no user is present, as in a scheduled run, take the answers from the request, choose the rest yourself, and write every choice at the top of the report.

## Choose the triggers

Read [references/triggers.md](references/triggers.md). Then:

1. Keep every trigger the user named. When one is not in the catalogue, turn it into a search as the catalogue's last section describes.
2. Add each catalogue trigger that gives the target customer a reason to buy the offer soon. Write one line per trigger that says why.
3. Drop a trigger only when it cannot apply: for example, contract renewals for an offer that is bought once.
4. Show the list to the user, then start.

At the end, report which triggers gave A leads, so that the user can keep only those next time.

## Pick the mode

The answer to question 3 sets the mode. Read one file and follow it:

- **Local mode:** [references/local.md](references/local.md), for an offer that is sold to sites in one area, such as cleaning, catering, equipment, signage, security or fit-out.
- **B2B mode:** [references/b2b.md](references/b2b.md), for an offer that is sold to companies anywhere, such as software, data or agency services.

Do not mix the two files' sources in one run.

## Find the decision-maker

LinkedIn hides most titles from logged-out visitors, so search engines find most buyers. The mode file lists the buyer titles. Work in this order, and stop when a source names a person with a buyer title at this company:

1. **The event source.** Articles, press releases and job posts often name the owner, the founder or the hiring manager.
2. **DuckDuckGo web search:** `/v1/duckduckgo/search?query=<company> <town> <title> linkedin` (2 credits). Try this first.
3. **Bing people search:** `/v1/bing/search?query=<company> <town> <state> <title> linkedin` (4 credits). Bing does not accept `site:`, so add `linkedin` to the query. Profile results have a `linkedin.com/in` URL and a title that reads "Name - Title at Company".
4. **DuckDuckGo title search** for a name that has no title yet: `<name> <company> linkedin`. DuckDuckGo rejects quotes and `site:`.
5. **The company's own website:** its about, team or leadership page.
6. **LinkedIn profile:** `/v1/linkedin/profile?url=` (2 credits), only for a person you will contact. The current employer is `experience[0].name` and the location is `location`. The title is hidden.

People-data pages (ZoomInfo, RocketReach, The Org) and third-party posts count as sources: write the page in `contact_source`. Check that the person's employer and town match the company: town names repeat across states and countries. A profile that shows the nearest metro area ("Greater Boston" for a New Hampshire site) still matches when the employer is right. At a large company, look for the person who owns the function the offer serves, not the CEO. Record where each name came from. Leave the contact blank when no source names a person; do not guess one.

## Read what they post

For priority A and B rows (a company post can show a new event):

- the `posts[]` on `/v1/linkedin/company?url=` (no extra call: the company response holds the 10 newest posts);
- the buyer's `recentPosts` on their profile (text in `title`, date in `datePublished`, link in `link`).

Keep a post when it names a plan, a problem, a tool the offer replaces, or a need the offer meets. Quote the line and keep the URL. To read a post's comments, call `/v1/linkedin/post?url=` (1 credit; the text is in `description`, and up to 10 comments have `author`, `authorHeadline`, `linkedinUrl` and `text`). Read comments only when a commenter's `authorHeadline` names the company.

## Priority

| Priority | Rule |
|---|---|
| A | A strong event in the window, a named buyer, and a wanted company type |
| B | A strong event in the window and a wanted company type, but no named buyer yet |
| C | A weak event, or a company type the user marked as a weaker fit |

Strong events change what the buyer needs now: an opening, a move, an expansion, a renovation, a new owner or leader, a complaint about the problem the offer fixes, a bid, a contract end, a new licensed site, an incident, funding, a launch, or growth hiring. Routine hiring is weak: a site that always employs the role (housekeepers at a hotel or care home, custodians at a school or hospital) replaces staff all year. When the user does not rank company types, independent and local businesses are the wanted types, and public bodies, hospitals, national chains and large groups are the weaker fit.

Leave out rows that have no date or no source URL, competitors and their staff, and companies the user already works with.

## Freshness

| Signal | Mention in a message when |
|---|---|
| Job post | 30 days old or newer, still open, and not a repost of an older job |
| Article, post or announcement | 30 days old or newer, and checked again within 7 days of sending |

## Output

Write three files and show the summary. Local mode also writes `competitor_sites.csv`.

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

`signal_type` is one of `opening`, `relocation`, `expansion`, `renovation`, `ownership_change`, `leadership_change`, `hiring`, `complaint`, `renewal`, `bid`, `compliance`, `incident`, `funding`, `launch`, `competitor_customer`, `post`.
