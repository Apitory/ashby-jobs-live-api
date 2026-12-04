# How to get live Ashby job listings via API

You need current job postings from Ashby-hosted career boards — for a niche job board, competitor hiring monitoring, or market research — and you need them as they are *now*, not as an aggregator indexed them hours or days ago. This guide shows the usual routes, where they grind, and the direct route.

## The usual ways, and their friction

- **Checking boards by hand** works for three companies, not thirty. Postings open and close daily, and every board has to be revisited to notice.
- **Indexed job APIs** serve a pre-built database: jobs are crawled, indexed, and served from a snapshot that can lag behind the real board, with values derived along the way — sometimes wrongly. You can get postings that closed yesterday and miss ones that opened this morning, because the crawler has not visited yet.
- **Scraping career pages** means maintaining a parser per employer. Boards change their markup, JavaScript hides the listings, and every redesign breaks your pipeline.

## The Actor way

The [Ashby Jobs Actor](https://apify.com/apitory/ashby-jobs-live-api) on Apify is the Career Site Jobs engine dedicated to Ashby. It skips the index entirely: every run calls the companies' own Ashby boards directly — via the official public Ashby posting API — seconds before the data lands in your dataset. No HTML scraping, no proxies, no login. Every record carries the complete description text and a `fetchedAt` timestamp, so diffing consecutive runs shows you roles opening and closing in real time.

It also ships with a **default pack of 140 Ashby boards, verified live with 6,961 open jobs** (counted at verification, 2026-11-26): run it with no company list to pull the whole pack, or pass your own board slugs instead. Ashby is where AI labs and funded tech startups hire — the pack is heavy on AI labs, AI infrastructure, GPU cloud and dev tools, with fintech, health-AI, security and SaaS around them.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "companies": [
    { "ats": "ashby", "companyId": "openai" },
    { "ats": "ashby", "companyId": "ramp" },
    { "ats": "ashby", "companyId": "linear" }
  ],
  "maxResults": 2000
}
```

The `companyId` is the board slug: `jobs.ashbyhq.com/<slug>`. Add any mix of Ashby companies, plus optional keyword (title / department / team) and location filters. Ashby records carry structured city / region / country, team, employment type and workplace — fields Greenhouse lacks. One honest note: Ashby's feed carries **no company display name**, so `company` is always `null` and the board slug in `companyId` is the identifier.

## Sample output

One real record from a live run of this engine — the full record is in [`sample-output.json`](sample-output.json) (`descriptionText` trimmed, as in the listing):

```json
{
  "ats": "ashby",
  "companyId": "ashby",
  "company": null,
  "jobTitle": "Engineering Manager - EU",
  "url": "https://jobs.ashbyhq.com/Ashby/7458d4e9-da2e-47bd-98cb-adfda43d42b2",
  "location": "Remote - European Union",
  "department": "Engineering",
  "team": "EMEA Engineering",
  "employmentType": "FullTime",
  "postedAt": "2024-03-04T14:29:08.532+00:00",
  "fetchedAt": "2026-11-25T20:37:32.571Z"
}
```

## What people use it for

- **Power an AI/tech job board** — Ashby is the ATS of the AI industry; schedule daily runs over the boards in your niche and diff against yesterday to surface new and closed roles.
- **Competitor hiring monitoring** — watch a fixed list of companies; diff consecutive runs to see roles open and close in real time.
- **Talent-market research** — aggregate live postings (with full text) for skills, remote-policy and hiring-velocity analysis across the AI sector.
- **Lead generation** — companies hiring aggressively are companies buying tools; a hiring spike is a buying signal.

## Pricing

Pay per result: **$3.00 per 1,000 jobs** ($0.003 per record), plus a minimal Actor start fee ($0.00005). The run summary is not charged — it goes to the Key-Value store, not your dataset.

## Run it

**[Ashby Jobs — Live API — Apify Store](https://apify.com/apitory/ashby-jobs-live-api)**

Support: support@apitory.com.

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Greenhouse Jobs — Live API](https://github.com/Apitory/greenhouse-jobs-live-api) — run it on Apify: https://apify.com/apitory/greenhouse-jobs-live-api
- [AI Startup Jobs — Live Pack](https://github.com/Apitory/ai-startup-jobs-live) — run it on Apify: https://apify.com/apitory/ai-startup-jobs-live
- [LinkedIn Jobs — Live API (No Silent Empty Results)](https://github.com/Apitory/linkedin-jobs-live-api) — run it on Apify: https://apify.com/apitory/linkedin-jobs-live-api

- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live

- [Fintech Jobs — Live Pack](https://github.com/Apitory/fintech-jobs-live) — run it on Apify: https://apify.com/apitory/fintech-jobs-live
- [Climate Jobs — Live Pack](https://github.com/Apitory/climate-jobs-live) — run it on Apify: https://apify.com/apitory/climate-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
