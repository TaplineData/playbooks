---
name: influencer-prospecting
description: Use when the user wants a list of creators or influencers in a niche on TikTok, Instagram or YouTube for seeding, UGC, affiliate, sponsorship or paid reviews. Finds creators at the size the user wants, from nano (1k–10k) and micro (10k–100k) up to mega, drops inactive creators and brand accounts, and scores each one on niche fit, size, engagement, activity, market and contact path. Returns a ranked list with the public contact and risk flags such as a deal with a competitor, as Markdown and CSV.
license: MIT
compatibility: Any agent that can run curl and jq with network access to api.tapline.sh. Needs the TAPLINE_API_KEY environment variable.
allowed-tools: Bash Read Write WebFetch
metadata:
  author: Tapline
  version: "1.0.0"
  homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=influencer-prospecting
  repository: https://github.com/TaplineData/playbooks
  openclaw:
    requires:
      env:
        - TAPLINE_API_KEY
    primaryEnv: TAPLINE_API_KEY
    homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=influencer-prospecting
    tags:
      - influencers
      - creators
      - social-media
      - lead-generation
      - tapline
---

# Influencer Prospecting

Find creators who post about the user's niche, at the size the user wants, and who still post. The score ranks creators by what their public posts show. It does not prove who their audience is, and it does not prove that a creator is safe for a brand.

## Set up

1. Create a free account at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=influencer-prospecting) (100 credits, no card) and copy an API key from the dashboard.
2. `export TAPLINE_API_KEY=<your key>`
3. Every call is a GET to `https://api.tapline.sh` with the header `X-API-Key`. Let curl encode the values, and save each response to a file:

```bash
curl -sS -G https://api.tapline.sh/v1/tiktok/search/hashtag \
  -H "X-API-Key: $TAPLINE_API_KEY" \
  --data-urlencode "hashtag=mineralsunscreen" \
  -o hashtag_mineralsunscreen.json
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A `403` means a private account: drop it. A `404` or `422` costs nothing. A `5xx` error costs nothing: wait a few seconds and retry once. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=influencer-prospecting).

## Agree the brief

Ask the user for:

- **the niche**, written as one line that says what counts and what does not. Example: "home espresso: counts = espresso machines, grinders, latte art at home; does not count = cafés, pour-over only". Use this line for every niche-fit decision;
- **the platform**: TikTok, Instagram or YouTube;
- **the size**, as a tier or a follower range;
- **the market**: country and language. When the user gives none, do not filter on it, and rate everyone 3 for market;
- **the campaign**: seeding, UGC, affiliate, sponsorship or paid review;
- **competitors**: brands whose partners to flag. When the user names none, flag deals with any brand in the same category;
- **how many creators** the user wants;
- **seed accounts**: the user's own account, and 2–5 local businesses or competitors in the niche, such as cafés and roasters for coffee. People who comment on them and tag them are often the small local creators the user wants.

| Tier | Followers or subscribers | Typical use |
|---|---|---|
| Nano | 1k–10k | Seeding, UGC, many creators at low cost |
| Micro | 10k–100k | Affiliate, seeding, small paid posts |
| Mid | 100k–500k | Paid posts and reviews |
| Macro | 500k–1M | Launches and big campaigns |
| Mega | over 1M | Awareness campaigns |

When the user names a tier, use its range. When the user asks for "micro-influencers" without a number, use 10k–100k and say so.

## Budget

| Call | Credits | Returns |
|---|---:|---|
| TikTok hashtag search | 1 | 30 videos, each with its author's follower count, bio and bio emails |
| TikTok user search | 1 | 10 accounts |
| TikTok profile videos | 1 | up to 35 videos of one creator |
| TikTok following | 1 | 30 accounts that a creator follows |
| Instagram popular search | 3 | about 12 top posts for a term, with each author's numeric ID |
| Instagram post comments | 2 | about 24 comments on one post, with each commenter's handle and numeric ID |
| Instagram basic profile | 1 | followers, bio, `category` and bio emails, by numeric `userId` |
| Instagram profile | 3 | the profile with its 12 newest posts and 12 newest reels |
| YouTube search | 3 | about 20 videos or channels |
| YouTube channel | 3 | subscribers, `country`, About links, business email flag |
| YouTube channel videos | 3 | 30 newest videos with views, and the subscriber count |
| Brave web search | 5 | 20 web results |

The API does not show the credits a call used, so add them up from this table as you go.

A list costs the search calls plus the checks. Find 2–3 times as many candidates as the user wants, because many fail the checks; for nano creators on Instagram, find 4–5 times as many, because most are inactive.

| Platform | Credits a candidate | Example |
|---|---:|---|
| TikTok | 1–2 | 15 micro creators: 9 searches and 36 checks, about 50 credits |
| Instagram | 4–10 | 15 micro creators: about 100 credits. Nano creators in one country cost the most, and how many you find depends on the niche: apply the stop rule below |
| YouTube | 6–16 | 8 mid creators: about 100 credits. 10 micro creators: about 150, because narrow searches find many channels that are too small |

Tell the user the estimate before the first call. When half the budget is spent and you have fewer than a quarter of the creators asked for, stop and tell the user what you found. Offer the next step that finds more: other seed accounts, the next tier up, or another platform.

## Find candidates

Big creators come up first in any search. To find small creators, search for content, not accounts, and use narrow terms.

1. **Write 6–10 narrow terms.** Use product names, problems, methods, places and community words, not the broad niche word. For skincare, `#mineralsunscreen`, `#sensitiveskinroutine` and `#rosacea` find smaller creators than `#skincare`. Add the city or country for a local market, such as `#ukrunning` or `#londonrunners`.
2. **Search by platform:**
   - **TikTok:** `/v1/tiktok/search/hashtag?hashtag=<term>` (no `#`). Each video has `author.unique_id`, `author.follower_count`, `author.signature`, `author.signature_emails` and `author.aweme_count`. Filter on size here, before any other call. `/v1/tiktok/search/users?query=` matches names, not topics: use it only to find a creator the user names.
   - **Instagram:** for nano and micro creators, and for one country, start with Brave: `/v1/brave-search/search?query=site:instagram.com <niche words> <city or country>&country=<gb|us|de|…>` (`country` in lower case; do not add `freshness`, it removes most results). Write the niche words in the market's language. Brave snippets often show a follower count, such as "12K followers": it can be months old, so drop only counts far outside the range, then call the profile (3). Then use `/v1/instagram/search/popular?query=<term>`: it returns top posts, mostly from big accounts and shops, with no follower counts and no country filter. Use common two-word phrases with spaces ("vegan baking"). Many terms give a `404`, which costs nothing: try the next term.
     For nano creators in one country, also read the seed accounts: local businesses in the niche, the user's account and its competitors. Their followers are local and in the niche. Get their recent posts with `/v1/instagram/user/posts?handle=` (3), and read the accounts in `collaborators` and in the captions' @mentions. Then read the comments: `/v1/instagram/post/comments?url=` (2) gives about 24 commenters with their numeric `author.id`. Check each one with the 1-credit basic profile, which gives size, bio and `category`, before any 3-credit call. Use businesses as seeds, not creators: a creator's commenters come from everywhere.
   - **YouTube:** `/v1/youtube/search?query=<term>&search_type=video` with narrow how-to and review terms, such as "<product> review" or "<method> for beginners". Add `country=<GB|US|…>` for a market and `upload_date=this_month` to find channels that post now. Small channels show up for narrow video searches, not for channel searches. The results give `channel_id` and the video's views, but no subscriber count. A video's views are a rough sign of the channel's size: for micro and bigger, skip channels whose found video has under 1,000 views. When every `channel_id` is null, retry the search once.
