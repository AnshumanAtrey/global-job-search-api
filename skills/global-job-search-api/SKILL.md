---
name: global-job-search-api
description: "Use when the user wants to find jobs. Runs the Global Jobs Scraper, All-in-One Search API - 18 Job Boards Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Global Jobs Scraper, All-in-One Search API - 18 Job Boards

Universal job search across multiple job boards and career sites: Greenhouse, Lever, Workday, Ashby, Hiring Cafe, YC and 12 more. Remote jobs, worldwide.

Follow this plan. It is the README prompt, in the user's words:

> Find me jobs with Global Job Search (anshumanatrey/global-job-search-api).
> 1. Read my resume closely. Write out the job titles I fit, 5 to 10 search terms (titles and their synonyms), the cities or countries I want, remote or onsite, and full-time, part-time or contract. Ask about anything unclear, then wait for my OK.
> 2. After my OK, run ONE search with all the terms together, only on the boards that cover my country and field, posted in the last 30 days, up to 200 jobs. No test runs, no repeats.
> 3. Fetch every job the run returns, not just the first page, and show them all: I pay for each one. Rank them by fit with my resume, best first: title, company, location, remote or onsite, salary if listed, date posted, apply link, and one line on why it fits.

## Using the tool

- The `global-job-search-api` MCP server (`https://mcp.apify.com?tools=anshumanatrey/global-job-search-api`) runs the Apify actor `anshumanatrey/global-job-search-api`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: $4.00 per 1,000 jobs, or $5.00 per 1,000 with full details, plus $0.01 for each board a search reads, charged when the run starts.
- No Apify account yet: https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access (Try for free: $5 of free usage every month, no card).
