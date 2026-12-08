# Triggers

A trigger is an event that gives a buyer a reason to buy the user's offer soon. Each trigger below lists where to find it with Tapline. Use the sources of the mode you run (local or B2B). Endpoints, prices and fields are in the mode file.

For each trigger, ask: "When this happens to {target customer}, do they need {offer} soon?" Keep the trigger when the answer is yes. Write one line per kept trigger that says why, for example "Opening: a new restaurant needs a full kitchen before the first service."

## Catalogue

### Opening or new location (`opening`)
A new site needs suppliers from day one.
- **Local:** the area's business columns (a local paper's weekly "new business" list, a business journal's "about town" page, a chamber's ribbon cuttings); news; Google Maps search of the target business type, keeping places with few reviews whose oldest review is inside the window; job posts that hire an "opening team" or "all positions" for a new site.
- **B2B:** news of a new office or market; the company's LinkedIn posts.

### Move (`relocation`)
A new address needs fit-out, services and new local suppliers.
- **Local and B2B:** business columns, news, company posts, and lease or property news.

### Expansion, renovation or construction (`expansion`, `renovation`)
More space, new equipment and work after the builders leave.
- **Local:** business columns, news, planning and permit news, Google Maps owner posts.
- **B2B:** news, company posts, many open roles at one new site.

### New owner or new leader (`ownership_change`, `leadership_change`)
A new owner, general manager, facilities manager or head of a function often reviews the suppliers.
- **Sources:** news of sales and acquisitions, commercial real estate broker news, job posts for the role (the company is about to have a new person in it), company posts that announce a hire.

### Hiring (`hiring`)
Two kinds, both useful:
- **Growth:** many open roles, or roles at a new site. This shows expansion even when the roles have nothing to do with the offer.
- **Gap:** the company hires for work the offer does or supports. The offer can fill the gap while they hire, or replace the hire.
- **Sources:** Indeed jobs and LinkedIn jobs. A competitor's job post is not a lead: note the site it names, because it shows a customer the competitor holds now.

### Complaint (`complaint`)
Customers or staff say in public that the problem the offer fixes is happening now. Use it only when the buyer's customers can see or feel the problem: a dirty room, heat, pests, a hard-to-find entrance. Customers rarely write about back-room problems such as kitchen equipment or software, so skip this trigger for those offers.
- First write 5 to 10 phrases that a person with that problem would write, in the words of the buyer's customers. Examples: cleaning → "dirty", "bathroom was gross", "sticky tables"; air conditioning → "freezing", "so hot inside", "AC broken"; signage → "hard to find", "couldn't find the entrance"; pest control → "roach", "flies", "mice"; legal insurance → "lawsuit", "flooded", "fire".
- **Local:** Google Maps reviews with `sort=newest` and `sort=lowest_rating` for the target businesses in the area. Bing Places reviews as a second source. Keep reviews inside the window that match a phrase; quote them.
- **B2B:** job posts that describe the problem ("replace our legacy…", "fix our…"), company and leader posts, and news.

### Contract end or renewal (`renewal`)
A contract that ends soon, or a new decision-maker who may rebid it.
- **Sources:** award notices with a term or an end date; public spend pages that name the incumbent; the new-owner and new-leader sources above. Put the end date in `notes`.

### Public bid or tender (`bid`)
A public buyer asks for proposals and gives a deadline.
- **Sources:** legal notices in the area's newspapers (`site:<paper domain>/legal-notices <service>` on Brave), the buyer's own bid page, bid aggregators. Keep only bids whose deadline is still ahead. Record the buyer, the scope, the deadline and the contact.

### Licence, inspection or new rule (`compliance`)
A site must meet a standard now: a new licensed site (child care, medical, dental, care home, food), a failed inspection, or a new rule that applies to the target customers.
- **Sources:** licence applications (liquor, food, child care, health), which are public and often appear weeks before an opening; news of licence filings; openings of licensed business types; local news lists of failed inspections; and news of new rules with their start dates.

### Incident (`incident`)
Something went wrong and must be fixed or prevented: a fire, a flood, storm damage, a break-in, a data breach, a recall, a lawsuit.
- **Sources:** news searches that pair the incident with the area or the industry. Check that the incident hit the business itself.

### Funding (`funding`)
New money to spend. Mostly B2B.
- **Sources:** funding news in the window; the company's posts.

### Launch (`launch`)
A new product, service, menu or line that needs new supplies, tools or data.
- **Sources:** news, company posts, Google Maps owner posts.

### Uses a competitor (`competitor_customer`)
The company buys the same thing from someone else today.
- **Sources:** competitors' case studies and posts that name a customer ("case study", "built on", "uses"); competitor job posts that name a site; reviews that name the competitor with a complaint.

## When the user names a trigger that is not here

Turn it into a search. Write down:
1. what the event looks like in public (a job post, an article, a review, a post, a notice);
2. the Tapline source that shows that kind of text, from the mode file;
3. the query words, and how to tell a real event from a mention.

Run it like any trigger above, and use the closest `signal_type`, with the user's name for it in `notes`.
