---
name: outlier-post-finder
description: Use when the user wants to know which posts, videos, reels, shorts or tweets of an account did much better or much worse than usual on YouTube, TikTok, Instagram, LinkedIn or X, for a creator, a brand or a competitor. Compares each post to the account's own normal reach for that format, labels the outliers, reads the winners and returns the patterns, hooks to test and content ideas, as Markdown and CSV.
license: MIT
compatibility: Any agent that can run curl and jq with network access to api.tapline.sh. Needs the TAPLINE_API_KEY environment variable.
allowed-tools: Bash Read Write WebFetch
metadata:
  author: Tapline
  version: "1.0.0"
  homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=outlier-post-finder
  repository: https://github.com/TaplineData/playbooks
  openclaw:
    requires:
      env:
        - TAPLINE_API_KEY
    primaryEnv: TAPLINE_API_KEY
    homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=outlier-post-finder
    tags:
      - social-media
      - content-research
      - competitor-research
      - tapline
---

# Outlier Post Finder

An outlier is a post that reached many more people than the account's normal post of the same format. Find the outliers, read them, and say what they have in common. Public data shows what did well, not why: write patterns as ideas to test.

## Set up

1. Create a free account at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=outlier-post-finder) (100 credits, no card) and copy an API key from the dashboard.
2. `export TAPLINE_API_KEY=<your key>`
3. Every call is a GET to `https://api.tapline.sh` with the header `X-API-Key`. Feeds are large: save each response to a file and read fields with `jq`.

