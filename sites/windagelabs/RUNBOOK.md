# Windage Labs SEO runbook

Every scheduled or manual SEO run on windagelabs.com follows this file. Read `profile.md` first, then this file, then the latest lines of `log.md`.

Paths on Shola's Mac:
- Site repo: `~/Downloads/windagelabs` (github.com/windagelabs/website)
- SEO workspace: `~/Downloads/seo-skills/sites/windagelabs/` (profile.md, inventory.csv, audits, log.md)
- Skills: `~/Downloads/seo-skills/skills/<skill>/SKILL.md` — read a skill's SKILL.md before using it.

## Hard rules
1. Only completed work. Never make a page, title or claim about an unfinished study. Never cite the Mastra vs LangChain pilot as a Windage study.
2. Every number comes from the repo's data files (`data/*.json`) or a cited source with a date. If a number can't be checked, leave it out.
3. Never run git. Write files, run `npm run typecheck`, then end with one code block of commit commands that starts with `cd ~/Downloads/windagelabs`, one command per line, conventional commit message, no co-author lines.
4. Never edit `data/price-tracker.json` by hand. Only `npm run prices` changes it, and only in the monthly run.
5. Change at most one existing page and add at most one new page per weekly run. If nothing clears the bar, change nothing and log why.
6. Protect pages that already rank in the top 5: don't change their titles unless clicks fell for 4 weeks.

## Writing rules (no AI slop)
Every piece of copy, new or changed, passes all of these before it is saved:
- ASD-STE100 Simplified Technical English: short sentences, active voice, one idea per sentence, plain words.
- Run the `avoid-ai-writing` skill on the draft and fix every hit.
- Banned: "delve", "landscape", "unlock", "leverage", "seamless", "robust", "in today's", "it's not X, it's Y", "whether you're X or Y", rule-of-three lists for rhythm, rhetorical questions as headings, closing summaries that repeat the page, em dashes used as decoration.
- Open with the answer or the number. No throat-clearing first sentence.
- State as fact only what the data shows. Anything else is phrased as a limit or left out.
- No invented names, quotes, customers or examples. No filler a reader already knows.
- Read the final text once as a sceptical engineer: if a sentence could appear on any AI cost site, cut or replace it with a Windage number.

## How to read Search Console
Use Claude in Chrome (Shola is signed in). Property: `sc-domain:windagelabs.com`.
- Pages: `https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Awindagelabs.com&num_of_months=3&breakdown=page`
- Queries: same URL without `&breakdown=page`. For one page add `&page=!<url-encoded page URL>`.
- Compare the last 28 days with the 28 days before (date picker → Compare).
Save the numbers you used in the audit file. If Chrome or Search Console can't be reached, skip steps that need it and say so in the log.

## Weekly run
1. Read profile.md, the last 10 lines of log.md and inventory.csv.
2. Pull Search Console (pages and queries, last 28 days vs previous 28) → run `seo-performance-audit`. Update the metrics columns in inventory.csv.
3. Pick one improvement, in this order of preference, using the skill named:
   - a page at position 4–20 with impressions and a weak CTR → `title-meta-ctr`
   - a page at position 11–30 whose content misses the query → `on-page-seo-review`
   - an orphan or weakly linked page → `internal-linking-plan`
   Make the change in the repo.
4. New page, only if a real one exists:
   - a data insight the price tracker supports (add a rule in `lib/insights.ts`, numbers computed from the data), or
   - an explainer that answers a query we already get impressions for → `seo-content-brief` → `seo-blog-writer` → `seo-content-qa`. Explainers live in `content/posts/*.mdx`.
5. Run `ai-search-visibility` for 3 prompts: "Windage Labs", "LLM API price history", "what does an AI task cost". Note what each engine says and any wrong facts.
6. `npm run typecheck`. Write `audit-YYYY-MM-DD.md`, add one line to log.md, give the commit commands.

## Monthly run (first week of each month)
1. `npm run prices` → refreshes the price tracker from LiteLLM. Then `node scripts/check-prices.mjs`.
2. List every insight page whose numbers changed or that appeared or disappeared. For each, run `seo-content-qa` and check every sentence against the data.
3. `npm run typecheck`. Give the commit commands. After Shola deploys, he runs `npm run indexnow`.
4. Run `technical-seo-audit` on the live site (sitemap, robots, status codes, canonicals, schema).
5. Run `best-of-list-inclusion` for one target list that cites LLM price data.
6. Note in the log whether a new Zenodo version of the dataset is due (Shola decides).

## Per finished study (manual, when Shola says a study is done)
`seo-content-brief` → study page → `schema-markup` (ScholarlyArticle/Dataset) → `page-to-social-posts` (LinkedIn, X) → `best-of-list-inclusion`.

## Shared steps (see ../SHARED.md)
Weekly, at the end of the run:
- A. If this run wrote a new page, draft its LinkedIn and X posts in `socials/`.
- B. Make `ai-baseline.md` if it doesn't exist, using the prompts "Windage Labs", "LLM API price history", "what does an AI task cost". Otherwise re-run them and note only changes.
- E. Add every URL this run changed to `monitor.csv`, and re-check the URLs from the last run.
- F. Read Bing Search Performance and AI Performance next to Search Console.
Monthly, at the end of the run:
- C. Off-site: Bing backlinks, one list pitch and two Reddit or Quora answer drafts in `outreach/`.
- D. Brand facts: keep `facts.md` and the site's JSON-LD in step.
- E. Referrer report from Vercel Analytics, tied to last month's changes.
- F. Bing sitemaps and recommendations.

## Log format (log.md)
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`