3. **Lookalikes.** When a creator is a strong fit, read the creators they tag or collaborate with in their posts. On TikTok, `/v1/tiktok/user/following?handle=` lists the accounts they follow; it finds few new creators, so use it only when the searches run dry.
4. **Remove duplicates** by handle or channel ID.

## Check each candidate

Run the free and cheap checks first, and stop at the first check a candidate fails.

1. **Not a brand, and not off niche,** from the name and bio you already have (free). Drop shops, brands, retailers, cafés, gyms, media pages, agencies, fan pages and repost accounts. Also drop creators whose bio names another field, such as a fashion creator in a search for fitness. Signs: the name is a company or product, the bio says "official", "shop" or "store", the Instagram `category` is a shop, product or brand type, or the posts are product photos with no person.
2. **Size.** Followers or subscribers inside the range, or up to 25% outside it. Drop the rest. TikTok search results already hold `follower_count`. On Instagram, use `/v1/instagram/basic-profile?userId=<id>` (1) when you have the numeric ID. On YouTube, `/v1/youtube/channels/{channel_id}/videos` (3) gives the subscribers and the activity in one call. Call `/v1/youtube/channels/{channel_id}` (3) only for the creators that pass: it gives `country`, the About links and sometimes an email in `description`.
3. **Active.** Get the newest posts: `/v1/tiktok/profile/videos?handle=` (TikTok; captions in `description`), `recent_posts.posts` and `recent_reels.posts` in `/v1/instagram/profile?handle=` (Instagram: merge both lists, remove duplicates by `id`, and sort by `taken_at`, because they are not in date order), or the channel videos (YouTube: dates are relative text, such as "2 weeks ago"; count a month as 30 days, and a post exactly at the limit is inside it). Skip pinned posts: on TikTok `is_pinned: true`; on Instagram the field is always null, so a post older than the post after it is pinned. Drop a creator whose newest post is older than 30 days, or who has fewer than 3 posts in the last 60 days (YouTube: fewer than 2 videos in 60 days).
4. **Niche fit.** Read the captions or titles of the 10 newest posts yourself, and count the posts that match the niche line from the brief. Do not count by keywords: a pet-lifestyle post can name a dog without being about training. When the captions are only hashtags, judge from the hashtags and say so. Drop a creator with 4 or fewer of 10: the brand needs a creator whose audience comes for the niche.
5. **Market.** Check the country and language from the bio, the post locations, the caption language (`description_language` on TikTok), the spelling, and `country` on a YouTube channel. TikTok and Instagram give no country field, and the TikTok `region` search parameter does not filter by country. Drop a creator when the bio, the post locations or `country` name another country, or when two indirect signs point to another country, such as spelling and currency. Flag the market as unclear when nothing names it.

