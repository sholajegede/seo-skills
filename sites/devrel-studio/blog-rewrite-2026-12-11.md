# devrel.studio blog rewrite — 2026-12-11

All four posts rewritten from scratch on the same URLs. Data: full text of the 203 open listings on the devrel.studio board (Convex `jobs:bySlug`, read 10 Dec 2026), plus outside sources linked in each post. Byline changed from "DevRel Studio" to Shola Jegede (Person, linked to sholajegede.com/#person), with a visible "Updated" date.

## Skill screen (all 52)
Applied to every post:
- search-intent-match: each post now matches its SERP type (how-to with framework table; salary data page with table; checklist; role breakdown table).
- keyword-cannibalization-check: salary post (informational, "developer advocate salary") vs /jobs/salaries (data tool) kept apart and linked; job types post vs /jobs/roles/* linked, not competing.
- seo-content-brief: brief per post = keyword, intent, outline below, facts from board data.
- query-fan-out-coverage + ai-prompt-research: H2s written as the sub-questions people ask; FAQ covers the rest.
- ai-citable-pages: TL;DR + 40–80 word answer block under the H1; each H2 opens with a standalone answer; numbers with dates and counts.
- seo-blog-writer: TL;DR, answer-first, short intro, decision-focused close, FAQ, sources.
- eeat-trust-review: named author, method stated (what was counted, when), limits stated where the data is thin, first-party data.
- on-page-seo-review + title-meta-ctr: titles 53–61 chars with the keyword first; descriptions 140–155.
- internal-linking-plan: every post links /jobs or /jobs/salaries and the other posts.
- schema-markup: BlogPosting with Person author, dateModified; FAQPage from the "Questions people ask" section; breadcrumbs (template).
- image-seo: covers are generated per slug by components/blog/cover.tsx; no new images needed.
- seo-content-qa: critical checks passed (no invented numbers, every external claim linked, no banned phrases, no em dashes, parser renders every block).
- avoid-ai-writing (Anthropic skill): banned-word scan clean; unverified claims removed or marked "I think".

Used for decisions, no change needed: comparison-page-writer (salary-site comparison section follows its "source every competitor claim" rule), programmatic-seo-plan and topic-cluster-map (posts sit as spokes to /jobs hubs), site-content-inventory, xml-sitemap-check (posts in sitemap from files), technical-seo-audit, seo-change-monitor (check after deploy), seo-opportunity-research (backlog in profile.md).

Not applicable to blog posts: ai-agent-readiness, ai-brand-facts, ai-search-visibility (weekly run), ai-shopping-visibility, ai-traffic-analytics, backlink-profile-review, best-of-list-inclusion, chatgpt-business-profile, cms-publishing-adapter (files are the CMS), dataforseo-ai-tracker, ecommerce-seo-audit, google-ai-overviews-audit, hreflang-international, landing-page-seo-audit, landing-page-writer, linkedin-for-ai-search, local-ai-visibility, local-seo-audit, mcp-directory-publisher, page-to-social-posts (after publish), parasite-seo-plan, posthog-change-impact, reddit-quora-answers, reviews-for-ai-answers, seo-performance-audit (weekly run), seo-start-here, seo-strategy-plan, site-migration-check, sponsored-placement-vetting, youtube-for-ai-answers.

## Data notes for Shola
- /jobs/salaries shows senior advocacy ($108K) below mid ($196K) because it mixes regions. North America only: mid $200K, senior $194K. Worth splitting the page by region.
- About 20 of 58 "developer experience" listings are internal developer-productivity engineering (Stripe, Snowflake, Coinbase...). They inflate the DX count and pay. Worth a separate family or a filter.
