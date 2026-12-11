# Steps every site's runs share

Each site's RUNBOOK.md says when to run these. Paths below are relative to that site's folder in `~/Downloads/seo-skills/sites/<site>/`.

## A. Share each new page (weekly, after a post, guide chapter or insight is written)
Skills: `page-to-social-posts`, then `linkedin-for-ai-search` for the LinkedIn version.
- Write `socials/YYYY-MM-DD-<slug>.md` with one LinkedIn post and one X post. Don't post anything. Shola posts them himself.
- Shola's voice for posts: read like a chat message to one person. Long sentences joined with commas, "and", "because"; few full stops; no punchy one-line fragments; no "It's not X. It's Y"; no hashtag walls. Lead with the problem and the outcome, not the tool or how it was built. Don't mention licences or "open source". Don't squeeze in every point. State as fact only what the page shows; anything else is "I think".
- Put the link in the first comment line for LinkedIn ("Link in the comments"), inline for X.
- No posts for pages that only changed titles or schema.

## B. AI visibility baseline and check
Skills: `ai-search-visibility`, `ai-brand-facts`.
- If `ai-baseline.md` doesn't exist, make it in the first run that can: run the site's prompts (listed in its RUNBOOK) in ChatGPT, Perplexity, Gemini, Copilot and Google (AI Overview or AI Mode) through Claude in Chrome. For each: cited or not, which URL, which brand is named, and any wrong fact about the site or Shola, quoted in under 15 words. Also record Bing Webmaster Tools → AI Performance for the site.
- After that, weekly runs re-run the prompts and add a dated section to `ai-baseline.md` only when something changed.
- Wrong facts go to `facts.md` (section D) with where they likely came from.

## C. Off-site (monthly)
Skills: `best-of-list-inclusion`, `reddit-quora-answers`, `backlink-profile-review`.
- Backlinks: read Bing Webmaster Tools → Backlinks for the site. Note new and lost referring domains.
- Find one list or resource page and two Reddit or Quora threads where the site honestly answers the question. Draft the pitch and the answers in `outreach/YYYY-MM.md`. Each answer helps first and mentions the site once, with Shola's affiliation stated. Never send or post anything; Shola does.

## D. Brand facts (monthly)
Skill: `ai-brand-facts`.
- Keep `facts.md`: the canonical one-line description, founder, founding date, URL, the profiles that are really the same entity (sameAs), and the facts AI answers should repeat. Check the site's Organization or Person JSON-LD matches it; fix the markup if not.
- If the site or Shola has no Wikidata item, draft the item's statements in `facts.md` under "Wikidata draft" for Shola to create. Don't create it.

## E. Measure (weekly snapshot, monthly report)
Skills: `seo-change-monitor`, `ai-traffic-analytics`.
- After any change, record the changed URLs in `monitor.csv`: date, URL, status code, canonical, title, what changed, commit message. Next run, check each listed URL still returns 200 with the same canonical and title, and flag any regression in the log.
- Monthly: read referrers in the site's analytics through Claude in Chrome (Vercel Analytics for every site here) for chatgpt.com, perplexity.ai, copilot.microsoft.com, gemini.google.com, claude.ai and bing.com, and Search Console clicks. Write one line per source in the monthly audit. Tie each change in `monitor.csv` from the month before to what moved, or say nothing moved.

## F. Bing
Every site here is in Bing Webmaster Tools (signed in as Shola). Weekly: read Search Performance and AI Performance next to Google's numbers. Monthly: check Sitemaps for errors and Recommendations for anything new.
- `https://www.bing.com/webmasters/searchperf?siteUrl=<site>/`
- `https://www.bing.com/webmasters/aiperformance?siteUrl=<site>/`