## Score

Rate each part from 1 to 5 (use 2 and 4 for values between the columns), then `fit_score = round(sum(rating / 5 × weight))`. Rank by `fit_score`, highest first. When two creators have the same score, rank the one with more niche posts first.

| Part | Weight | 1 | 3 | 5 |
|---|---:|---|---|---|
| Niche fit | 35 | 0–2 of 10 posts match | 4–6 match | 9–10 match |
| Size | 15 | — | up to 25% outside the range; write the tier of the real size, such as "Micro (near mid)" | inside the range |
| Engagement | 20 | bottom quarter of the list | middle half | top quarter. With fewer than 8 creators, rate everyone 3 and show the numbers |
| Activity | 10 | 3 posts in 60 days (YouTube: 2) | 1 post a week (YouTube: 1 every 2 weeks) | 3 or more posts a week (YouTube: 1 or more a week) |
| Market | 10 | no sign of the market | indirect sign, such as the caption language | the bio or post locations name the market |
| Contact | 10 | no email and no link (2: only other social profiles) | a link page or a website (on TikTok, read it from the bio text: there is no link field) | a public business email |

**Engagement.** Compare creators only on the same platform and in the same tier, because engagement falls as accounts grow. Use the median over the newest 10 posts:

| Platform | Engagement rate |
|---|---|
| TikTok | (likes + comments + shares) ÷ plays, from `statistics` |
| Instagram | median reel plays ÷ followers. Likes are often hidden (a `like_count` under 10 on an account with thousands of followers), and comments are too few to rank on. For a creator with no reels, use (likes + comments) ÷ followers and say so |
| YouTube | median views ÷ subscribers. The channel video list has no likes or comments |

Write the formula in the output. The `engagement_rate` field on an Instagram profile is not reliable: do not use it.

**Contact.** A public email is in `author.signature_emails` (TikTok), `biography_emails` or `public_email` (Instagram), or the About panel (YouTube: `has_business_email` means an email is there behind a captcha; write "YouTube About email"). Record only what is public. Do not guess emails.

## Risk flags

Keep these out of the score, and show them in their own column:

- a paid post or partner code for a competitor the user named, or a product that competes with the user's. On Instagram, read the value of `sponsorship.is_paid_partnership` (the `sponsorship` object is there on every post), `sponsors` and `collaborators`; on every platform, read `#ad`, `#anzeige`, `#partner` and discount codes in captions;
- the creator sells their own product in the same category;
- the creator is managed by an agency (an agency email domain or "management" in the bio): expect higher fees;
- the market check failed or is unclear;
- content that clashes with the brief, which you saw in the posts you read.

Say that the flags come only from the posts you read.

## Output

Write `prospects.md` and `prospects.csv`, and show the summary and the table.

````markdown
# Creator list: {niche}, {platform}, {tier}

## Summary
- Brief: {niche line}; {range}; {market}; {campaign}
- Searched: {terms}
- Candidates: {found} found, {checked} checked; dropped {size} on size, {brand} brands, {inactive} inactive, {niche} off niche, {market} off market
- Engagement formula: {formula}
- Credits used: {credits}

## Creators
| Rank | Creator | Tier | Followers | Median views | Engagement | Niche posts | Last post | Fit score | Contact | Risk flags |
|---:|---|---|---:|---:|---:|---:|---|---:|---|---|

## Best fits
1. {creator}: why, with one post that shows it ({url})

## Outreach angles
- {creator}: one line on what to pitch, based on a post they made
````

`prospects.csv`:

```csv
rank,creator,platform,profile_url,tier,followers,median_views,engagement_rate,niche_posts_of_10,last_post_date,posts_last_60_days,country,fit_score,niche_rating,size_rating,engagement_rating,activity_rating,market_rating,contact_rating,contact,risk_flags,evidence_urls
```