```bash
curl -sS -G https://api.tapline.sh/v1/tiktok/profile/videos \
  -H "X-API-Key: $TAPLINE_API_KEY" \
  --data-urlencode "handle=duolingo" \
  -o tiktok_p1.json
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A `404` or `422` costs nothing. A `5xx` error costs nothing: wait a few seconds and retry once. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=outlier-post-finder).

## Agree the scope

Ask only for what is missing: the accounts, the platforms, and the window (default: the last 90 days).

The window says which posts to label. The normal value also uses posts before the window, so an account that posts once a week still gets labels for a 30-day window.

Before the first call, check what the feed can give. When most posts in the window will be younger than the minimum age (see [Find the outliers](#find-the-outliers)), or the platform shows only a few posts, as X does, tell the user that the result will be a ranking without labels.

## Find the account

A guessed handle can belong to someone else. Confirm each account before you read its feed. The best proof is a link to the account from the brand's or creator's own website. Otherwise, accept the account when its name matches, and it is verified or its follower count is far above the other accounts with that name.

| Platform | Find | Confirm with |
|---|---|---|
| YouTube | `/v1/youtube/search?query=<name>&search_type=channel` (3). Results can include the same brand's channels in other languages | `channel_handle`. Search gives no subscriber count: confirm it with `channel_follower_count` in the first feed page |
| TikTok | `/v1/tiktok/profile?handle=` (1), or `/v1/tiktok/search/users?query=` (1) | bio, website, follower count |
| Instagram | `/v1/instagram/profile?handle=` (3) | bio, `external_url`, `is_verified` |
| LinkedIn | the link on the company website, or `/v1/brave-search/search?query=<name> <domain> site:linkedin.com/company` (5), then `/v1/linkedin/company?url=` (1) | `website`. A slug can redirect to another one: use the slug in the response |
| X | `/v1/twitter/profile?handle=` (1) | bio link, verification |

## Get the posts

| Platform | Feed | Credits | Reach metric |
|---|---|---:|---|
| YouTube | `/v1/youtube/channels/{channel_id}/videos`; `content_type=shorts` for Shorts; next page: send `pagination.next_cursor` as `cursor` | 3 a page of 30 (48 Shorts) | views |
| TikTok | `/v1/tiktok/profile/videos?handle=`; next page: send `max_cursor` back | 1 a page of up to 35 | `statistics.play_count` |
| Instagram | `/v1/instagram/user/posts?handle=` and `/v1/instagram/user/reels?handle=`; next page: send `pagination.next_cursor` as `next_max_id` (posts) or `max_id` (reels) | 3 a page of 12, and 2 a page of reels | plays for reels, likes for photos and carousels |
| LinkedIn | `/v1/linkedin/company/posts?url=&page=` (pages 1 to 7, 10 posts each; page 1 is also in the company response) | 1 a page | `likeCount` + `commentCount` |
| X | `/v1/twitter/user-tweets?handle=` | 1, the pinned post and the 4–5 latest posts only | views |

Platform notes:

- **Pinned posts.** Feeds can start with pinned posts. TikTok marks them `is_pinned: true`; on other platforms, a post at the top of a feed that is older than the post after it is pinned. A pinned post gets extra views from the profile page: keep it out of the normal value, and show it with "(pinned)" when it is in the window.
- **Feed limits.** Some feeds end before the window does: LinkedIn shows only the last 70 posts. When the last page is still inside the window, write the real window you covered in the summary.
- **YouTube.** The feed gives dates only as text, such as "3 weeks ago", and that text rounds: "1 month ago" can be 34 or 43 days. The feed's `view_count` is rounded too. For each video in the window, get the exact date and counts with `/v1/youtube/videos/{video_id}/metadata?fields=upload_date,view_count,like_count,comment_count` (3). Older videos used only for the normal value can keep the feed values.
- **YouTube Shorts** have no date in the feed, and the list is newest first. Find the window edge by halving: get the date of Short 10, then of Short 5 or 20, and so on. That is 3–4 metadata calls, 9–12 credits: put them in the estimate.
- **LinkedIn.** The feed holds the full text, `likeCount`, `commentCount` and `datePublished`. Read the format from the media fields: video, document, images or text only. `isRepost: true` posts, and posts that quote another post (`resharedPost` set), belong to other authors.
- **TikTok.** The caption is `description`. Photo posts (`content_type: multi_photo`) are their own format group.
- **Instagram.** Read both feeds. The posts feed has photos, carousels, some reels and collaborations. The reels feed has reels that the posts feed does not show, often the most-viewed ones. Remove duplicates by `shortcode`, and keep the `collaborators` of both copies: the two feeds can list different ones. The feeds hold the full caption and the plays. `comment_count` is often null in the feeds, and many accounts hide likes: use plays for reels and likes for the rest. When the same caption repeats on several low-reach reels, they are probably ads or tests: list them apart and keep them out of the normal value.
- **Posts by other accounts, and paid posts.** These go to their own section and stay out of the normal value and the patterns:
  - posts whose author is not the account: reposts, and collaborations posted by the other account;
  - posts with a paid signal: Instagram `sponsorship.is_paid_partnership`, a brand or company account in `collaborators`, or `#ad`, `#sponsored` or `#partner`. Brands often pay to boost these posts. A guest, such as a podcast guest in `collaborators`, is not a paid signal. On TikTok, `is_ad` is true on most normal posts: it is not a paid signal. A brand tagged in a caption is a collaboration, not proof of payment: keep the post, and write "brand collab" in "What stands out".
- **Very high lift.** Keep a post with a lift over 20× in the outliers, and add "check if boosted". Only a paid signal moves it out.
- **X** returns only the pinned post and the latest 4–5 posts, so an X result is a ranking without labels.

Tell the user the estimate after the account check: the profile or the first feed page shows how often the account posts. The API does not show the credits a call used, so add them up as you go.

| Platform | 90 days, with the account check and the winners read |
|---|---:|
| TikTok | about 10 |
| LinkedIn | about 15 |
| Instagram | about 25 for an account that posts once a day; 3 credits more for every 12 posts above that |
| YouTube | about 35: most of it is the exact dates, 3 credits a video |
| YouTube Shorts | add 9–12 for the dates (see above) |
| X | 2 |

## Find the outliers

