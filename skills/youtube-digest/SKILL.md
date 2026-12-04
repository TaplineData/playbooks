---
name: youtube-digest
description: Use when the user wants to know what was said in YouTube videos without watching them. Digests the new uploads of the channels the user follows, once or on a daily or weekly schedule, summarizes one video, or studies many videos on a topic. Can keep only what is said about one focus topic. Returns per-video notes with timestamped quotes and the themes that repeat across videos. Also reads TikTok and LinkedIn video transcripts.
license: MIT
compatibility: Any agent that can run curl and jq with network access to api.tapline.sh. Needs the TAPLINE_API_KEY environment variable. A transcript the user pastes needs no key.
allowed-tools: Bash Read Write WebFetch
metadata:
  author: Tapline
  version: "1.0.0"
  homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=youtube-digest
  repository: https://github.com/TaplineData/playbooks
  openclaw:
    requires:
      env:
        - TAPLINE_API_KEY
    primaryEnv: TAPLINE_API_KEY
    homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=youtube-digest
    tags:
      - youtube
      - transcripts
      - digest
      - research
      - tapline
---

# YouTube Digest

Read videos as text. Get the caption track of each video, take notes that link to the moment in the video, then compare the videos. Every quote must come from a transcript, and every claim must name the video it came from.

## Set up

1. Create a free account at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=youtube-digest) (100 credits, no card) and copy an API key from the dashboard.
2. `export TAPLINE_API_KEY=<your key>`
3. Every call is a GET to `https://api.tapline.sh` with the header `X-API-Key`. Save each response to a file:

```bash
curl -sS -G "https://api.tapline.sh/v1/youtube/videos/dQw4w9WgXcQ/subtitles" \
  -H "X-API-Key: $TAPLINE_API_KEY" \
  --data-urlencode "subtitle_format=srt" \
  --data-urlencode "fallback_languages=*" \
  -o sub_dQw4w9WgXcQ.json
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A `422` means the ID or URL is wrong, and it costs nothing. A `5xx` error costs nothing: wait a few seconds and retry once. A YouTube video with no captions still costs its credits, so do not retry it. A TikTok or LinkedIn video with no captions costs nothing. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=youtube-digest).

## Pick the job

| Job | The user gives | You return | Credits |
|---|---|---|---:|
| **Channel digest** | channels and a start date, or a schedule | notes for each new upload, plus what the channels have in common | 3 per channel + 2 per new video |
| **One video** | a video URL | notes for that video | 2 |
| **Topic study** | a topic, or a list of creators | notes for 10–30 videos, plus the themes and openings that repeat | 3 per search or channel + 2 per video |

Each job takes an optional **focus**, such as "only what they say about AI agents". A focus costs no extra credits: you still read every transcript, but the notes keep only what is about the focus.

If the user pastes a transcript, skip the API and go to [Take notes](#take-notes).

## Budget

Tell the user the estimate before the first call. Example: one digest of 5 channels with 10 new videos costs 5 × 3 + 10 × 2 = 35 credits.

A schedule pays for each channel list on every run, also when there are no new uploads. 5 channels each day cost 15 credits a day, about 450 a month, before transcripts. Tell the user the monthly estimate when they set up a schedule. A free account's 100 credits cover one or two digests.

When no user is present, as in a scheduled run, stop when the budget is spent. Write the credits used in the digest.

## Find the videos

| Start from | Call | Credits | Use |
|---|---|---:|---|
| Video URL | none: the ID is the `v=` value, or the path after `youtu.be/` or `/shorts/` | 0 | |
| Channel | `/v1/youtube/channels/{channel_id}/videos` | 3 | `channel_id` takes an ID, an `@handle` or the channel URL. Remove `/videos`, `/shorts` or `/streams` from a URL, or the call fails. Read `videos[].video_id`, `title`, `duration`, `view_count`, `published_time_text`, `live_status`. The list is newest first, 30 a page. |
| Topic | `/v1/youtube/search?query=<topic>&search_type=video` | 3 | Add `upload_date` for recent videos and `sort` for view count. |
| Playlist | `/v1/youtube/playlist/{playlist_id}` | 2 | `limit` defaults to 50. |
| Brand name only | `/v1/youtube/search?query=<brand>&search_type=channel` | 3 | Read `channel_id` from each result, then call `/v1/youtube/channels/{channel_id}` (3 credits) and keep the channel whose `links` include the brand's website. Ask the user if none does. |

- `published_time_text` is relative and rounds down: "7 days ago" means 7 to 8 days. Include videos on the last day of the window, and remove duplicates by `video_id`. For an exact date, call `/v1/youtube/videos/{video_id}/metadata?fields=upload_date` (3 credits).
- The default tab, `videos`, has no Shorts. Streams are in `content_type=streams`. Read those tabs only when the user asks. Shorts have no date or duration, so track them with the state file (see [Run it on a schedule](#run-it-on-a-schedule)).
- Skip videos with `live_status` `is_upcoming` or `is_live`: they have no full captions yet. A `was_live` stream can be hours long. Tell the user before you fetch one.

## Get the transcript

| Platform | Call | Credits | Read |
|---|---|---:|---|
| YouTube | `/v1/youtube/videos/{video_id}/subtitles?subtitle_format=srt&fallback_languages=*` | 2 | `transcript`, `language`, `is_auto_generated`, `metadata.title`, `metadata.chapters` |
| TikTok | `/v1/tiktok/video/transcript?url=` | 1 | `segments[]` with `start_ms` and `end_ms` |
| LinkedIn video post | `/v1/linkedin/post/transcript?url=` | 1 | `transcript` (plain text, no timestamps: cite the post URL instead) |

- **Keep transcripts out of your context.** A 30-minute video is about 60 KB of SRT. Read it in parts, for example with `jq -r .transcript sub_<id>.json`, and join the cues into sentences before you quote.
- **Language.** Without `language`, the API asks for English. On a non-English video, YouTube can then serve an auto-translated English track. Ask for the language the creator speaks, for example `language=pt` with `fallback_languages=*`. If `metadata.title` is in a different language from the transcript, the track is a translation: fetch the creator's language, or write "(translated captions)" next to each quote. Translate quotes only when the user asks, and keep the original next to the translation.
- **Auto captions.** `is_auto_generated: true` means machine captions. Names, numbers and jargon can be wrong. Mark a quote "(auto captions)" when it carries a number or a name.
- **Titles and chapters.** Use `metadata.title` in the notes: the channel list can show a different title. `metadata.chapters` gives the creator's own sections. Use them as the outline of the notes when they exist.
- **TikTok and LinkedIn** transcripts do not give the title, author or views. Leave these blank, or use the ones the user gave.
- **Other platforms**, podcasts and webinars: Tapline has no transcript for them. Ask the user to paste one.

A YouTube `404` from `/subtitles` means no captions, or the video is not available. Write "no transcript" in its row. Do not summarize it from the title or description.

## Take notes

Write one block per video. Keep wording exact inside quotes. Make each timestamp a link to that moment: `[3:12](https://www.youtube.com/watch?v=<id>&t=192s)`.

| Field | Job | What to write |
|---|---|---|
| Point | all | The one thing the video argues, reports or teaches, in one sentence of your own |
| Proof | all | The numbers, examples, stories or demos behind it, each with a timestamp |
| Quotes | all | 1–3 lines worth repeating, word for word, with timestamps |
| New | channel digest | What this video says that the last digest did not |
| Opening | topic study | The first sentence or two, word for word, with what it promises the viewer |
| Ask | topic study | What the viewer is told to do at the end, if anything |

Skip sponsor reads. They are not the creator's point.

With a focus, fill each field only from parts of the video about the focus. When a video never mentions the focus, write one line: "Not about <focus>."

## Compare the videos

With three or more videos:
- **Themes:** group videos by the point they make. Count the videos in each group and list them.
- **Disagreements:** where two videos make opposite claims, show both with timestamps.
- **Gaps:** questions a viewer would likely ask that no video answers.
- **Openings** (topic study only): sort the openings into types, such as a question, a bold number, a story or a mistake. Note which type the most-viewed videos use. View counts show reach, not cause, so write "the most-viewed videos open with…", not "this opening works".

## Output

Write `digest-<YYYY-MM-DD>.md` and add rows to `videos.csv`. Give the user the summary and the path to both files.

```markdown
# <Channels or topic> — <date range>

## Summary
- 3–5 bullets: the main themes, the strongest quote, and what is new since the last digest
- Credits used: <n>

## Videos
### [<title>](<url>) — <channel>, <views> views
- Point: <one sentence>
- Proof: <item> ([m:ss](<url>&t=<s>s)); <item> ([m:ss](<url>&t=<s>s))
- Quotes: "<exact words>" ([m:ss](<url>&t=<s>s))
- New: <what the last digest did not have>

## Across the videos
| Theme | Videos | Example |
|---|---:|---|
```

`videos.csv` columns: `video_url, channel, title, published, views, duration_s, language, auto_captions, point, top_quote, top_quote_time, theme`. Write `published` as YYYY-MM-DD: the run date minus the relative age, marked `~` when it is an estimate.

## Run it on a schedule

Keep a state file, `youtube-digest-state.json`, next to the output. For each channel, save the run date and the `video_id` of every video you finished, with or without a transcript.

On each run:
1. Read the channel's first page.
2. Take each video that is not in the state file. Stop at the first one that is.
3. Read the next page only when every video on the page is new.
4. Do not save skipped `is_upcoming` or `is_live` videos. Take them on a later run.
5. Read the last `digest-*.md` before you write the **New** field.

On the first run, there is no state file: use the start date instead.
