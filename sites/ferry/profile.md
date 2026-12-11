# Ferry — SEO profile

## What the site is
Ferry sends files, folders and text between devices in the browser: encrypted on the sending device, sent directly, no account, no size cap. Optional accounts add held files.
Canonical domain: https://useferry.dev (apex). Since 11 Dec 2026, www.useferry.dev and ferry.sholajegede.com 308 to it, app.ferry.sholajegede.com 308s to app.useferry.dev, and a Search Console Change of Address from ferry.sholajegede.com to useferry.dev is running.

Product direction (docs/restructure.md in the repo, Dec 2026): one customer, freelancers who deliver big files to clients (video editors, photographers, designers). Free = direct send. Paid = one Pro plan for client delivery. Read docs/restructure.md before every run; it overrides anything here that disagrees.

Repo: `~/Downloads/ferry` (github.com/sholajegede/ferry). Next.js App Router + Convex. Shola deploys with the Vercel CLI himself.

## Audiences
1. Main: freelancers who deliver big files to clients and already pay for WeTransfer, Smash, Filemail or Dropbox Transfer. They search alternatives, limits, prices, cancelling, and "send a large video to a client".
2. Free-tier traffic: people moving a file right now (phone to laptop, iPhone to Windows, Snapdrop/PairDrop users). Useful for links and brand, not the paid plan.
3. Developers and AI agents (/developers, /docs). Not an SEO focus.

## Conversion
Every SEO page ends with the send button ("Send a file now, free") and one Pro line, as docs/restructure.md section 9 describes.

## Sections
- /compare/<slug>: Ferry vs one tool (src/lib/compare.ts). 9 pages. "Checked" date in compare.ts.
- /blog/<slug>: Markdown in content/blog/*.md (title, description, date, updated). Own sitemap at /blog/sitemap.xml, listed in robots.txt. This is the growth section.
- /docs: developer docs (content/docs). Not an SEO focus.

## Blog post types (usevoicy pattern)
1. Competitor vs competitor ("PairDrop vs LocalSend") — answers a question people already search, Ferry in its own section at the end.
2. How-to for one pair of devices ("send files from iPhone to Windows without iTunes").
3. Alternatives after a change ("Snapdrop alternatives after LimeWire", "WeTransfer free limit").
4. Problem posts ("AirDrop not working", "file too large to email").

## Backlog
The page list is section 9 of `~/Downloads/ferry/docs/restructure.md`. The Ferry build chat makes the /for/ pages, the a-vs-b /compare pages and batch 1 of the posts as part of the restructure. A weekly run writes only /blog posts from that list that don't exist yet in content/blog, in the list's order. After that list is done: PairDrop vs LocalSend, AirDrop for Linux, iPhone to Windows (free-tier traffic).

## Rules
- Every claim about another tool is checked on its live site or docs on the day of writing, and the post says the date. Every claim about Ferry matches the code (src/lib/content.ts faqs, src/lib/compare.ts `ferry` object).
- The verdict comes first. Ferry is not the answer to every question; say when another tool is the better pick.
- Ferry goes in its own section near the end, with one line saying Shola builds it.
- Author is Shola Jegede (links to sholajegede.com). First person is fine, sparingly.
- Don't touch files Shola has uncommitted work in (check `git status` first). Only add new files or edit files that are clean.
