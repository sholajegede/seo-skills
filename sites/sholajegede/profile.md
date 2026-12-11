# sholajegede.com — SEO profile

## What the site is for
Shola Jegede's personal site. One job: when a hiring manager, devtools founder or AI infra team searches for him, his packages or agent identity, they find proof of his work and a way to reach him.

Two codebases share the domain:
- Portfolio: `~/Downloads/sholajegede-portfolio` (github.com/sholajegede/portfolio). TanStack Start + Convex on Vercel. Pages: /, /work, /work/jev-gatehouse, /writing, /speaking, /packages, /packages/<name>, /demos, /videos, /hire, /ask, /blog, /blog/<slug> (Notion), /contact.
- Agent identity hub: `~/Downloads/agent-identity/apps/guide` (github.com/sholajegede/agent-identity). Next.js + Fumadocs, basePath /agent-identity, served through a Vercel rewrite in the portfolio's vercel.json. Pages: /agent-identity, /agent-identity/guide, /agent-identity/guide/<n> (MDX in content/guide), /agent-identity/research. Own sitemap at /agent-identity/sitemap.xml.
- Never touch `~/Downloads/agent-identity-studio` (local only).
- /demos/* are separate Vercel apps behind rewrites. Leave them alone.
- ferry.sholajegede.com shares the Search Console property (sc-domain) but has its own profile.

## Audiences
1. Hiring managers and DevRel leads at devtools and AI infra companies searching his name.
2. Developers searching a package he wrote (convex-github, mcp-starter-kit, convex-livekit, kinde-testkit...).
3. Developers searching how to give AI agents identity and access. This is the growth audience for Dec 2026 – Feb 2027.

## Conversion
/hire, /contact (Resend form), /ask (chat), and the research interview on /agent-identity/research.

## Growth section
/agent-identity/guide chapters. The guide plans ten chapters; one is live. Each new chapter is the main new-page work. Second: /packages/<name> pages (titles and descriptions only; content comes from npm).

## Rules
- Copy about Shola is first person, no AI fluff. He edits the landing page in a separate chat: don't change homepage copy, /work, /hire or bios. Titles and meta descriptions on package pages and guide chapters are in scope.
- Don't present Kinde behaviour as a Kinde problem when Kinde's docs cover it.
- No "(mine)" ownership notes, no view counts as metrics, no invented names in examples.
- Guide content must match the code in the agent-identity repo; claims are checked against it.

## Competitors for agent identity queries
keycard.ai, Auth0 for AI Agents, WorkOS, Stytch, Descope, Okta (Cross App Access), Aembit, Astrix, Microsoft Entra Agent ID, the OpenID Foundation AIIM papers.
