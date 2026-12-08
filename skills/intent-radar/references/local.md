# Local mode

For an offer that is sold to sites in one area. The examples use a commercial cleaning company in Denver, CO. Change the job titles, phrases and buyer titles to fit the user's offer and target customer.

## Sources

| Step | Endpoint | Credits | Notes |
|---|---|---:|---|
| Indeed jobs | `/v1/indeed/jobs/search?query=janitor OR custodian&location=Denver, CO&radius=25&country=us` | 10 a page of 25 | See "Indeed fields" below. Page with `cursor=` from `pagination.next_cursor`. Paging stops after about 5 pages, so split a large query by job title. |
| LinkedIn jobs | `/v1/linkedin/jobs/search?keywords=&location=&distance=25&posted_within=past_month` | 1 a page of 10 | Set `distance` in miles, or results drift to the nearest big city. `postedDate` is the date, `company.url` is the company page. Page with `cursor=`. |
| News | `/v1/duckduckgo/news?query=&source=you&freshness=past_month&region=us-en` | 1 | Date filters need `source=you`; without it, results can be years old. `freshness` stops at `past_month`. Results have `title`, `snippet`, `published_at`, `source`, `url`. |
| Web search | `/v1/brave-search/search?query=&country=us&freshness=past_month` | 5 | Chamber ribbon cuttings, business journals, local columns. For a window longer than a month, send `date_from` and `date_to` (`YYYY-MM-DD`) instead of `freshness`. The range is loose and `published_at` can be wrong by days: confirm the date on the page itself. |
| Legal notices | `/v1/brave-search/search?query=site:<local paper domain>/legal-notices cleaning services` | 5 | Towns and agencies must publish requests for proposals here. The notice names the contact. |
| Maps search | `/v1/google-maps/search?query=<business type> <town>, <state>&limit=20` | 2 per 20 | Lists the target businesses in the area: `feature_id`, `name`, `website`, `phone`, `review_count`, `categories`, `business_status`. It has no date filter. Also finds the website of a business you have only by name. |
| Maps reviews | `/v1/google-maps/places/<feature_id>/reviews?sort=newest` | 3 | `text`, `rating`, `created_at`. Use `sort=lowest_rating` for complaints. For a place with few reviews, the oldest `created_at` shows roughly when it opened. |
| Maps posts | `/v1/google-maps/places/<feature_id>/posts` | 1 | The owner's announcements: openings, renovations, new services. |
| Bing Places reviews | `/v1/bing/places?query=<business> <town>`, then `/v1/bing/places/<place_id>/reviews` | 2 + 1 | A second review source. |
| LinkedIn company | `/v1/linkedin/company?url=` | 1 | `website`, `employeeCount`, `industry`, `posts[]`. |

Outside the US, set `country` on Indeed and Brave (`gb`, `ca`, `au`…) and `region` on DuckDuckGo (`uk-en`, `ca-en`, `au-en`…).

### Indeed fields

Each result holds `job`:

- **Link:** `indeed_url`. Drop the job when `status.is_expired` is true.
- **Date:** use the earlier of `published_at` and `posted_on_indeed_at`. `published_at` changes when a job is refreshed. Drop the job when `status.is_repost` is true and the first date is before the window. Filter on the date yourself, because `sort=date` is loose and `posted_within_days` stops at 14.
- **Site:** `company_name_as_posted` is the site. `company.name` can be the parent company or the franchisor.
- **Website:** `company.website` gives the domain on most jobs, so no lookup is needed.
- **Owner:** for a single-site employer, `company.ceo.name` is a first buyer candidate. For a chain it is the national CEO; ignore it.
- **Size:** `company.size`.
- **Title filter:** `normalized_title` holds the plain job name (for example `janitor`). Use it to drop jobs that only share a word, such as dry cleaning or car detailing.
- **Place:** `radius` crosses state lines. Check `location` against the user's area.
- **Name changes:** a `company_name_as_posted` such as "Hampton Inn (opening soon)" shows a rebrand or opening. Record it as an event too.

## Workflow

1. **Collect events for each chosen trigger,** with the sources that [triggers.md](triggers.md) gives and the endpoints above. Work in this order, because the first sources give the most events per credit:
   1. **Business columns.** Find the area's columns first: a local paper's weekly "new business" list, a business journal's "about town" page, a chamber's ribbon cuttings. One column names several events, often with the owner. Search for each issue in the window.
   2. **Job posts.** Search Indeed and LinkedIn for growth signals (`"opening team"`, `"new location"`, `"grand opening"`; keep the quotes, or the words match everyday duties such as "opening and closing") and for the roles the offer supports. Use `normalized_title` to drop jobs that only share a word. A competitor's post is not a lead: write its site and street address to `competitor_sites.csv` (`competitor,site,address,evidence_url,date`).
   3. **Maps.** Search the target business types in the area. Read the reviews of each place for the complaint phrases, and the posts for announcements. Treat a place with few reviews, whose oldest review is in the window, as a new opening.
   4. **News and notices.** Send one query for each trigger with the area and the state, for example `<business type> sold <area>, <state>` or `<business type> fire <area>, <state>`. Only when the columns give fewer than about 10 events, send `opens in <town>, <state>` for the larger towns. Generic phrases such as `now open` return mostly national stories; skip them.
   5. **The user's own triggers** that are not in the catalogue, as the search you wrote for them.

   Read each title and snippet, and keep only those that name one business and one event. To read an article, open its URL with your own web fetch tool. When the site blocks it, try `curl` on the same URL, then the Yahoo or AOL copy of the story.
2. **Tie each event to a business.** Get the website from `company.website` (Indeed), the LinkedIn company page (`company.url` on a LinkedIn job), or Maps search. Dedupe on the bare domain, else on name + town.
3. **Check the place and the date, and filter.** Town names repeat across states: check the state in the page's text or URL. Check that the date on the page is inside the window: search filters let older pages through. Drop competitors, and national chains unless the user sells to them. A chain branch rarely buys local services itself.
4. **Date the event.** Use the job's first posting date, the article's publication date, the review's `created_at` or the business's own post date. For an event that is still coming, use the announcement date and put the planned date in `notes`.
5. **Find the decision-maker** with the steps in SKILL.md, for the role from question 2. Local buyers are often the owner, general manager, office manager, practice manager, facilities manager, operations manager, property manager or executive director. For a public bid, the contact in the notice is the decision-maker.
6. **Propose an angle** for each event, label it inferred: one sentence that ties the event to the offer, for example "A new kitchen needs its equipment before the first service" or "Three reviews this month say the dining room is too hot."
7. **Set the priority and write the files** as SKILL.md describes.
