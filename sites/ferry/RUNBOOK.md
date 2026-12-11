# Ferry SEO runbook

Every scheduled or manual SEO run on Ferry follows this file. Read `profile.md` first, then this file, then the last 10 lines of `log.md`.

Paths on Shola's Mac:
- Repo: `~/Downloads/ferry`
- SEO workspace: `~/Downloads/seo-skills/sites/ferry/`
- Skills: `~/Downloads/seo-skills/skills/<skill>/SKILL.md`. Read a skill's SKILL.md before using it.

## Hard rules
1. Never run git, never deploy. Run `git status` first and don't edit any file that already has uncommitted changes. End with one code block of commit commands that starts with `cd ~/Downloads/ferry`, adds only the files this run wrote (by path, never `git add -A` or `.`), one command per line, conventional commit message, no co-author lines. Never stage BUILD_LOG.md, BUILD_PLAN.md, CLAUDE.md or AGENTS.md.
2. One new blog post per weekly run, at most. If no topic clears the bar, write none and log why.
3. Every fact about another tool is checked that day on its live site, docs or repo (Claude in Chrome or WebFetch). If a fact can't be checked, leave it out. The post says the check date.
4. Every fact about Ferry matches the code: `src/lib/content.ts` (faqs), `src/lib/compare.ts` (`ferry` object), `src/lib/plans.ts`.
5. Don't change the title of a page in the top 5 unless its clicks fell for 4 weeks.

## Writing rules (no AI slop)
- Open with the verdict in one or two sentences. Then the evidence.
- ASD-STE100: short sentences, active voice, plain words. First person sparingly ("I checked both sites on...").
- Run the `avoid-ai-writing` skill on every draft and fix every hit.
- Banned: "delve", "landscape", "unlock", "leverage", "seamless", "robust", "game-changer", "in today's", "it's not X, it's Y", "whether you're X or Y", rhetorical-question headings, closing summaries, decorative em dashes.
- Say when another tool is the better pick. Ferry gets its own section near the end, with one line saying Shola builds it.
- No invented names, quotes, tests or numbers. A number needs a source or a check you did.
- Markdown only uses what src/lib/markdown.tsx renders: ## and ### headings, paragraphs, - and 1. lists, | tables, > callouts, ``` code, **bold**, `code`, [links](url).

## How to read Search Console
Claude in Chrome (Shola is signed in). Property `sc-domain:useferry.dev`. Until about March 2027, also read `sc-domain:sholajegede.com` filtered to `ferry.sholajegede.com` to watch the old URLs drop as the Change of Address completes.
- `https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Auseferry.dev&num_of_months=3&breakdown=page`
- Set rows per page to 500. Compare the last 28 days with the 28 before.
If Chrome or Search Console can't be reached, skip those steps and say so in the log.

## Weekly run
1. Read profile.md, the log tail and inventory.csv. Run `git status` in the repo.
2. Pull Search Console pages and queries for Ferry → `seo-performance-audit`. Update inventory.csv. Add new query ideas to the profile backlog.
3. Pick the next post from the backlog in profile.md (the restructure list in docs/restructure.md section 9 is done). A freelancer query that already gets impressions beats the list order. `seo-content-brief` → write the post in `content/blog/<slug>.md` (frontmatter: title under 55 chars, description under 155, date, updated) → `seo-content-qa`. Link to the matching /compare page and one earlier post.
4. If a post is older than 90 days and has impressions at position 4–20, re-check its facts, update `updated`, and fix the title with `title-meta-ctr`. This counts as the week's change if there was no new post.
5. Check: `npx --no-install tsc --noEmit`. Write `audit-YYYY-MM-DD.md` only if something was found; always add one log line; give the commit commands.

## Monthly run (first week of the month)
1. `technical-seo-audit`: useferry.dev /sitemap.xml, /blog/sitemap.xml, robots.txt, status codes, canonicals, BlogPosting and Article schema. Check that www.useferry.dev, ferry.sholajegede.com and app.ferry.sholajegede.com still 308 to useferry.dev / app.useferry.dev, and the Change of Address status.
2. Re-check the competitor facts in `src/lib/compare.ts` on their live sites. Update rows that changed and the `checked` month. List what changed in the audit.
3. Request indexing in Search Console for posts published in the last month that are not indexed.
4. `best-of-list-inclusion`: find one "AirDrop alternatives" / "file transfer tools" list where Ferry fits. Write the pitch for Shola; don't send it.
5. Run `ai-search-visibility` for: "WeTransfer alternative for freelancers", "best way to send a large video to a client", "how should a photographer deliver photos to a client". Note whether Ferry shows up.

## Shared steps (see ../SHARED.md)
Weekly, at the end of the run:
- A. If this run wrote a new page, draft its LinkedIn and X posts in `socials/`.
- B. Make `ai-baseline.md` if it doesn't exist, using the prompts "WeTransfer alternative for freelancers", "best way to send a large video to a client", "how should a photographer deliver photos to a client". Otherwise re-run them and note only changes.
- E. Add every URL this run changed to `monitor.csv`, and re-check the URLs from the last run.
- F. Read Bing Search Performance and AI Performance next to Search Console.
Monthly, at the end of the run:
- C. Off-site: Bing backlinks, one list pitch and two Reddit or Quora answer drafts in `outreach/`.
- D. Brand facts: keep `facts.md` and the site's JSON-LD in step.
- E. Referrer report from Vercel Analytics, tied to last month's changes.
- F. Bing sitemaps and recommendations.

## Log format (log.md)
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`
