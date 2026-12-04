# Local mode

For an offer that is sold to sites in one area. The examples use a commercial cleaning company in Manchester, NH. Change the job titles, phrases and buyer titles to fit the user's offer.

## Sources

| Step | Endpoint | Credits | Notes |
|---|---|---:|---|
| Indeed jobs | `/v1/indeed/jobs/search?query=janitor OR custodian&location=Manchester, NH&radius=25&country=us` | 10 a page of 25 | See "Indeed fields" below. Page with `cursor=` from `pagination.next_cursor`. Paging stops after about 5 pages, so split a large query by job title. |
| LinkedIn jobs | `/v1/linkedin/jobs/search?keywords=&location=&distance=25&posted_within=past_month` | 1 a page of 10 | Set `distance` in miles, or results drift to the nearest big city. `postedDate` is the date, `company.url` is the company page. Page with `cursor=`. |
| News | `/v1/duckduckgo/news?query=&source=you&freshness=past_month&region=us-en` | 1 | Date filters need `source=you`. Results have `title`, `snippet`, `published_at`, `source`, `url`. |
| Web search | `/v1/brave-search/search?query=&country=us&freshness=past_month` | 5 | Chamber ribbon cuttings, business journals, local columns. |
| Maps lookup | `/v1/google-maps/search?query=<business name> <town>` | 2 per 20 | Only for a business with no website yet: `website.domain`, `phone.number`, `address`, `business_status.label`. It cannot find new openings. |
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

## Workflow

On the hiring-only path (about 60 credits), run steps 1, 3, 4, 5, 6 and 8, and skip step 2.


1. **Collect hiring events.** Search Indeed and LinkedIn for the job titles of the work the user sells. For cleaning, use janitor, custodian, cleaner and housekeeper. `porter`, `environmental services` and `facilities technician` return mostly other trades.
   - A business that hires the role itself is a lead.
   - A competitor's post is not a lead. Note its site: it shows which customers the competitor holds now.
2. **Collect openings, moves and expansions.**
   1. First look for the area's business columns: a local paper's weekly "new business" list, a chamber's ribbon cuttings, a business journal's openings. One column often names several events.
   2. Send one news query `opens in <town> <state>` for each town in the radius.
   3. Send `now open`, `grand opening`, `relocating`, `expansion`, `renovation` and `new owner` once each, with the area name, not once for each town.
   4. Read each title and snippet. Most results are not about one business in the area: keep only those that name one business and one event.

   To read an article, open its URL with your own web fetch tool. Local papers often block it; the Yahoo or AOL copy of the same story usually opens.
3. **Tie each event to a business.** Get the website from `company.website` (Indeed), the LinkedIn company page (`company.url` on a LinkedIn job), or Maps lookup. Dedupe on the bare domain, else on name + town.
4. **Filter.** Drop competitors, and national chains unless the user sells to them. A chain branch rarely buys local services itself.
5. **Date the event.** Use the job's first posting date, the article's publication date or the business's own post date. For an event that is still coming, use the announcement date and put the planned date in `notes`. An acquisition with planned upgrades is `ownership_change`.
6. **Find the decision-maker** with the steps in SKILL.md. Buyer titles for cleaning: owner, administrator, general manager, office manager, practice manager, facilities manager, operations manager, executive director.
7. **Propose an angle** for the event type, label it inferred:
   - **Opening, move or new owner:** "A new space needs a cleaning contract from day one."
   - **Expansion or renovation:** "More floor space, and post-construction cleaning."
   - **In-house hiring:** "Cover the gap while you hire, or replace the hire."
8. **Set the priority and write the files** as SKILL.md describes.
