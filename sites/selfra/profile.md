# Selfra — SEO profile

## What the site is
Selfra (formerly opentopost) posts on LinkedIn for a founder every week, in their voice, from the work they already do: call transcripts, meeting notes, Google Drive, Notion and voice notes. Every claim is checked against its source, customers stay anonymous, and Results shows the leads, calls and deals each post brought.
Tagline: "Get customers from LinkedIn without writing a single post."
Price: first week free (no card), then Pro $49 a month, or $39 a month paid yearly. Team is waitlist only.
Canonical domain: https://selfra.ai (apex). admin.selfra.ai is noindex. DNS on Cloudflare since 11 Dec 2026.
Repo: `~/Downloads/selfra-ai` (github.com/sholajegede/selfra, private). Next.js 16 App Router (cacheComponents), Convex, Clerk, Vercel.
Selfra has no customers yet (Dec 2026). Never write a customer result, quote, stat or testimonial.

## Customer
Founders and CEOs of small companies that sell to other businesses (B2B, founder-led sales), plus consultants, fractional executives and agency owners. They want customers from LinkedIn and don't have time to write. They compare: a ghostwriter, an AI writing tool (Taplio, Supergrow, AuthoredUp...), or doing it themselves.

## What they search (research 11 Dec 2026, no keyword tool: SERPs, competitor blogs, People Also Ask)
- Buying decision: linkedin ghostwriter cost, linkedin ghostwriter vs ai, taplio alternatives, taplio pricing, best linkedin tool for founders
- Outcome: how founders get customers from linkedin, founder-led sales, linkedin lead generation for founders, track leads from linkedin posts
- Doing it: what to post on linkedin as a founder, how often to post on linkedin, turn sales calls into content, linkedin profile for founders
- Trust: is ai content allowed on linkedin, linkedin ai content reach, posting about customers without naming them
The SERPs for these are full of tool vendors' own blogs (Supergrow, ContentIn, Taplio, Postiv, LigoSocial, MagicPost). To beat them: first-hand sourcing, dated prices from primary pages, and the outcome angle (leads, calls, deals) none of them track.

## Conversion
Every post ends by pointing to /how-it-works and /pricing (first week free). Posts link to /compare/ghostwriter and /compare/taplio where they fit.

## Sections
- Marketing pages: /, /how-it-works, /pricing, /security, /tools (3 free tools), /compare/ghostwriter, /compare/taplio, /docs/agents. Copy and metadata in src/lib/site.ts.
- /blog/<slug>: Markdown in content/blog/*.md (front matter title, description, keyword, date, updated; ends with "## Questions people ask" and "## Sources"). Parser: src/lib/blog/markdown.ts. Loader: src/lib/blog/server.ts.

## Clusters (hub → spokes)
1. Getting customers from LinkedIn (hub: how-founders-get-customers-from-linkedin) → founder-led-sales-linkedin, what-to-post-on-linkedin-as-a-founder, turn-sales-calls-into-linkedin-posts, how-often-should-founders-post-on-linkedin, linkedin-profile-for-founders, track-leads-from-linkedin-posts
2. Buying decision (hub: linkedin-ghostwriter-vs-ai-tool) → linkedin-ghostwriter-cost, taplio-alternatives-for-founders, /compare/ghostwriter, /compare/taplio
3. Trust (spokes linked from both hubs): ai-written-linkedin-posts-rules, post-about-customers-without-naming-them

## Backlog (next posts, in order; a query that already gets impressions jumps the queue)
1. Taplio pricing explained (plans and AI credits, checked live)
2. Supergrow alternatives / Supergrow vs Taplio (only if Search Console shows the query)
3. LinkedIn post ideas from customer calls (examples by role and company type, no names)
4. How to write a LinkedIn post about a lost deal
5. LinkedIn newsletter vs posts for founders
6. How to get your first inbound lead from LinkedIn
7. LinkedIn content for consultants and fractional executives
8. How to repurpose a podcast or webinar into LinkedIn posts
9. LinkedIn analytics for founders: which numbers matter
10. Best time to post on LinkedIn for B2B (only with a dated primary source)

## Don't
- No invented customers, results, quotes, names, or numbers. Facts from facts.md or a linked source; the rest is "I think".
- Don't write about how Selfra is built. Write about the outcome the founder wants.
- Don't spin up a /blog post for a query that a /compare or /tools page already serves.