1. **Group the posts by format.** Long videos, Shorts, reels, photos and carousels, text posts and video posts are separate groups. Get the posts in the window, plus the 15 posts of each format before the window.
2. **Set the minimum age.** Views keep growing for a few days after a post goes up. Score only posts older than the minimum age: 7 days on TikTok, Instagram, LinkedIn and X, 14 days on YouTube. Put younger posts in "Too new to score".
3. **Find the normal value for each post:** the median reach of the 15 posts of the same format closest to it in date, without the post itself, the pinned posts and the posts too new to score. Old posts keep getting views, and accounts grow: comparing a post with its neighbours in time removes both effects. The median, not the average, so one viral post does not move it. A group with fewer than 10 scored posts is low confidence: show its ranking, but no labels.
4. **Lift** = the post's reach ÷ its normal value.
5. **Label** each scored post:

| Label | Lift |
|---|---|
| Huge outlier | 5× or more |
| Strong outlier | 2× to 5× |
| Mild outlier | 1.5× to 2× |
| Underperformer | under 0.5× |

When the normal value is 0, do not divide: rank the posts by reach.

6. **Too new to score.** List young posts with their age and reach. When a young post already has more reach than the normal value of the newest scored posts, label it "already above normal": it can only grow.

## Read the winners

For the top 5–10 outliers, get what the post says:

| Platform | Call | Credits |
|---|---|---:|
| YouTube | `/v1/youtube/videos/{video_id}/subtitles?subtitle_format=txt`. A `404` means no captions: use the title and description as the hook | 2 |
| TikTok | `/v1/tiktok/video/transcript?url=`: join `segments[].text`. A `404` means no captions and costs nothing: use the caption | 1 |
| Instagram | nothing: the feed has the caption. Call `/v1/instagram/post?url=` (1) only when the caption is cut | 0 |
| LinkedIn | nothing for text and images: the feed has the full text. For a video, `/v1/linkedin/post/transcript?url=https://www.linkedin.com/feed/update/urn:li:activity:<id>` (long feed URLs fail). Check that the transcript matches the post | 1 |

Then compare the winners with the normal posts and the underperformers. Look at:

- the hook: the first line of the caption or the first sentence said;
- the topic, and whether it was news or a trend at the time;
- the format, the length and the sound;
- people: who is in it, a partner, an employee, a guest;
- the emotion: funny, useful, surprising, a conflict;
- tags and credits, such as a partner brand or an animator.

A pattern needs at least 2 winners that share it, and it should be rarer among the normal posts. Count both from the captions and titles in the feed, which cost nothing: "4 of the 6 huge outliers mention a rival brand; 5 of the 40 normal posts do". With fewer than 5 outliers, write "Observations" in place of "Patterns to test": one line on each outlier, and no counts.

## Output

Write `outliers.md` and `posts.csv`, and show the summary, the outliers and the hooks.

````markdown
# Outlier posts: {account}

## Summary
- Account: {platform} {handle}, {followers} followers, confirmed by {proof}
- Window: {start} to {end}; {n} posts read, {scored} scored
- Credits used: {credits}

## Normal value
| Platform / format | Posts scored | Reach metric | Median of all scored posts | Confidence |
|---|---:|---|---:|---|

## Outliers
| Rank | Post | Format | Date | Reach | Normal value | Lift | Label | What stands out |
|---:|---|---|---|---:|---:|---:|---|---|

## Underperformers
The 5 lowest.
| Post | Format | Date | Reach | Lift | What stands out |
|---|---|---|---:|---:|---|

## Too new to score
| Post | Format | Age (days) | Reach | Normal value of the newest scored posts | Already above normal? |
|---|---|---:|---:|---:|---|

## Other accounts, partners, paid, pinned and probable ads
| Post | Author or reason | Reach |
|---|---|---:|

## Patterns to test
1. **{pattern}.** {n} of {m} outliers against {k} of {j} normal posts. Examples: {links}

## Hooks to test
- "{hook, word for word}" ({link})

## Content ideas
1. {idea}, based on {pattern}
````

`posts.csv`, one row per post:

```csv
platform,account,post_url,format,published_date,date_source,age_days,reach_metric,reach,likes,comments,shares,normal_value,lift,label,hook
```

`date_source` is `exact` or `relative text`.
