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

## Live pages for the freelancer customer (11 Dec 2026)
- /for/video-editors, /for/photographers, /for/designers (problem, flow, pricing, FAQ)
- /pricing (Free vs Pro $12/mo, $120/yr), /request (file requests)
- /compare: Ferry vs WeTransfer, Smash, Dropbox Transfer, Filemail, AirDrop, PairDrop, Send Anywhere, LocalSend, SwissTransfer, Quick Share; and WeTransfer vs Smash, Dropbox Transfer, Filemail, SwissTransfer; Smash vs Filemail
- /blog: wetransfer-alternatives, wetransfer-free-limit, cancel-wetransfer-subscription, send-large-video-to-client, send-raw-photos-to-client, best-file-transfer-for-photographers, best-file-transfer-for-video-editors, password-protect-file-link, pairdrop-vs-snapdrop
- Paused and kept out of search: /students, /teams, /enterprise (noindex since 11 Dec). /agents and /developers stay indexed for the developer audience.

## Backlog (freelancer posts, in order; a query that already gets impressions jumps the queue)
Every competitor fact is checked live on the day, with the date in the post.
1. How to deliver wedding photos to a client (photographers; compare client-gallery tools like Pixieset and Pic-Time with a plain delivery link, honestly)
2. WeTransfer pricing explained (plans, limits, what changed for free users), the Voicy "X pricing" page
3. How to get large files from a client (file requests vs shared folders)
4. How to send 4K or ProRes footage to a client
5. Is WeTransfer safe for client files? (what it stores, for how long, who can open a link)
6. WeTransfer link expired: what to do and how to stop it happening
7. Google Drive vs WeTransfer for sending files to clients
8. Dropbox Transfer alternatives for freelancers
9. How to know when a client downloaded your file
10. Frame.io alternatives for sending cuts for review (only if Ferry's facts hold up next to review tools; otherwise skip)
11. Best file transfer for designers
12. Smash pricing explained; Filemail pricing explained
Free-tier traffic, after the list: PairDrop vs LocalSend, AirDrop for Linux, iPhone to Windows.

## New /for/ segments (propose to Shola, don't build): wedding photographers, real-estate photographers, podcast editors, 3D and motion designers. Each needs its own real problems, not a copy of /for/photographers.

## Rules
- Every claim about another tool is checked on its live site or docs on the day of writing, and the post says the date. Every claim about Ferry matches the code (src/lib/content.ts faqs, src/lib/compare.ts `ferry` object).
- The verdict comes first. Ferry is not the answer to every question; say when another tool is the better pick.
- Ferry goes in its own section near the end, with one line saying Shola builds it.
- Author is Shola Jegede (links to sholajegede.com). First person is fine, sparingly.
- Don't touch files Shola has uncommitted work in (check `git status` first). Only add new files or edit files that are clean.
