# devrel.studio — SEO profile

## What the site is
DevRel Studio: the system of record for developer relations (log articles, talks, videos, packages; live client dashboards; AgentRel), plus a public DevRel job board, a /hire directory, /@handle portfolios and a blog.
Repo: `~/Downloads/devrel_studio` (Next.js 16 + Convex). Shola runs the Kinde client dashboard on kinde.devrel.studio, so it must keep working.

## Canonical host
The code uses https://devrel.studio (NEXT_PUBLIC_ROOT_DOMAIN) for canonicals and the sitemap. On 11 Dec 2026 Vercel redirected the apex to www.devrel.studio, so every canonical pointed at a redirect. The fix is in Vercel: apex primary, www → apex.

## Audiences
1. Developer advocates and DevRel engineers looking for jobs, salaries and career answers (largest search demand; served by /jobs and the blog).
2. DevRel leads and founders who need to prove DevRel work to their company or clients (the paid product: /pricing, /demo).
3. Companies hiring DevRel (/hire).

## Growth sections
- /jobs: about 200 job pages with JobPosting schema, plus /jobs/companies/<slug> (72), /jobs/roles/<family> (9), /jobs/remote, /jobs/salaries, /jobs/visa-sponsorship, /jobs/contract. Built from Convex data; pages appear and expire on their own.
- /blog: Markdown files in `content/blog/<slug>.md` (since 11 Dec 2026; the old Convex drafting engine and the admin blog page were removed). Front matter: title, description, keyword, date, updated. Optional closing sections "## Questions people ask" (### question + answer → FAQ schema) and "## Sources" (- [title](url)). A date in the future keeps a post hidden. Format is documented at the top of `lib/blog/server.ts`.
  The weekly SEO run writes one post with the Romeo skills. Shola reviews it in the repo and publishes it by committing.

## Blog backlog
Pick by search demand first (Search Console queries, then the list). Each post must use devrel.studio's own job data where it fits (live /jobs, /jobs/salaries, /jobs/companies pages): that data is what other DevRel blogs don't have.
- What a developer advocate does in a normal week
- How to write a DevRel report a CFO will read
- What to put in a DevRel portfolio
- How to move from software engineer to developer advocate
- How to get your first developer advocate job
- Developer success engineer vs developer advocate
- How to track content performance across dev.to, freeCodeCamp and your own blog
- What a DevRel contract should include
- How to price freelance developer advocacy
- How to report DevRel work to several clients at once
- How to write a CV for a developer relations role
- What questions to ask in a DevRel interview
- Remote DevRel jobs: what "remote" means in a listing
- How to find contract DevRel work
- How to choose DevRel metrics for an early-stage startup
- What AgentRel is and how to measure it
Already published (don't repeat): how to measure developer relations, developer advocate job red flags, developer advocate salary 2026, DevRel job types.

## Rules
- Posts are written in Shola's house style and checked like Ferry's: every claim sourced or taken from devrel.studio's own data, with the date checked.
- Client subdomains (<client>.devrel.studio) stay noindex.
- Never change anything that could break kinde.devrel.studio.
- Prices in USD only.
