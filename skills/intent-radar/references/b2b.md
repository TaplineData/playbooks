# B2B mode

For an offer that is sold to companies anywhere. The examples use a data API sold to startups that build AI agents, lead-generation tools and social analytics. Change the job titles, phrases and buyer titles to fit the user's offer.

## Sources

| Step | Endpoint | Credits | Notes |
|---|---|---:|---|
| LinkedIn jobs | `/v1/linkedin/jobs/search?keywords=&location=United States&posted_within=past_month` | 1 a page of 10 | One `location` per country or region. `postedDate` is the date, `company.url` is the company page. Page with `cursor=`. |
| LinkedIn job | `/v1/linkedin/job?url=` | 1 | The full `description`, `jobState` (open or closed) and `jobPoster` when LinkedIn shows the poster. It has no date: keep `postedDate` from the search result. |
| Funding and launch news | `/v1/brave-search/news?query=&country=us&date_from=YYYY-MM-DD&date_to=YYYY-MM-DD` | 5 | Use a date range for the window. The listed date can be days off, so open the article and use its own date. `country` sets the news market, not where the company is based. |
| Web search | `/v1/duckduckgo/search?query=&region=us-en&freshness=past_month` | 2 | Press releases, and a company's LinkedIn page when you have only its name. |
| LinkedIn company | `/v1/linkedin/company?url=` | 1 | `website`, `employeeCount`, `industry`, `locations`, and `posts[]` with the 10 newest posts. |

Outside the US, set `country` on Brave (`gb`, `ca`, `de`…), `region` on DuckDuckGo (`uk-en`, `ca-en`, `de-de`…) and the country name as the LinkedIn `location`.

## Workflow

Collect events for each chosen trigger with the sources that [triggers.md](triggers.md) gives and the endpoints above. Steps 1 to 3 are the recipes for the usual B2B triggers. For any other trigger, send one news or web query per trigger with the segment and the region.

1. **Collect hiring events.** Search LinkedIn jobs with keywords that name the data or the work, not only a title: for a social data API, `web scraping`, `TikTok data`, `influencer data`, `social listening`, `creator analytics`. Generic titles such as `data engineer` return mostly unrelated jobs.
   - Open each job with `/v1/linkedin/job` before you count it. Keep it only when the description names the need, such as scraping, enrichment or data collection. A title alone is not a signal.
   - Drop posts by recruiters and staffing platforms for their clients. Signs: the role has nothing to do with the company's product, or the company posts more roles than its headcount supports.
2. **Collect funding and launches.** Send Brave news queries for the window, for example `<segment> startup raises seed`, `<segment> launches agent`, `<segment> series A`. Keep a result when it names one company, the amount or the product, and a date.
3. **Optional: collect what competitors publish.** Read the competitors' company posts and case studies. Count a company only when the post says it is a customer ("case study", "built on", "uses"). Partners, speakers and event guests are not customers. Skip comment threads under competitor posts.
4. **Tie each event to a company.** When you have only a name, try `https://www.linkedin.com/company/<name>`; if that returns not found (free), search `<company> linkedin`. Check the company's `locations` against the user's area, and drop companies based elsewhere. Dedupe on the bare domain.
5. **Filter.**
   - Drop competitors and their staff. A competitor is also any company that sells the same data or service as the user.
   - Drop companies whose need the offer cannot meet, for example a data source the user does not cover.
   - Do not drop on size. Take the size of the parent group, not a sub-brand.
6. **Date the event:** the job's `postedDate`, the article's publication date or the post date.
7. **Find the decision-maker** with the steps in SKILL.md. Buyer titles for a data API: founder, CEO, CTO, head of engineering, head of data, head of growth or GTM engineering, VP revenue operations. At a large company, find the person who owns the function the job post sits in.
8. **Propose an angle** for each event, label it inferred: one sentence that ties the event to the offer, for example "You will build the data layer next; skip the scraper maintenance" after a funding round.
9. **Set the priority and write the files** as SKILL.md describes.
