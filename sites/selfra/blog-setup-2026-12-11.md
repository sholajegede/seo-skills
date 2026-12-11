# Selfra blog setup — 2026-12-11

Built selfra.ai/blog in the site's own design and wrote 12 posts from research on 11 Dec 2026. No keyword tool: topics come from SERPs, competitor blogs, People Also Ask and the buying decision Shola named (ghostwriter vs tool, ghostwriter cost, Taplio alternatives, how founders get customers, founder-led sales).

## Posts (cluster → slug → target query)
Hub, getting customers: how-founders-get-customers-from-linkedin ("how founders get customers from linkedin")
- founder-led-sales-linkedin ("founder-led sales linkedin")
- what-to-post-on-linkedin-as-a-founder ("what to post on linkedin as a founder")
- turn-sales-calls-into-linkedin-posts ("turn sales calls into linkedin posts")
- how-often-should-founders-post-on-linkedin ("how often should founders post on linkedin")
- track-leads-from-linkedin-posts ("track leads from linkedin posts")
- linkedin-profile-for-founders ("linkedin profile for founders")
Buying decision: linkedin-ghostwriter-vs-ai-tool (hub), linkedin-ghostwriter-cost, taplio-alternatives-for-founders (+ /compare/ghostwriter, /compare/taplio)
Trust: ai-written-linkedin-posts-rules, post-about-customers-without-naming-them

Every competitor price was read on the provider's own page on 11 Dec 2026 (Taplio, AuthoredUp, Supergrow). Ghostwriter prices cite LigoSocial's index (checked 20 Nov 2026, disclosed as a competitor). Buyer stats: 6sense 2026 via SaaStr; Edelman-LinkedIn 2026; LinkedIn frequency guidance via Social Media Today; Buffer 2M-post study; LinkedIn AI reach limits via EMARKETER (22 May 2026). No customer, result, quote or name invented. Opinions marked "I think".

## Skill screen (all 52)
Applied to every post:
- seo-start-here: route chosen = new site with no Search Console data → strategy, research, cluster, brief, write, QA.
- seo-strategy-plan: money pages first (/pricing, /how-it-works, /compare/*) are linked from every post; pillars = getting customers, buying decision, trust; backlog in profile.md.
- seo-opportunity-research: query list from SERPs and PAA; skipped queries a /compare or /tools page already serves.
- topic-cluster-map: three clusters with hubs; spokes link up to the hub and across.
- keyword-cannibalization-check: hub vs founder-led-sales split by intent (how-to vs definition and sales motion); ghostwriter-cost (price) vs ghostwriter-vs-ai (decision) vs /compare/ghostwriter (product comparison); taplio-alternatives vs /compare/taplio linked, not competing.
- search-intent-match: each post's format matches its SERP (price table, comparison table, how-to steps, rules explainer).
- query-fan-out-coverage + ai-prompt-research: H2s are the sub-questions; "Questions people ask" covers the rest.
- seo-content-brief: brief per post = query, intent, outline, facts with sources, required links.
- seo-blog-writer: short answer first, each H2 answers itself in its first sentence, FAQ, sources.
- ai-citable-pages: answer block under the H1, dated numbers, standalone section openers.
- comparison-page-writer: Taplio alternatives table, every competitor linked to its own pricing page, "Pick X if" guidance that sends some readers to the competitor.
- eeat-trust-review: named author (Person, linked to sholajegede.com), Updated date, method and dates for prices, Selfra disclosed as "my product" every time.
- on-page-seo-review + title-meta-ctr: titles 38–59 chars with the query first; descriptions 137–155.
- internal-linking-plan: every post links /how-it-works and/or /pricing and 2–7 other posts; /tools linked where useful; Blog in header and footer.
- schema-markup: BlogPosting (Person author, publisher, dates, citation), BreadcrumbList, FAQPage; Blog + BreadcrumbList on /blog.
- image-seo: OG and Twitter images generated per post from the title (src/app/blog/[slug]/opengraph-image.tsx).
- xml-sitemap-check: posts added to /sitemap.xml with lastModified; /blog listed.
- ai-agent-readiness: posts listed in /llms.txt with descriptions.
- seo-content-qa: critical checks passed (intent, answer-first, product facts and prices, no invented competitor facts, every compared tool linked, schema matches content). No screenshots required by the briefs. Unknown slugs return the 404 page with noindex.
- avoid-ai-writing: banned-word scan clean; "real" inflation cut; invented hypothetical numbers removed; no em dashes; no "lands".
- page-to-social-posts + linkedin-for-ai-search: LinkedIn and X drafts for all 12 in socials/.

Used for setup, no page change needed: site-content-inventory (inventory.csv), technical-seo-audit (robots, canonicals, noindex on app paths already right), seo-change-monitor (monitor.csv rows added), cms-publishing-adapter (Markdown files are the CMS), ai-brand-facts (facts.md), seo-performance-audit (no data yet; first weekly run).

Not applicable now: ai-search-visibility, ai-traffic-analytics, dataforseo-ai-tracker, google-ai-overviews-audit, posthog-change-impact (need live data; weekly and monthly runs), backlink-profile-review, best-of-list-inclusion, reddit-quora-answers (monthly runs), chatgpt-business-profile, reviews-for-ai-answers (no customers or reviews yet), ai-shopping-visibility, ecommerce-seo-audit, local-ai-visibility, local-seo-audit, hreflang-international, landing-page-seo-audit, landing-page-writer, programmatic-seo-plan, parasite-seo-plan, site-migration-check, sponsored-placement-vetting, mcp-directory-publisher, youtube-for-ai-answers.

## Search Console and Bing (done 11 Dec, before deploy)
- sc-domain:selfra.ai verified with a TXT record added in Cloudflare; https://selfra.ai/sitemap.xml submitted (14 pages before the blog).
- selfra.ai imported into Bing from Search Console; sitemap submitted.
