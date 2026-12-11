# sholajegede.com SEO runbook

Every scheduled or manual SEO run on sholajegede.com and /agent-identity follows this file. Read `profile.md` first, then this file, then the last 10 lines of `log.md`.

Paths on Shola's Mac:
- Portfolio repo: `~/Downloads/sholajegede-portfolio`
- Agent identity repo: `~/Downloads/agent-identity` (guide app: `apps/guide`)
- SEO workspace: `~/Downloads/seo-skills/sites/sholajegede/`
- Skills: `~/Downloads/seo-skills/skills/<skill>/SKILL.md`. Read a skill's SKILL.md before using it.

## Hard rules
1. Never run git. Write files, check them, then end with one code block of commit commands per repo, each starting with `cd ~/Downloads/<repo>`, one command per line, conventional commit message, no co-author lines. Never stage BUILD_LOG.md, BUILD_PLAN.md, CLAUDE.md or AGENTS.md.
2. Don't change copy on /, /work, /hire, bios or the guide landing text. Titles, meta descriptions, schema, canonicals, sitemaps and internal links are in scope. Body copy changes go to Shola as a suggestion in the audit.
3. Never touch `~/Downloads/agent-identity-studio` or the /demos apps.
4. Every claim in guide SEO copy must match the code in the agent-identity repo. Every number comes from Search Console, npm or the repo.
5. Change at most two existing pages per weekly run. If nothing clears the bar, change nothing and log why.
6. Don't change the title of a page in the top 5 unless its clicks fell for 4 weeks.

## Writing rules (no AI slop)
- First person for anything about Shola. ASD-STE100: short sentences, active voice, plain words.
- Run the `avoid-ai-writing` skill on every new title, description and paragraph, and fix every hit.
- Banned: "delve", "landscape", "unlock", "leverage", "seamless", "robust", "in today's", "it's not X, it's Y", "whether you're X or Y", rhetorical questions as filler, closing summaries, decorative em dashes, "(mine)" notes, view counts.
- Titles under 60 characters, the searched words first. Descriptions under 155 characters that say what the reader gets.
- No invented names, customers or examples.

## How to read Search Console
Claude in Chrome (Shola is signed in). Property: `sc-domain:sholajegede.com`. It also holds ferry.sholajegede.com; ignore ferry rows here.
- Pages: `https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Asholajegede.com&num_of_months=3&breakdown=page`
- Queries: same URL without `&breakdown=page`. For one page add `&page=!<url-encoded page URL>`.
- Set rows per page to 500 before reading the table. Compare the last 28 days with the 28 before.
If Chrome or Search Console can't be reached, skip those steps and say so in the log.

## Weekly run
1. Read profile.md, the log tail and inventory.csv.
2. Pull Search Console pages and queries → `seo-performance-audit`. Update inventory.csv.
3. Agent identity first:
   - Any new guide chapter since the last run? Check it: title under 60 chars with the searched term, description, canonical, TechArticle JSON-LD, a link from the guide index and from the previous chapter, listed in /agent-identity/sitemap.xml. Fix what is missing in `apps/guide`.
   - Queries with "agent" in them that get impressions → note which chapter should answer them in the audit (a brief for Shola, via `seo-content-brief`). Don't write chapters; Shola writes them.
4. Then one fix, in this order: a page at position 4–20 with a weak CTR → `title-meta-ctr`; a weakly linked page → `internal-linking-plan`.
5. Run `ai-search-visibility` for: "Shola Jegede", "AI agent identity guide", "how to give an AI agent its own identity". Note what each engine says and any wrong facts.
6. Check: portfolio `node_modules/.bin/tsc --noEmit -p .`; for the guide, a syntax check of changed files (the repo has no installed node_modules on the Mac). Write `audit-YYYY-MM-DD.md`, add one log line, give the commit commands.

## Monthly run (first week of the month)
1. `technical-seo-audit` on the live site: both sitemaps, robots.txt, status codes, canonicals (including that agent-identity-theta.vercel.app pages point to sholajegede.com), JSON-LD on /, /packages/<name> and guide chapters.
2. Check Search Console → Indexing → Pages for new "not indexed" reasons on /agent-identity URLs; request indexing for new chapters.
3. `backlink-profile-review` and `best-of-list-inclusion`: one list or resource page on AI agent identity or MCP auth where the guide fits. Write the pitch for Shola; don't send anything.
4. Update the person facts check: does Google's result for "Shola Jegede" show the right title and description? Note it.

## Shared steps (see ../SHARED.md)
Weekly, at the end of the run:
- A. If this run wrote a new page, draft its LinkedIn and X posts in `socials/`.
- B. Make `ai-baseline.md` if it doesn't exist, using the prompts "Shola Jegede", "AI agent identity guide", "how to give an AI agent its own identity". Otherwise re-run them and note only changes.
- E. Add every URL this run changed to `monitor.csv`, and re-check the URLs from the last run.
- F. Read Bing Search Performance and AI Performance next to Search Console.
Monthly, at the end of the run:
- C. Off-site: Bing backlinks, one list pitch and two Reddit or Quora answer drafts in `outreach/`.
- D. Brand facts: keep `facts.md` and the site's JSON-LD in step.
- E. Referrer report from Vercel Analytics, tied to last month's changes.
- F. Bing sitemaps and recommendations.

## Log format (log.md)
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`
