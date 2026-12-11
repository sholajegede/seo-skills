# Site profile: windagelabs.com

Read this before any SEO skill runs on this site.

## What the site is
Windage Labs is an independent research lab in Lagos that measures what AI costs in production. It publishes studies, open data (the LLM price tracker, DOI 10.5281/zenodo.25028067, CC BY 4.0) and explainers on cost per task. It sells one paid offer: a fixed-fee AI cost audit, then implementation and a monthly re-measure.

## Who we want to reach
1. Founders and engineering leads at AI-native startups whose model bill is a real cost line (first: Nigerian and UK startups; research is global).
2. AI investors and researchers who cite cost data.
3. Engineers searching for model prices, price history and cost comparisons (top of funnel; they find the data and subscribe).

## Conversion pages
- /advisory (cost audit) — primary
- /subscribe (The Windage Note) — secondary
- /data (dataset downloads, citations) — authority

## Rules that override any skill
- Show only completed work. Unfinished studies never get their own pages, titles or claims. Tools appear at most as "upcoming".
- Never cite the Mastra vs LangChain pilot as a Windage study. The URL /research/mastra-vs-langchain-pilot is gone (410).
- Every number comes from the lab's data or a cited source, with a date. No invented figures, no estimates presented as measurements.
- Writing: ASD-STE100 Simplified Technical English. Plain, short, active. No decorative charts.
- Shola does every commit and push. Claude writes files and gives commit commands.

## Section map
| Section | URL pattern | Role in SEO |
|---|---|---|
| Home, About, Independence, Methodology | / , /about, /independence, /methodology | Brand and trust (E-E-A-T) |
| Research | /research, /research/[study] | Completed studies only |
| Explainers | /research/[mdx-slug] | "How to read your bill" style guides |
| Insights | /insights/[slug] | Data-led pages built from the price tracker. **This is the growth section** (replaces the earlier /blog idea) |
| Data | /data, /data/price-tracker/{csv,json} | Dataset authority, citations |
| Advisory | /advisory | Conversion |

## Competitors in search
Price trackers and cost pages: gravity.fast, benchlm.ai, usagepricing.com, aimultiple.com, tokencostcalculator.pages.dev, artificialanalysis.ai, Helicone and Portkey cost pages.
Our difference: a DOI-backed dataset, cost per task (a fixed workload) and not only cost per token, sourced corrections, and an independent lab.

## Repo
~/Downloads/windagelabs → github.com/windagelabs/website (Next.js App Router + Convex, Vercel)
