# devrel.studio SEO log
`YYYY-MM-DD | weekly|monthly | what changed | files | numbers that drove it | next`

2026-12-11 | setup | sitemap submitted; homepage title; canonicals + metadataBase; client subdomains noindex; blog title length | app/layout.tsx, app/page.tsx, app/pricing|contact|privacy|terms/page.tsx, app/(subdomain)/[subdomain]/layout.tsx, app/blog/[slug]/page.tsx, lib/blog/draft.ts, lib/blog/prompts.ts | 248 impr/16 months, no sitemap, kinde subdomain indexed | Vercel apex fix; recheck sitemap status
2026-12-11 | update | www now 308s to devrel.studio (Vercel); blog moved from the Convex engine to content/blog Markdown; weekly run now writes one post | profile.md, RUNBOOK.md | - | export the 4 old posts with scripts/export-blog-posts.mjs
2026-12-11 | rewrite | all 4 posts rewritten (board data 10 Dec, Person byline, updated dates) | content/blog/*.md, app/blog/[slug]/page.tsx | 203 listings, 143 with pay | publish, then request indexing
2026-12-11 | update | added to Bing (sitemaps submitted); shared steps A–F (socials, AI baseline, outreach, facts, monitor, Bing) | RUNBOOK.md, facts.md, monitor.csv | - | first run writes ai-baseline.md
