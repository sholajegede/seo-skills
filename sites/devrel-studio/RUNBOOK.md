# devrel.studio SEO runbook

Every scheduled or manual SEO run on devrel.studio follows this file. Read `profile.md` first, then this file, then the last 10 lines of `log.md`.

Paths on Shola's Mac:
- Repo: `~/Downloads/devrel_studio`
- SEO workspace: `~/Downloads/seo-skills/sites/devrel-studio/`
- Skills: `~/Downloads/seo-skills/skills/<skill>/SKILL.md`. Read a skill's SKILL.md before using it.

## Hard rules
1. Never run git or deploy. Run `git status` first and don't edit files with uncommitted changes. End with one code block of commit commands that starts with `cd ~/Downloads/devrel_studio`, adds only the files this run wrote by path, one command per line, conventional commit message, no co-author lines. Never stage BUILD_PLAN.md, PROGRESS.md, CLAUDE.md or AGENTS.md. Never touch Convex functions or the schema.
2. One new blog post per weekly run, written as a file in `content/blog/` and left uncommitted. Shola reviews and publishes by committing. Never commit, never deploy.
3. Never change anything that could affect kinde.devrel.studio or any client dashboard, apart from keeping them noindex.
4. Change at most two existing page templates per weekly run. If nothing clears the bar, change nothing and log why.
5. Every number comes from Search Console, the live site or Convex data. No invented numbers.

## Writing rules (no AI slop)
- Titles under 60 characters with the searched words first; descriptions under 155 characters that say what the reader gets.
- Open with the answer in one or two sentences, then the evidence. ASD-STE100: short sentences, active voice, plain words.
- Every number comes from a source with a date, or from devrel.studio's own live job data (say "N open roles on devrel.studio on <date>"). If a claim can't be checked, leave it out.
- Run the `avoid-ai-writing` skill on every draft and fix every hit.
- Banned: "delve", "landscape", "unlock", "leverage", "seamless", "robust", "game-changer", "in today's", "it's not X, it's Y", "whether you're X or Y", rhetorical-question headings, closing summaries, decorative em dashes.
- No invented names, quotes, companies or examples.
- Markdown only uses what lib/blog/markdown.ts renders. End with "## Questions people ask" (3–5 ### questions people search) and "## Sources".
- Link to at least one /jobs page (a role, company or salary page) and one earlier post.

## How to read Search Console
Claude in Chrome (Shola is signed in). Property `sc-domain:devrel.studio`.
- `https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Adevrel.studio&num_of_months=3&breakdown=page`
- Set rows per page to 500. Compare the last 28 days with the 28 before.
If Chrome or Search Console can't be reached, skip those steps and say so in the log.

## Weekly run
1. Read profile.md, the log tail. Run `git status` in the repo.
2. Pull Search Console pages and queries → `seo-performance-audit`. Note which section each page belongs to (jobs, companies, roles, blog, hire, marketing).
3. Write this week's post: pick from profile.md's backlog (a query that already gets impressions wins) → `seo-content-brief` → write `content/blog/<slug>.md` → `seo-content-qa`. Check facts on live sources that day (Claude in Chrome or WebFetch). Set `date` and `updated` to today. The post goes live only when Shola commits and deploys it.
4. Jobs: in Search Console → Indexing → Pages, note how many /jobs/ URLs are indexed vs "Discovered – currently not indexed". If many expired job URLs return 404, propose a 410 or a redirect to the role page in the log.
5. One template fix, in this order: a template (job, company, role, blog post) whose pages sit at position 4–20 with weak CTR → `title-meta-ctr`; weak internal links between jobs, roles, companies and blog → `internal-linking-plan`.
6. Run `ai-search-visibility` for: "DevRel jobs board", "developer advocate salary", "how to measure developer relations". Note whether devrel.studio shows up.
7. `node_modules/.bin/tsc --noEmit`. Add one log line; write an audit file only if something was found; give the commit commands.

## Monthly run (first week of the month)
1. `technical-seo-audit`: sitemap status in Search Console, robots.txt, canonicals on www vs apex, status codes of expired jobs, JobPosting fields (validThrough, hiringOrganization, jobLocationType), noindex on client subdomains.
2. Search Console → Enhancements → Job postings: list errors and fix the template if needed.
3. `best-of-list-inclusion`: find one "DevRel resources" / "developer advocate job boards" list where devrel.studio fits. Write the pitch for Shola; don't send it.

## Shared steps (see ../SHARED.md)
Weekly, at the end of the run:
- A. If this run wrote a new page, draft its LinkedIn and X posts in `socials/`.
- B. Make `ai-baseline.md` if it doesn't exist, using the prompts "DevRel jobs board", "developer advocate salary", "how to measure developer relations". Otherwise re-run them and note only changes.
- E. Add every URL this run changed to `monitor.csv`, and re-check the URLs from the last run.
- F. Read Bing Search Performance and AI Performance next to Search Console.
Monthly, at the end of the run:
- C. Off-site: Bing backlinks, one list pitch and two Reddit or Quora answer drafts in `outreach/`.
- D. Brand facts: keep `facts.md` and the site's JSON-LD in step.
- E. Referrer report from Vercel Analytics, tied to last month's changes.
- F. Bing sitemaps and recommendations.

## Log format (log.md)
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`
