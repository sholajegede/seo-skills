# Selfra SEO runbook

Every scheduled or manual SEO run on selfra.ai follows this file. Read `profile.md` and `facts.md` first, then this file, then the last 10 lines of `log.md`.

Paths on Shola's Mac:
- Repo: `~/Downloads/selfra-ai`
- SEO workspace: `~/Downloads/seo-skills/sites/selfra/`
- Skills: `~/Downloads/seo-skills/skills/<skill>/SKILL.md`. Read a skill's SKILL.md before using it.

## Hard rules
1. Never run git or deploy. Run `git status` first and don't edit files with uncommitted changes. End with one code block of commit commands that starts with `cd ~/Downloads/selfra-ai`, adds only the files this run wrote by path (the post, its cover in public/blog/, its drawing in public/blog/art/ and the two scripts if changed), one command per line, conventional commit message, no co-author or "Generated with" lines. Never stage BUILD_PLAN.md, PROGRESS.md, CLAUDE.md or AGENTS.md.
2. One new blog post per weekly run, written as `content/blog/<slug>.md` and left uncommitted. Shola reviews and publishes by committing.
3. Never touch Convex functions, the schema, auth (Clerk, src/proxy.ts) or anything under /admin.
4. Change at most two existing page templates per weekly run. If nothing clears the bar, change nothing and log why.
5. Selfra has no customers yet. Never invent a customer, a result, a quote, a stat or a name. Facts come from facts.md or a linked, dated source. Anything else is an opinion, written with "we think".

## Writing rules (no AI slop)
- Posts are credited to the Selfra team, never to Shola by name. Write as "we" (we think, we checked), and call Selfra "our product" where it comes up.
- Plain and conversational, like a coworker who's also a friend teaching you: contractions, connected sentences, "Take X as an example". Not stiff, not clipped fragments.
- Titles under 60 characters with the searched words first; descriptions under 155 characters that say what the reader gets.
- Open with a short answer (2 to 3 sentences). Every H2 answers its own question in its first sentence.
- Every number has a source with a date. Competitor prices are read on their own pricing page that day.
- Examples describe people by role and kind of company, never by an invented name.
- Each post is about the outcome the founder wants (leads, calls, deals), not how Selfra is built.
- Run `avoid-ai-writing` on every draft. Banned: "delve", "landscape", "unlock", "leverage", "seamless", "robust", "game-changer", "in today's", "it's not X, it's Y", "whether you're X or Y", rhetorical-question headings, closing summaries, em dashes, "lands".
- Markdown only uses what src/lib/blog/markdown.ts renders. End with "## Questions people ask" (3 to 5 ### questions) and "## Sources".
- Every post is designed, not just written. Fill all the front matter: category (Getting customers, Writing posts or Buying guides), cover, coverAlt, takeaways (three short points split by " | "), quote (one line from the post for the pull quote) and rank. Read the notes at the top of src/lib/blog/server.ts.
- Each post gets its own drawing. Add a new function to scripts/blog-art.mjs in the same style (flat fills, thick ink outline, Selfra colours, one object that shows the post's idea, no text except a symbol), add its look to scripts/blog-covers.mjs, set `cover:` to its name, then run `node scripts/blog-covers.mjs`. Look at the SVG before you finish. Reuse a drawing only if nothing new fits.
- Give the body some shape: a table when comparing, a numbered list for steps, a short `>` callout for the one thing to remember.
- Link to /how-it-works or /pricing, and to at least two other posts. Link /compare/ghostwriter or /compare/taplio when the post weighs them.

## How to read Search Console
Claude in Chrome (Shola is signed in). Property `sc-domain:selfra.ai`.
- `https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Aselfra.ai&num_of_months=3&breakdown=page`
- Rows per page 500. Compare the last 28 days with the 28 before.
If Chrome or Search Console can't be reached, skip those steps and say so in the log.

## Weekly run (Thursday)
1. Read profile.md, facts.md, the log tail. Run `git status` in the repo.
2. Pull Search Console pages and queries → `seo-performance-audit`. Tag each page: blog, compare, tools, marketing.
3. Write this week's post: pick from profile.md's backlog (a query that already gets impressions wins; check `keyword-cannibalization-check` against existing posts and /compare pages) → `seo-content-brief` → write `content/blog/<slug>.md` → `seo-content-qa` → `avoid-ai-writing`. Check every fact live that day. Set `date` and `updated` to today.
4. One template fix, in this order: a page at position 4 to 20 with weak CTR → `title-meta-ctr`; weak links between posts, /compare and /tools → `internal-linking-plan`.
5. `node_modules/.bin/tsc --noEmit`. One log line; an audit file only if something was found; the commit commands.

## Monthly run (first week of the month)
1. `technical-seo-audit`: sitemap in Search Console and Bing, robots.txt, canonicals, noindex on app paths and admin.selfra.ai, Article and Breadcrumb JSON-LD on posts.
2. `seo-strategy-plan` refresh: move backlog items up or down from Search Console queries; add up to three new ones from People Also Ask.
3. Refresh any post whose competitor prices are older than 90 days (`seo-blog-writer` refresh mode; keep URL and title unless Search Console says otherwise).
4. `best-of-list-inclusion`: one "LinkedIn tools for founders" or "Taplio alternatives" list where Selfra fits. Draft the pitch; don't send it.

## Prompts for AI visibility (SHARED.md B)
"best LinkedIn ghostwriting tool for founders", "Taplio alternatives", "how can a B2B founder get customers from LinkedIn without writing", "LinkedIn ghostwriter cost".

## Shared steps (see ../SHARED.md)
Weekly, at the end of the run:
- A. If this run wrote a new page, draft its LinkedIn and X posts in `socials/`.
- B. Make `ai-baseline.md` if it doesn't exist, using the prompts above. Otherwise re-run them and note only changes.
- E. Add every URL this run changed to `monitor.csv`, and re-check the URLs from the last run.
- F. Read Bing Search Performance and AI Performance next to Search Console.
Monthly, at the end of the run:
- C. Off-site: Bing backlinks, one list pitch and two Reddit or Quora answer drafts in `outreach/` (r/startups, r/sales, r/linkedin; affiliation stated).
- D. Brand facts: keep `facts.md` and the site's JSON-LD in step.
- E. Referrer report from Vercel Analytics, tied to last month's changes.
- F. Bing sitemaps and recommendations.

## Log format (log.md)
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`
