# Global Jobs Scraper, All-in-One Search API - 18 Job Boards

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Global%20Job%20Search&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fglobal-job-search-api) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [Global Jobs Scraper, All-in-One Search API - 18 Job Boards](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/global-job-search-api` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Global job search API for 18 job boards at once, worldwide and remote: type a job title and get the newest matching jobs from Hiring Cafe, Greenhouse, Lever, Workday, Ashby, SmartRecruiters, Workable, Cornerstone, Deel, Y Combinator, Wellfound, Welcome to the Jungle (with Otta), eFinancialCareers, Naukri, foundit, Instahyre, Hirist and Cutshort, searched live and in parallel, each job once. Every row has the title, company, places, remote or office, job type, published pay, posting date, the board it came from and the apply link. Turn on full details for the description.

Use it as an all-in-one, universal job search: one multi job board scraper and API with no login and no API key, an ATS jobs API for company career sites, a job aggregator feed for your own job board, or a daily job alert, from the Apify Console, the Apify API, Python, JavaScript, n8n, Make or an AI agent over MCP, and export JSON, CSV or Excel. It is the alternative to running 18 job scrapers one after another: every board is searched at the same time, so a run takes about as long as its slowest board. Available as an [Apify Actor](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access). $0.004 per job, $0.005 with full details, and $0.01 per board searched.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card. That covers about 5 resume searches like the one below.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Global%20Job%20Search&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fglobal-job-search-api) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=global-job-search-api&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9nbG9iYWwtam9iLXNlYXJjaC1hcGkifQ%3D%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=global-job-search-api&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9nbG9iYWwtam9iLXNlYXJjaC1hcGkifQ%3D%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=global-job-search-api&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fglobal-job-search-api%22%7D)

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install global-job-search-api --marketplace AnshumanAtrey/global-job-search-api` (the tool plus a skill with the plan below), or `claude mcp add --transport http global-job-search-api "https://mcp.apify.com?tools=anshumanatrey/global-job-search-api"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add global-job-search-api --url "https://mcp.apify.com?tools=anshumanatrey/global-job-search-api"`, then `codex mcp login global-job-search-api`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"global-job-search-api","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/global-job-search-api"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/global-job-search-api`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/global-job-search-api` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/global-job-search-api`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/global-job-search-api` by its ID

**[3] → Paste this prompt** and attach your resume:

```text
Find me jobs with Global Job Search (anshumanatrey/global-job-search-api).
1. Read my resume closely. Write out the job titles I fit, 5 to 10 search terms (titles and their synonyms), the cities or countries I want, remote or onsite, and full-time, part-time or contract. Ask about anything unclear, then wait for my OK.
2. After my OK, run ONE search with all the terms together, only on the boards that cover my country and field, posted in the last 30 days, up to 200 jobs. No test runs, no repeats.
3. Fetch every job the run returns, not just the first page, and show them all: I pay for each one. Rank them by fit with my resume, best first: title, company, location, remote or onsite, salary if listed, date posted, apply link, and one line on why it fits.
```

One search like this costs about $1: 200 jobs at $0.004 plus $0.01 per board.

✅ Read live at run time · ✅ 18 boards, India's 5 included · ✅ Each job once · ✅ Set a max cost per run

| Actor | Users, 30 days | What its description names | Per job | Start fee | 100 jobs |
|---|---|---|---|---|---|
| fantastic-jobs/career-site-job-listing-api | 1,601 | 275,000+ career sites on 58 ATS, AI enrichment | $0.012 | $0.01 | $1.21 |
| fantastic-jobs/career-site-job-listing-feed | 278 | The same career sites, as a feed | $0.0025 | $0.10 | $0.35 |
| jobo.world/ats-jobs-api | 266 | 7 million jobs on 200+ ATS | $0.004 | $0.0002 | $0.40 |
| agentx/all-jobs-scraper | 207 | 42 job platforms | $0.0035 | $0.01 | $0.36 |
| factpipe/ats-jobs-feed | 191 | 790,000 jobs on 8 ATS | $0.005 | none | $0.50 |
| **This actor** | new | 18 boards: 10 job boards and 8 ATS, live | $0.004 | $0.01 a board | $0.58 (18 boards), $0.45 (5 boards) |

[Full comparison of 10 actors, and where others are cheaper ↓](#how-does-the-price-compare-with-other-job-search-scrapers)

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/global-job-search-api/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

- **Searches 18 job boards in one run, all at the same time.** Job boards that index jobs themselves (Hiring Cafe's 6 million jobs from employers' career sites, Y Combinator's Work at a Startup, Wellfound, Welcome to the Jungle and Otta, eFinancialCareers, and India's Naukri, foundit, Instahyre, Hirist and Cutshort) and company career sites on eight applicant tracking systems (Greenhouse's 8,357 job boards, Lever's 2,396, Workday's 2,207, Ashby's 3,814, SmartRecruiters' 2,917, Workable's 2,196, Cornerstone's 1,110 and Deel's 161).
- **The newest jobs of all of them, newest first.** Each board finds its newest matches, then the newest of them all are saved, up to Number of jobs (`maxJobs`), with the board each came from in `platform`.
- **Each job once.** A job listed on two boards (a company's Greenhouse posting that Hiring Cafe and eFinancialCareers also carry) is saved once: the same job link, the same company, title and city, or the same company and title posted at the same second.
- **The same filters on every board.** Job titles, places (cities, states, countries, regions, Worldwide), remote or office, job type, posting period, years of experience, words to leave out, and companies.
- **Links go to their own board.** A company link pasted in the search (job-boards.greenhouse.io/stripe) searches that board only; job links of any of the 18 boards are checked by their own board and come back open, closed or not found.
- **A summary per board.** The OUTPUT record says, for every board, how many jobs matched and were saved, how long it took, and any trouble it met.

## How is it different from other job search scrapers?

- **Job boards and company career sites together.** The multi-board actors on the Apify Store read applicant tracking systems or general job boards; this one reads both, India's job boards included, and keeps each job once across them.
- **Live at the moment of your run.** Every board is read when you run it, not from an index built earlier, so a job posted an hour ago can be in your results.
- **Titles that match.** A job matches when its title has every word of one of your lines, so 100 rows for data analyst are 100 data analyst jobs.
- **Parallel, with a time cap.** The boards are read at the same time, and Time per board (`secondsPerBoard`) caps how long any one of them searches: a slow board delivers what it found and the run goes on.

## When should I use it?

- **Job seekers:** one search across every board for your title and city, newest first, each with its apply link.
- **Job boards and aggregators:** a fresh feed of jobs from career sites and job boards in one schema.
- **Recruiters and sales teams:** who is hiring for a role right now, and on which hiring system.
- **AI agents:** one tool that searches every board, instead of a tool per board.

## How much does it cost to search 18 job boards?

Pay per event: $4.00 per 1,000 jobs, or $5.00 per 1,000 with full details, plus $0.01 for each board a search reads, charged when the run starts. Apify's free $5 monthly credit covers about 8 runs of 100 jobs on all 18 boards, or about 20 runs of 50 jobs on 5 boards. Platform usage is included, and there is no monthly fee.

| Event | Price | When it is charged |
|---|---|---|
| Job | $0.004 | One saved job, and one checked job link that is closed or not found |
| Job with details | $0.005 | One saved job with full details on |
| Board searched | $0.01 | Once for each board a search reads, when the run starts (18 when every board is searched); checking job links charges none |

On Apify's paid plans a job costs less: $0.004 on BRONZE, $0.0036 on SILVER and $0.0032 on GOLD and above; a job with details $0.005, $0.0045 and $0.004. The board fee is the same on every plan.

| Run | Cost |
|---|---|
| 100 jobs from all 18 boards | $0.58 |
| 50 jobs from 5 boards | $0.25 |
| 100 jobs from all 18 boards with full details | $0.68 |

Set a maximum cost per run in Apify and the run reads only the boards that fit, keeping room for at least one job, then stops saving at the limit.

## How does the price compare with other job search scrapers?

Every actor on the Apify Store that searches several job boards or applicant tracking systems in one run and had 80 or more users in the last 30 days on 2026-11-13. Users and prices re-read on 2026-11-29, ordered by users; prices are each actor's live price on Apify's free plan that day, with the run start at its default memory.

| Actor | Users, 30 days | What its description names | Per job | Start fee | 100 jobs |
|---|---|---|---|---|---|
| fantastic-jobs/career-site-job-listing-api | 1,601 | 275,000+ career sites on 58 ATS, AI enrichment | $0.012 | $0.01 | $1.21 |
| fantastic-jobs/career-site-job-listing-feed | 278 | The same career sites, as a feed | $0.0025 | $0.10 | $0.35 |
| jobo.world/ats-jobs-api | 266 | 7 million jobs on 200+ ATS | $0.004 | $0.0002 | $0.40 |
| agentx/all-jobs-scraper | 207 | 42 job platforms | $0.0035 | $0.01 | $0.36 |
| factpipe/ats-jobs-feed | 191 | 790,000 jobs on 8 ATS | $0.005 | none | $0.50 |
| yugenox/ats-jobs-search | 176 | Live search of 12,000 career sites on Greenhouse, Lever and Ashby | $0.002 | none | $0.20 |
| hirebase/job-search | 152 | 6.5 million jobs from 80+ ATS, plus LinkedIn postings | $0.005 | $0.004 | $0.50 |
| jtpalms/ats-jobs-index | 91 | 17,000 career sites, indexed twice a day | $0.003 | $0.00005 | $0.30 |
| bovi/greenhouse-lever-ashby-job-scraper | 69 | Greenhouse, Lever and Ashby, by company or preset list | $0.0015 | $0.00005 | $0.15 |
| memo23/career-site-ats-jobs-api | 50 | 116 ATS, fetched at run time | $0.004 | $0.00005 | $0.40 |
| **This actor** | new | 18 boards: 10 job boards and 8 ATS, live | $0.004 | $0.01 a board | $0.58 (18 boards), $0.45 (5 boards) |

Where others are cheaper: all but fantastic-jobs' API cost less than a search of all 18 boards here, because this actor reads every company on every board at the moment of your run, and the board fee pays for that reading; a search of 5 boards ($0.45) costs less than hirebase and factpipe. bovi, yugenox and jtpalms cost far less when Greenhouse, Lever and Ashby are all you need. For one board, the matching actor below costs far less: Hiring Cafe Jobs Scraper charges $0.000062 a job. Where others do more: the database actors cover more applicant tracking systems (58 to 200+) and add AI-extracted fields.

## Which inputs does it take?

| Field | What it does |
|---|---|
| Job titles to find (`searchTerms`) | Job titles or keywords, one per line. A job matches when its title has every word of a line. Empty: the newest jobs of every kind. A pasted board link searches that board only |
| Job boards (`platforms`) | The boards to search, all at the same time. Empty: all 18. Keys or names (Hiring Cafe, YC, Otta) |
| Where the job is (`location`) | Cities, states, countries or regions; Worldwide; Remote alone asks for remote jobs |
| Remote or onsite (`workType`) | remote, hybrid or onsite |
| Posted in the last (`postedWithin`) | 24 hours, 3, 7, 14 or 30 days (the default), any time, or your own period |
| Number of jobs (`maxJobs`) | How many jobs in all, newest first across every board: 100 by default; 0 for every match |
| Only new jobs (`onlyNewJobs`) | On: a run again returns only jobs no earlier run of it delivered, so a schedule never gets or pays for a job twice. Off by default |
| Full details (`includeDetails`) | Adds the description as text and HTML, pay as numbers and the address |
| Leave out words (`excludeTerms`) | Words that leave a job out when its title has them |
| Job type (`employmentType`) | full-time, part-time, contract, intern or temporary |
| Experience (`experienceYears`) | Your years: 3, 2-5, 5+ or fresher. Only boards that state years can match then |
| Match descriptions (`searchDescriptions`) | Matches your words in descriptions too; slower |
| Only these companies (`companies`) | Company names or board links; a board where none is found sits the run out |
| Job links to check (`jobUrls`) | Job links of any of the 18 boards to check instead of searching |
| Time per board (`secondsPerBoard`) | How long each board may search: 240 seconds by default; 0 for no cap of its own |

Example input:

```json
{
  "searchTerms": ["data analyst"],
  "location": ["London"],
  "platforms": ["hiringcafe", "greenhouse", "lever", "ashby", "efinancialcareers"],
  "postedWithin": "7 days",
  "maxJobs": 50
}
```

## What does the output look like?

One row per job, newest first across every board searched. A row from a search for data analyst in London on 2026-11-12:

```json
{
  "title": "EMEA | Senior Data Business Analyst / Product Owner (Contractor)",
  "company": "Infinite Lambda",
  "location": "London",
  "otherLocations": ["Romania", "Sofia I Bulgaria", "Hungary", "Spain", "Slovakia", "Portugal"],
  "workType": "remote",
  "employmentType": "full-time",
  "department": "Customer Success",
  "team": "Customer Success",
  "salary": null,
  "postedAt": "2026-11-11T10:52:26.238+00:00",
  "expiresAt": null,
  "jobUrl": "https://jobs.ashbyhq.com/Infinite%20Lambda/4bdf2b62-422f-4036-8645-cd1ffeef0a27",
  "applyUrl": "https://jobs.ashbyhq.com/Infinite%20Lambda/4bdf2b62-422f-4036-8645-cd1ffeef0a27/application",
  "status": "open",
  "platform": "ashby",
  "companySlug": "Infinite Lambda",
  "companyWebsite": "https://infinitelambda.com",
  "jobId": "4bdf2b62-422f-4036-8645-cd1ffeef0a27",
  "checkedAt": "2026-11-12T20:12:25+00:00"
}
```

| Field | What it holds |
|---|---|
| Job title (`title`) | The job title as the employer wrote it |
| Company name (`company`) | The company that is hiring |
| Main location (`location`), Other locations (`otherLocations`) | Every place the job names |
| Remote or onsite (`workType`) | remote, hybrid or onsite, when the job says |
| Job type (`employmentType`) | full-time, part-time, contract, intern or temporary, when the job says |
| Pay summary (`salary`) | Published pay as text; with full details also `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` |
| Posted on (`postedAt`) | When the job was posted |
| Job board (`platform`) | The board the row came from |
| Job link (`jobUrl`), Apply link (`applyUrl`) | The job on its board, and where to apply |
| Job description (`description`) | With full details: the description as text, and `descriptionHtml` |

Each board adds the fields its own actor gives, such as Hiring Cafe's `seniority`, `skills` and `visaSponsorship`, Y Combinator's `batch`, or Naukri's `experience`; the dataset schema names the boards that fill each field. The OUTPUT record holds the run summary: `boards` has one entry per board with `matchingJobs`, `jobsSaved`, `seconds`, `duplicatesOfOtherBoards` and any `boardsWithErrors`.

## How fast is it?

Minutes, because the boards are read at the same time, the company career sites each in a process of their own. On Apify at the default 8 GB on 2026-11-13: data analyst in London on all 18 boards took 236 s and read every company on every board (Greenhouse's 8,357 job boards in 178 s, Ashby's 3,814 in 83 s, SmartRecruiters' 2,917 in 130 s, Lever's 2,396 in 145 s, Workday's 2,207 in 231 s); the job boards with their own search answered in 2 to 77 s. The example input, software engineer on 5 boards, took 144 s on 2026-12-26 (run y8MuBO8a7IVGkfrYc). Apify gives a run one CPU core for each 4 GB: at 4 GB, a search of all 18 boards is cut at Time per board (`secondsPerBoard`) with part of the big boards unread, and 16 GB runs faster. On a laptop the same day, software engineer on 16 boards took 255 s in one run, while the same search one board at a time added up to 938 s.

## Common questions

### Which boards does it search?

All 18 unless you pick some in Job boards (`platforms`): hiringcafe, greenhouse, lever, workday, ashby, smartrecruiters, workable, cornerstone, deel, ycombinator, wellfound, welcometothejungle, efinancialcareers, naukri, foundit, instahyre, hirist and cutshort. Names work too: Hiring Cafe, YC, Otta, Monster India.

### Why does a run take a few minutes?

Company career sites have no search of their own across companies, so Greenhouse, Lever, Ashby and the other applicant tracking systems read every company's job list. The run takes about as long as its slowest board; lower Time per board (`secondsPerBoard`) to cap it, or pick the boards you need.

### How does it keep each job once?

A job is left out when a board earlier in the newest-first list already gave the same job link, the same company and title in the same city, or the same company and title posted at the same second. In a search for data analyst in London on all 18 boards (Apify, 2026-11-13), 31 jobs that two boards listed were saved once; in the example input's software engineer search on 5 boards, 40.

### Why did a board return nothing?

Its jobs may be older than the newest jobs of the other boards (raise Number of jobs), or it has none for your words and place: India's boards rarely list London jobs. The OUTPUT record's `boards` says what each board matched.

### Does it work on Apify's free plan?

Global Job Search works on Apify's free plan, which pays $0.004 a job and $0.01 a board. The free $5 monthly credit pays for about 8 runs of 100 jobs on all 18 boards, or 20 runs of 50 jobs on 5 boards.

### How often should I run it?

Running Global Job Search once a day keeps a job feed fresh: set Posted in the last (`postedWithin`) to 24 hours, schedule it under Schedules in Apify Console, and match rows on `jobUrl` to skip jobs you already have.

### How do I check a list of job links?

Paste them in Job links to check (`jobUrls`), one per line, from any of the 18 boards. Each goes to its own board and comes back open with the job, closed or not found, in the order pasted. A link of another site is skipped with a note.

### How do I call it from the API, Python, JavaScript, n8n or an AI agent?

Global Job Search runs from the Apify API, Python, JavaScript, n8n, Make or an AI agent over MCP. Each way uses your Apify token (Apify Console, Settings, API & Integrations) and takes the input as JSON keyed by the field names, such as `searchTerms` and `platforms`.

**API.** One call runs the actor and returns its rows (Apify waits up to 300 seconds):

```bash
curl -X POST "https://api.apify.com/v2/acts/anshumanatrey~global-job-search-api/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["data analyst"], "location": ["London"], "platforms": ["hiringcafe", "greenhouse", "ashby"]}'
```

**Python** (`pip install apify-client`):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("anshumanatrey/global-job-search-api").call(run_input={"searchTerms": ["data analyst"]})
for row in client.dataset(run.default_dataset_id).iterate_items():  # apify-client 3+; on 2.x use run["defaultDatasetId"]
    print(row["platform"], row["title"], row["company"], row["location"], row["applyUrl"])
```

**JavaScript** (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const run = await client.actor('anshumanatrey/global-job-search-api').call({ searchTerms: ['data analyst'] });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const row of items) console.log(row.platform, row.title, row.company, row.location, row.applyUrl);
```

**n8n and Make.** In n8n, add the Apify node, pick Run an Actor and get dataset, choose this actor and paste the input JSON. In Make, the Apify app's Run an Actor and Get Dataset Items modules do the same.

**AI agents (MCP).** Add `https://mcp.apify.com?tools=anshumanatrey/global-job-search-api` to your MCP client and sign in with Apify, or send `Authorization: Bearer <YOUR_APIFY_TOKEN>`. The agent gets one tool that searches all 18 boards and sees every input field by its JSON key.

### Is it legal to use?

Global Job Search reads public job postings, the pages any visitor sees without logging in. It is not affiliated with any of the boards it reads. You are responsible for how you use the data, including each board's terms and the privacy laws that apply to you.

## Limitations

- A run takes about as long as its slowest board, up to Time per board (`secondsPerBoard`, 240 seconds by default); a board stopped there delivers what it found, and the OUTPUT record says so.
- Experience (`experienceYears`) keeps only jobs that state years: company career sites state none, so with it set only Hiring Cafe, Y Combinator, Wellfound, Welcome to the Jungle and the India boards can match.
- Each board keeps the limits of its own actor: Workable's jobs feed can end before today's jobs, Instahyre gives the newest of a very broad word's 1,260 best matches, and HiringCafe shows a search's newest 10,000 employers.
- Workday, Y Combinator and Greenhouse limit cloud scrapers (HTTP 429). Workday is read with a connection handshake of our own, and a board that still meets a 429 moves to Apify Proxy by itself, at our cost. A site still refused is named in the OUTPUT record.
- The default 8 GB of memory is what reads all 18 boards in full in about four minutes; a run at 4 GB gets one CPU core and cuts the biggest boards at Time per board.
- Pay is published on part of the jobs only, and `salary` is empty for the rest.
- Places are matched as each board writes them, so a US city next to United States finds more.
- Two listings of one job written differently on two boards (another title, another city) can both be saved.

## Who maintains it?

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)), who publishes a portfolio of data and OSINT actors on Apify Store. For a feature request or a bug, message [LinkedIn](https://linkedin.com/in/anshumanatrey) (fastest), open an issue on the GitHub repo, or write through [atrey.dev](https://atrey.dev).

## Sibling actors

One board at a time, for less:

| Actor | What it searches |
|---|---|
| [Hiring Cafe Jobs Scraper](https://apify.com/anshumanatrey/hiringcafe-jobs-search?fpr=free-access) | HiringCafe's 6 million jobs from employers' own career sites |
| [Greenhouse Jobs Scraper](https://apify.com/anshumanatrey/greenhouse-jobs-search?fpr=free-access) | Jobs from every company on Greenhouse |
| [Lever Jobs Scraper](https://apify.com/anshumanatrey/lever-jobs-search?fpr=free-access) | Jobs from 2,300+ companies on Lever |
| [Workday Jobs Scraper](https://apify.com/anshumanatrey/workday-job-search?fpr=free-access) | Jobs from every company on Workday |
| [Ashby Jobs Scraper](https://apify.com/anshumanatrey/ashby-jobs-search?fpr=free-access) | Jobs from every company on Ashby |
| [SmartRecruiters Jobs Scraper](https://apify.com/anshumanatrey/smartrecruiters-jobs-search?fpr=free-access) | Jobs from 2,900+ companies on SmartRecruiters |
| [Workable Jobs Scraper](https://apify.com/anshumanatrey/workable-job-search?fpr=free-access) | Jobs from every company on Workable |
| [Cornerstone Jobs Scraper](https://apify.com/anshumanatrey/cornerstone-jobs-search?fpr=free-access) | Jobs from every company on Cornerstone |
| [Deel Jobs Scraper](https://apify.com/anshumanatrey/deel-jobs-search?fpr=free-access) | Jobs from every company on Deel ATS, with pay |
| [Y Combinator Jobs Scraper](https://apify.com/anshumanatrey/ycombinator-jobs-search?fpr=free-access) | YC startup jobs from Work at a Startup |
| [Wellfound Jobs Scraper](https://apify.com/anshumanatrey/wellfound-jobs-search?fpr=free-access) | Startup jobs on Wellfound |
| [Welcome to the Jungle Jobs Scraper](https://apify.com/anshumanatrey/welcome-to-the-jungle-jobs-search?fpr=free-access) | Welcome to the Jungle and Otta jobs |
| [eFinancialCareers Jobs Scraper](https://apify.com/anshumanatrey/efinancialcareers-jobs-search?fpr=free-access) | Finance, banking and quant jobs |
| [Naukri Jobs Scraper](https://apify.com/anshumanatrey/naukri-jobs-search?fpr=free-access) | India's biggest job board |
| [Foundit Jobs Scraper](https://apify.com/anshumanatrey/foundit-jobs-search?fpr=free-access) | foundit (Monster India) in 9 countries |
| [Instahyre Jobs Scraper](https://apify.com/anshumanatrey/instahyre-jobs-search?fpr=free-access) | Tech jobs on Instahyre |
| [Hirist Jobs Scraper](https://apify.com/anshumanatrey/hirist-jobs-search?fpr=free-access) | Tech jobs on Hirist |
| [Cutshort Jobs Scraper](https://apify.com/anshumanatrey/cutshort-jobs-search?fpr=free-access) | Startup jobs on Cutshort |

## Documentation

- Apify Store: https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access
- GitHub: https://github.com/AnshumanAtrey/global-job-search-api (docs, API and MCP examples, issues)

## Last updated

2026-11-29 (version 1.0): price comparison re-read
