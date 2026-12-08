---
name: local-business-leads
description: Use when the user wants a list of local businesses from Google Maps to sell to, such as dentists in Austin or roofers in Tampa, and wants the ones with a gap the user's offer fills. Finds places with no website, a Facebook page as the website, an unclaimed listing, few reviews, few photos, no owner replies to reviews or complaints on a topic, with phone, website, rating, the owner where a source names one, and a priority.
license: MIT
compatibility: Any agent that can run curl and jq with network access to api.tapline.sh. Needs the TAPLINE_API_KEY environment variable.
allowed-tools: Bash Read Write WebFetch
metadata:
  author: Tapline
  version: "1.0.0"
  homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=local-business-leads
  repository: https://github.com/TaplineData/playbooks
  openclaw:
    requires:
      env:
        - TAPLINE_API_KEY
    primaryEnv: TAPLINE_API_KEY
    homepage: https://tapline.sh/?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=local-business-leads
    tags:
      - gtm
      - lead-generation
      - google-maps
      - local-business
      - tapline
---

# Local Business Leads

Find local businesses on Google Maps, and keep the ones with a gap that the user's offer fills. A gap is a fact you can see on the listing, such as no website. Keep that fact separate from the sales angle you infer from it.

## Set up

1. Create a free account at [tapline.sh](https://tapline.sh/sign-up?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=local-business-leads) (100 credits, no card) and copy an API key from the dashboard.
2. `export TAPLINE_API_KEY=<your key>`
3. Every call is a GET to `https://api.tapline.sh` with the header `X-API-Key`. Values hold spaces and commas, so let curl encode them. Save each response to a file:

```bash
curl -sS -G https://api.tapline.sh/v1/google-maps/search \
  -H "X-API-Key: $TAPLINE_API_KEY" \
  --data-urlencode "query=roofing contractor in Brandon, FL" \
  --data-urlencode "limit=40" \
  -o search_brandon.json
```

A `401` means the key is missing or wrong. A `402` means the account is out of credits. A `5xx` error costs nothing: wait a few seconds and retry once. Interactive API docs: [tapline.sh/docs](https://tapline.sh/docs?utm_source=agent_skills&utm_medium=referral&utm_campaign=developer_acquisition&utm_content=local-business-leads).

## Agree the scope

Ask the user for:

- the business type, as a person types it into Google Maps, and which near types count. A search for "hair salon" also returns barbers, nail and beauty salons; a search for "gym" returns yoga, Pilates and boxing studios. Ask which ones to keep;
- any hard filters, such as "50 or more reviews" or "no firms with over 1,000 reviews": apply them before you check gaps;
- the area: a city, or a list of towns, neighborhoods or ZIP codes;
- the offer, and which gaps it fixes (see [Gaps](#gaps));
- for a review topic, the words that count as a complaint about it, such as "no one answered the phone", "voicemail", "never called back".

## Budget

| Call | Credits |
|---|---:|
| Search, per 20 places returned, rounded up per call | 2 |
| Reviews, one call of up to 20 reviews | 3 |
| Place details | 2 |
| Owner search on DuckDuckGo | 2 |

Add up the credits from this table as you go. `/v1/account/credits` (free) gives the balance, so you can check it before and after the run.

Tell the user the estimate before the first call, with the owner searches: up to 20 × 2 = 40 credits. Example: 4 towns × 60 places = 24 credits of search. Two review calls for each of 40 places cost 240 more. When the review calls would go over the budget, read reviews first for the places most likely to have the gap: for `no_replies`, places with 10–200 reviews, the most recent newest review first; for `topic_complaints`, the places with the most reviews. Count the places you did not read. A free account's 100 credits cover one search run with reviews for about 20 rows. When no user is present, as in a scheduled run, stop when the budget is spent and report the credits used.

## Search

Call `/v1/google-maps/search` with `query=<business type> in <town>, <state or country>`, `limit=40`, and `gl=<country code>` and `hl=<language>` for the market (the defaults are `us` and `en`). `limit` is a maximum: a small town can return 25. Read `results[]`. For more places in the same town, send `pagination.next_cursor` back as `cursor`. When `pagination.completion` is `exhausted`, Google has no more places for that query.

- **Search small areas.** The first results of a city search are the best-run businesses: they have a website, hundreds of reviews and a claimed listing. The gaps are in the smaller places further down and in the suburbs. Search each town, neighborhood or ZIP code apart, 40–60 places each, instead of 200 places for the whole city.
- **When an area gives few places.** A suburb search often returns places from the whole city. When fewer than 15 places stay in an area, search again with a synonym ("car repair" for "mechanic") or around a point in the area, and ask the user if nearby suburbs count. When no user is present, keep the area as given and name the nearby suburbs in the summary. When `searched_area` is null, search around a point at the area's centre.
- **Search one point.** To search around a place with no good name, send `latitude`, `longitude` and `zoom` (14 is about a town, 16 a neighborhood).
- **Remove duplicates** by `place_id`. The same place shows up in nearby searches.
- **Drop closed places:** `is_operating_business` is false, or `business_status.label` starts with `closed`. A null label is not closed.
- **Drop places outside the area.** A third or more of the results are in other towns, and a town name can match a town in another state. Before you filter, list the postal codes of each area. Then keep a place when `location.neighborhood`, `location.city`, `location.postal_code` or the `address` names the area or one of its postal codes, with the right state or country. A postal code that covers the area and a neighbour counts. Addresses often name only the city or the post town, such as "Brooklyn, NY 11237" or "Manchester M33": the postal code decides then.
- **Use distance when the address does not settle it,** for example a service-area business with a null `address`. Keep a place within 10 miles of a town's centre, or within 2 km of a neighborhood's centre. The centre is `searched_area.location`, but first check that `searched_area.name` is the area you asked for: Google can return the whole city instead. Then use the centre from another query for that area.
- Count the places you drop.
- **Drop other business types.** Keep a place when `categories[0]` is the business type or a kind of it, such as "Tapas restaurant" for restaurants, or when the business name states the type, such as "P&J Landscape" listed as "Garden". Drop specialists the offer does not serve, such as an orthodontist in a search for dentists. A search for plumbers also returns supply stores, locating services, handymen, restoration firms, unions, trade schools and associations, some with the business type in their name.
- **Drop chains and franchises:** national and regional brands with 10 or more sites, franchises, and firms owned by an investor group that owns many firms. They have call centres and buy centrally. Keep a local group of 2–9 sites, and write "group of {n} sites" in `notes`.
- **Merge one firm's listings.** Listings with the same phone number, or the same name stem at the same address, are one firm, such as a dentist's own listing and the practice's listing. Read reviews only on the listing with the most reviews. Listings that share a website domain but have their own phone and address are branches of a local group: keep each one as a lead and write "group of {n} sites". Keep the phone and website that are not null. Social and booking-platform domains (the list under `social_website`) never count as the same domain. Places that only share a street address are often separate businesses, such as stylists who rent chairs in one salon: keep them apart.
- **Drop lead-gen listings:** names such as "<service> near me" or "<town> <service> pros", with a keyword domain and few reviews. They sell leads to other firms.
- Record each query and how many places it returned. Do not call the list complete: Google Maps shows a ranked sample.

The search result already holds what you need. Do not call place details unless a field is missing.

| Field | Use |
|---|---|
| `name`, `address`, `categories[0]` | Who and where |
| `website.url`, `website.domain` | Website gap |
| `phone.number` | Contact |
| `rating`, `review_count` | Review gaps |
| `is_claimed` | Unclaimed listing |
| `photo_count` | Photo gap |
| `hours` | Empty means no hours on the listing |
| `url` | The Google Maps link, as the source |
| `feature_id` | For the reviews call |

The `owner` field is the business's own Google account, not a person. Do not use it as the owner's name.

## Gaps

Check only the gaps the user's offer fixes.

| Gap | Rule | Fits offers such as |
|---|---|---|
| `no_website` | `website` is null | Web design, booking pages |
| `social_website` | `website.domain` is a social or directory page: facebook.com, instagram.com, linktr.ee, yelp.com, tripadvisor.com and its country domains, thefork.com, homeadvisor.com, angi.com, thumbtack.com, nextdoor.com, go.thryv.com, or a booking platform such as mindbody, eversports, fresha, booksy, treatwell, urbansportsclub or momoyoga. A site on a site builder, such as wixsite.com or sites.google.com, is a real website | Web design |
| `unclaimed` | `is_claimed` is false | Local SEO, listing management |
| `few_reviews` | `review_count` under 20 | Review tools, local SEO |
| `low_rating` | `rating` under 4.0 with 10 or more reviews | Reputation management |
| `few_photos` | `photo_count` under 10 | Photography, local SEO |
| `no_hours` | `hours` is empty | Listing management |
| `no_replies` | No `owner_response` on the 10 newest reviews | Reputation management, review tools |
| `topic_complaints` | Reviews that match the user's complaint words | The offer that fixes the complaint |

`no_replies` and `topic_complaints` need the reviews call. When one of them is the gap the user wants most, read reviews for every place in the area with 10 or more reviews. Otherwise, read them only for rows that are already a lead on another gap. `no_replies` needs one call a place (`sort=newest`). `topic_complaints` needs two calls a place (`sort=newest` and `sort=lowest_rating`).

## Read the reviews

Call `/v1/google-maps/places/{feature_id}/reviews`:

- `sort=newest&limit=20` for `no_replies`. Count the 10 newest reviews with an `owner_response`. Write the gap only when none of the 10 have one, and the newest review is less than 6 months old.
- `sort=newest&limit=20` and `sort=lowest_rating&limit=20` for `topic_complaints`. The lowest-rated reviews are often years old, so read both. Keep a review when its `text` uses the user's complaint words, or says the same thing in other words. Quote it word for word, with `created_at` and `url`.

One complaint can be bad luck. Write the `topic_complaints` gap only with 2 or more matching reviews inside the last 24 months. Write the date of the newest one in the summary, so the user can see how fresh the problem is.

Decide the complaint words before you read, then add the ways people say them. For phone complaints, start from: voicemail, no answer, never answered, didn't answer, call back, callback, return my call, returned call, couldn't reach, couldn't get through, no response, never heard back. Search the review text for them. Also read every review of 3 stars or less that says call, phone, reach or respond: people say the same thing in many ways. Read each match: "returned my call in five minutes" uses the words but is praise. A review that might match, but does not clearly say it, does not count.

A complaint about a call after the job, such as a warranty or a quote, counts too. A firm that sells several services gets complaints about all of them: count only the reviews about the service the user's offer serves. Matches that do not make a gap go in the row's `notes`. List places with one recent match under "Near misses" in the summary: the user may still want them.

## Find the owner

For the top 20 rows: priority A first, then B, then C. Stop at the first source that gives the full name of a person who owns or runs this business. A first name alone does not stop the search: keep it, and try the next source:

1. **The business name.** "Eddie G. Tennison D.D.S." names the owner.
2. **The reviews you read.** Owners sign their replies, "Thanks, Joe", and customers name them, "Rocky, the owner".
3. **DuckDuckGo:** `/v1/duckduckgo/search?query=<business name> <town> <owner word>` (2 credits), with the owner word in the local language: owner, Inhaber, propriétaire, dueño, proprietário. DuckDuckGo rejects quotes and `site:`.
4. **The business website:** its about, team or imprint page (Impressum in Germany and Austria names the owner). Reading it with your own web fetch tool costs no credits. When it does not load, go to the next source.
5. **A company registry** that lists the directors, such as Companies House in the UK, when a search result links to one.

Check that the town and the country match: a business with the same name can be in another place. A search result that says a business closed counts only when its address matches the listing. When sources name different people, keep the newest source and write the others in `notes`. When the dates are not known, list all names. Record where each name came from. Leave the contact blank when no source names a person; do not guess one.

A search can show a website that the listing does not have. Keep the `no_website` gap, because the listing is what customers see, and write the site in `notes`.

## Priority

| Priority | Rule |
|---|---|
| A | An active business with a `topic_complaints` gap, or two or more gaps the offer fixes. When the offer fixes only one kind of gap, such as `no_website`, A is the top third of the B rows by review count (at least one row) |
| B | An active business with one gap the offer fixes |
| C | A gap the offer fixes, at a business that may be very small or closed |

A business is active when it has a phone, and opening hours or a review in the last 12 months. The review count is not part of this test, because `few_reviews` and `unclaimed` leads have few reviews. When the user will sell by phone, a business with no phone is C. Inside each priority, sort by `review_count`, highest first: a busy business loses more to the gap. Leave out places with no gap the offer fixes, chains and franchises, and businesses the user already works with.

## Test on a sample

Run the full method on the first town before the rest. Show the user the A and B rows, and ask if the gaps and the priority look right. Then run the other towns.

## Output

Write three files and show the summary.

````markdown
# Local Leads: {business type} in {area}

## Summary
- Searched: {n} areas, {queries} queries, {places} places after duplicates
- Reviews read: {n} places
- Leads: {n}; priority A {a}, B {b}, C {c}
- Dropped: {out_of_area} outside the area, {closed} closed, {off_type} other types, {chains} chains, {lead_gen} lead-gen listings, {no_gap} with no gap; {merged} listings merged; {not_checked} not checked for budget
- Credits used: {credits}

## Gaps
| Gap | Places |
|---|---:|

## Leads
| Priority | Business | Town | Rating | Reviews | Gaps | Owner | Phone | Inferred angle |
|---|---|---|---:|---:|---|---|---|---|

## Near misses
| Business | Town | Reviews | Why it is not a lead yet |
|---|---|---:|---|
````

`leads.csv`:

```csv
lead_id,priority,business,category,address,town,phone,website,maps_url,rating,review_count,photo_count,is_claimed,gaps,owner_name,owner_source,inferred_angle,notes
```

`signals.csv`, one row for each gap. For a review gap, write the review date in `signal_date`. For a listing gap, such as no website, leave `signal_date` blank. Write the day you checked in `verified_date`:

```csv
lead_id,gap,detail,signal_date,verified_date,evidence_url,quote
```

`gap` is one of the names in [Gaps](#gaps).
