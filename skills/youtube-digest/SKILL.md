---
name: youtube-digest
description: Use when the user wants to know what was said in YouTube videos without watching them. Digests the new uploads of the channels the user follows, once or on a daily or weekly schedule, summarizes one video, or answers a question about any topic from the best videos on it. Can keep only what is said about one focus topic. Returns per-video notes with timestamped quotes and the themes that repeat across videos.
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

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A `422` means the ID or URL is wrong, and it costs nothing. A `5xx` error costs nothing: wait a few seconds and retry once. A video with no captions still costs its credits, so do not retry it. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=youtube-digest).

## Pick the job

| Job | The user gives | You return | Credits |
|---|---|---|---:|
| **Channel digest** | channels and a start date, or a schedule | notes for each new upload, plus what the channels have in common | 3 per channel + 2 per new video |
| **One video** | a video URL | notes for that video | 2 |
| **Topic briefing** | a topic or a question, and optionally a time window | an answer from the best 8 videos on it: what they agree on, where they disagree, and what is still open | 3 per search + 2 per video: about 30 |

Each job takes an optional **focus**, such as "only what they say about AI agents". A focus costs no extra credits: you still read every transcript, but the notes keep only what is about the focus.

If the user pastes a transcript, skip the API and go to [Take notes](#take-notes).

## Budget

Tell the user the estimate before the first call: 3 per channel, plus 2 per new video. The number of new videos is known only after the channel lists, so give an exact figure then. Example: one digest of 5 channels with 10 new videos costs 5 × 3 + 10 × 2 = 35 credits. A topic briefing with 5 searches and 8 videos costs 5 × 3 + 8 × 2 = 31 credits.

A schedule pays for each channel list on every run, also when there are no new uploads. 5 channels each day cost 15 credits a day, about 450 a month, before transcripts. Tell the user the monthly estimate when they set up a schedule. A free account's 100 credits cover one or two digests.

When no user is present, as in a scheduled run, stop when the budget is spent. Write the credits used in the digest.

## Find the videos

| Start from | Call | Credits | Use |
|---|---|---:|---|
| Video URL | none: the ID is the `v=` value, or the path after `youtu.be/` or `/shorts/` | 0 | |
| Channel | `/v1/youtube/channels/{channel_id}/videos` | 3 | `channel_id` takes an ID, an `@handle` or the channel URL. Remove `/videos`, `/shorts` or `/streams` from a URL, or the call fails. Read `videos[].video_id`, `title`, `duration`, `view_count`, `published_time_text`, `live_status`. The list is newest first, 30 a page. |
| Topic | `/v1/youtube/search?query=<topic>&search_type=video&features=subtitles` | 3 | `features=subtitles` returns only videos with captions. 20 results a page. See [Topic briefing](#topic-briefing). |
| Playlist | `/v1/youtube/playlist/{playlist_id}` | 2 | `limit` defaults to 50. |
| Brand name only | `/v1/youtube/search?query=<brand>&search_type=channel` | 3 | Read `channel_id` from each result, then call `/v1/youtube/channels/{channel_id}` (3 credits) and keep the channel whose `links` include the brand's website. Ask the user if none does. |

- `published_time_text` is relative and rounds down: "7 days ago" means 7 to 8 days. For the last N days, take videos up to and including "N days ago", and remove duplicates by `video_id`. For an exact date, call `/v1/youtube/videos/{video_id}/metadata?fields=upload_date` (3 credits).
- The default tab, `videos`, has no Shorts. Streams are in `content_type=streams`. Read those tabs only when the user asks. Shorts have no date or duration, so track them with the state file (see [Run it on a schedule](#run-it-on-a-schedule)).
- Skip videos with `live_status` `is_upcoming` or `is_live`: they have no full captions yet. A `was_live` stream can be hours long. Tell the user before you fetch one.

## Get the transcript

Call `/v1/youtube/videos/{video_id}/subtitles?subtitle_format=srt&fallback_languages=*` (2 credits). Read `transcript`, `language`, `is_auto_generated`, `metadata.title` and `metadata.chapters`.

- **Keep transcripts out of your context.** A 30-minute video is about 60 KB of SRT. Turn each one into plain text with a time mark at each cue, then read it in parts:

  ```bash
  jq -r .transcript sub_<id>.json | awk '/-->/{split($1,t,","); printf "\n[%s] ", t[1]; next} /^[0-9]+$/||/^$/{next} {printf "%s ", $0}' > txt_<id>.txt
  ```
- **Exact quote times.** A quote rarely starts where a part you read starts. Search `txt_<id>.txt` for the quote's first words and use the time mark of that cue.
- **Speakers.** Captions have no speaker names. On a video with several speakers, name a speaker only when the transcript makes it clear who is talking.
- **Language.** Without `language`, the API asks for English. On a non-English video, YouTube can then serve an auto-translated English track. Ask for the language the creator speaks, for example `language=pt` with `fallback_languages=*`. If `metadata.title` is in a different language from the transcript, the track is a translation: fetch the creator's language, or write "(translated captions)" next to each quote. Translate quotes only when the user asks, and keep the original next to the translation.
- **Auto captions.** `is_auto_generated: true` means machine captions. Names, numbers and jargon can be wrong. Mark a quote "(auto captions)" when it carries a number or a name.
- **Titles and chapters.** Use `metadata.title` in the notes: the channel list can show a different title. `metadata.chapters` gives the creator's own sections. Use them as the outline of the notes when they exist.
- **Videos on other sites**, podcasts and webinars: ask the user to paste a transcript.

A `404` from `/subtitles` means no captions, or the video is not available. A `403` means a members-only video: `view_count: null` in the channel list is a sign of one. Both still cost 2 credits. Write "no transcript" in its row, with the reason. Do not summarize it from the title or description.

## Take notes

Write one block per video. Keep wording exact inside quotes. Make each timestamp a link to that moment: `[3:12](https://www.youtube.com/watch?v=<id>&t=192s)`. Past one hour, write `h:mm:ss`.

| Field | Job | What to write |
|---|---|---|
| Point | all | The one thing the video argues, reports or teaches, in one sentence of your own |
| Proof | all | The 2–3 strongest numbers, examples or demos behind it, each with a timestamp |
| Quotes | all | 1–3 lines worth repeating, word for word, with timestamps |
| New | channel digest | What this video says that the last digest did not. Leave it out on the first run |
| Verdict | all | **Watch**, **Skim m:ss–m:ss** or **Skip**, with a few words on why |

Skip sponsor reads. They are not the creator's point.

With a focus, fill each field only from parts of the video about the focus. When only a small part is about the focus, write notes on that part only. When a video never mentions the focus, write one line: "Not about <focus>."

## Compare the videos

With three or more videos:
- **Themes:** group videos by the point they make. Count the videos in each group and list them.
- **Disagreements:** where two videos make opposite claims, show both with timestamps.
- **Gaps:** questions a viewer would likely ask that no video answers.

## Topic briefing

The user asks about a topic, or asks a question. Find the best videos on it, read them, and answer.

1. **Keep the question word for word.** When the user gives only a topic, the question is "What do the videos say about <topic>, and what is still open?"
2. **Search 4–6 ways** (3 credits each), all with `search_type=video&features=subtitles`:
   - the exact term
   - the term with "explained"
   - the problem it solves, in plain words
   - the term with `duration=over_20_min`, to find deep dives
   - one search for the other side: "<term> problems" or "<term> vs <rival>"

   `upload_date` takes only `last_hour`, `today`, `this_week`, `this_month` or `this_year`. For another window, such as 3 months, use the next larger value and drop older videos yourself. Search results give the video ID in `id`, and ages as "1d ago" or "4w ago".
3. **Screen on the search results.** This costs nothing. Drop:
   - videos under 3 minutes (`duration` under 180) and `live_status` `is_live` or `is_upcoming`
   - reaction, clip and reupload channels, and titles that repeat another result
   - news-headline titles from channels with almost no views: many are generated. Keep videos over 20 minutes and videos under 2 days old, which have had no time to get views

   Keep at most 2 videos per channel. `channel_is_verified` is often empty, so do not rely on it.
4. **Pick 8 videos that answer the question:** 3–4 long deep dives from practitioners, 2–3 that explain the basics, and 1 from the other side. Use views only to break ties: during a news cycle the most-viewed videos are often news clips with no advice. When one event fills the results, spread the picks across the window and say so in the briefing.
5. **Show the shortlist** with one line on why each video was picked, and the estimate. Wait for the user only when the estimate is over their budget.
6. **Read the transcripts.** A video that turns out to be off topic goes to "Filter notes" with the reason. Take the next candidate if the budget allows. Report the coverage, for example "6 of 8 on topic".
7. **Write by sub-question, not by video.** Count how many videos support each point. Mark a speaker who sells the product as "(vendor)".

Cite as `[<channel>, m:ss](https://www.youtube.com/watch?v=<id>&t=<s>s)`.

## Write the summary

The summary is what most readers read. Write it last, after the notes.

- One bullet per story, not per video. When several videos cover the same story, merge them into one bullet and cite each one.
- Start each bullet with the takeaway: what happened or what is claimed, then why it matters to the reader. With a focus, say why it matters for the focus.
- Order the bullets by importance: stories that more channels cover, or that change what the reader should do, come first.
- Keep each bullet under 30 words. End it with the linked timestamps it rests on.
- Write 3–5 bullets. In a busy week, keep the 5 most important stories and leave the rest to "Across the videos".
- Name a disagreement when two videos make opposite claims.
- Do not write "Channel X talked about Y". State what was said.

Weak: "Amazon released a 1.1-trillion-parameter open-weight coding model."
Strong: "Amazon's new open-weight coding model trails Chinese open models on public benchmarks; its license and pricing aim it at AWS enterprise customers, not hobbyists ([2:00](…))."

## Output

For a channel digest or one video, write `digest-<YYYY-MM-DD>.md` and add rows to `videos.csv`. Give the user the summary and the path to both files.

```markdown
# <Channels or topic> — <date range>

## Summary
- 3–5 bullets, written as in [Write the summary](#write-the-summary)
- What is new since the last digest, in one line
- Channels with no new uploads, and videos with no transcript
- Credits used: <n>

## Videos
### [<title>](<url>) — <channel>, <views> views
- Point: <one sentence>
- Proof: <item> ([m:ss](<url>&t=<s>s)); <item> ([m:ss](<url>&t=<s>s))
- Quotes: "<exact words>" ([m:ss](<url>&t=<s>s))
- Verdict: Watch / Skim m:ss–m:ss / Skip, and why
- New: <what the last digest did not have>

## Across the videos
| Theme | Videos | Example |
|---|---:|---|

### Disagreements
- <claim> ([m:ss](…)) against <claim> ([m:ss](…))

### Gaps
- <question no video answers>

Video time read for you: <h> h <m> min
```

For a topic briefing, write `briefing-<topic>-<YYYY-MM-DD>.md`:

```markdown
# <the user's question, word for word>

## Answer
2–5 sentences. If the videos do not answer the question, say so.

## What they agree on
- <point> (5 of 8: [<channel>, m:ss](…), [<channel>, m:ss](…))

## Where they disagree
| Question | One side | Other side |
|---|---|---|

## Said by one video only
- <point> ([<channel>, m:ss](…))

## Still open
- <question no video answers>

## Videos read
| Video | Channel | Why picked | Verdict |
|---|---|---|---|

Filter notes: <videos dropped after reading, and why>. Coverage: <n> of 8 on topic. Credits used: <n>. Video time read for you: <h> h <m> min.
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
