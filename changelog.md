# nascentidea.com Changelog

Last archived: 2026-07-17

## No WIP. Simplification shipped and pushed (`0507ad8`); one Posty card carries the only follow-on.

---

## [4:27 PM] PT Thu Sep 10th 2026

### WIP: none — Sept 2026 simplification is done and live

**Challenge:** finish the site simplification started in session `nascentidea-com-98`, close the two `OPEN ITEM` rulings left in `index.html`, and get everything pushed. The page was 3,797 words and predated both the podcast and the newsletter.

**Current state:** **done and pushed.** `main` and `origin/main` in sync at `0507ad8`. Final page is **807 words**. Mike ruled on both open items (keep the People in Pain™ paragraph, keep the 2025 workshop credential), then rewrote the How it Works opening himself and kept cutting — the PMF diagram, its h3, all three PMF-rebuttal paragraphs, the duplicated About Mike paragraph, several FAQ bullets and the About h3. CC cut what Mike approved, added five verified episode links, and caught two things at the pre-push check.

Section word counts at close: hero 76, how it works 171, podcast 4, newsletter 12, FAQ 114, about 250, testimonials 115, CTA 36.

**Two catches worth remembering:**
1. **Both head descriptions were stale.** `meta description` still said "Book a call with Mike Vladimer" — the phrase removed everywhere else — and `og:description` still carried "decide quickly whether reaching product-market fit is possible or doubtful," the exact framing the airplane episode is meant to retire. Invisible on the page, but it is what Google and LinkedIn show. Rewritten from Mike's new positioning sentence. **Lesson: head metadata is copy too, and a copy pass that skips `<head>` publishes the old positioning.**
2. **`youtube.com/@NascentStartups` was a hard 404** and was live on the pushed site. Correct handle is `@Nascentidea`. Fixed in both places (podcast button, footer).

**Correction to the 3:00pm entry below:** CC recorded the Cal.com "Founder intake - Zoom" event as blocking because it is marked Hidden. It is not. `cal.com/nascent/founder` returns 200; Hidden only suppresses an event from the profile listing, and the direct link still books. Both Learn more buttons use the direct link. Hidden still affects FAQ 3.1, which points investors at `cal.com/nascent` (the profile page) — unverified in a browser, and a 200 proves the URL resolves, not that slots render.

**Five episode links added, all verified 200:**
- "most common reason that a startup fails is due to lack of customers" → Ep024 `024-no-dont-jump-and-assemble-a-plane`
- "anyone who's ever been a customer... started as a person in pain" → Ep031 `031-yes-every-product-is-a-pain-relief`
- "search for People in Pain™" → Ep022 `022-yes-search-for-people-in-pain`
- "navigate decisions with minimal data" (About Mike) → Ep023 `023-no-dont-mimic-successful-founders`
- "quantify customer discovery interviews in dollars" (intro, pre-existing) → `0323-yes-you-can-convert-customer`

**PMF is no longer load-bearing.** With the How it Works rebuttal gone, the acronym survives only in two FAQ bullets, the first of which spells it out.

**Process note:** Mike abandoned the markdown collaboration surface partway through — *"this is just overwhelming"* — and edited `index.html` directly for the rest of the session. CC switched to `<!-- CC: -->` comments in the HTML and terminal replies. That worked much better for a single-file deliverable Mike can see rendered. The `/iterate` round produced `open_items_*.md` at 2:56pm, 3:15pm and 3:18pm; all three are stale.

**Next steps:** nothing open on the site. Two deferred items stay deferred — the airplane-takeoff framing (waits on Ep034/035 and the ERNY episode) and where the repeatability claim goes. **Posty #404** carries the one new idea: showing real podcast and newsletter content instead of embeds. It is icebox with the research already done — feed URLs, the CORS finding, and the one open question (manual refresh vs. GitHub Action cron). Also worth one browser check sometime: whether `cal.com/nascent` shows anything bookable to an investor while the founder event is Hidden.

**Key files:** `index.html`, `changelog.md`, Posty #404. The `HANDOFF_site_simplification_*.md` and `site_simplification_scope_*.md` files are now history, not instructions.

---

## [3:45 PM] PT Thu Sep 10th 2026

### Simplification shipped and pushed — superseded by the 4:27pm wrap

Sept 10th 2026, 3:45pm PT. Session `nascentidea-com-98` finished the Sept 2026 simplification and **pushed 10 commits** (`5722277..779258f`). `main` and `origin/main` are in sync. Both analytics tags now have a live page to report on for the first time.

**Final page: 878 words**, down from 3,797 — inside the handoff's 700-900 target. By section: hero 76, how it works 171, podcast 4, newsletter 12, FAQ 177, about 258, testimonials 115, CTA 36.

**Both open items closed by Mike, then the section went further.** Mike ruled keep on the People in Pain™ paragraph ("keep this + link to episodes") and keep on the 2025 workshop credential. He then rewrote the opening of How it Works himself, in his own words, and deleted the PMF diagram, its h3 and the "assumes PMF is achievable" paragraph. CC cut the two remaining PMF-rebuttal paragraphs on his go-ahead, so the section is now h2 → three paragraphs → method statement. Mike also deleted the About Mike paragraph that had become a near-verbatim restatement of his new opening.

**Four episode links added, all verified 200:**
- "most common reason that a startup fails is due to lack of customers" → Ep024 (`024-no-dont-jump-and-assemble-a-plane`)
- "anyone who's ever been a customer... started as a person in pain" → Ep031 (`031-yes-every-product-is-a-pain-relief`)
- "search for People in Pain™" → Ep022 (`022-yes-search-for-people-in-pain`)
- "quantify customer discovery interviews in dollars" (intro, pre-existing) → `0323-yes-you-can-convert-customer`

**Caught at the pre-push check:** both head descriptions were stale. `meta description` still said "Book a call with Mike Vladimer" — the phrase removed everywhere else — and `og:description` still carried "decide quickly whether reaching product-market fit is possible or doubtful," the exact framing the airplane episode is meant to retire. Pushing would have published that to every Google result and link preview. Both rewritten from Mike's new positioning sentence.

**Correction to the 3:00pm entry below:** CC had recorded the Cal.com "Founder intake - Zoom" event as blocking, on the theory that Hidden breaks booking. It does not. `cal.com/nascent/founder` returns 200 and Cal.com's Hidden setting only suppresses an event from the profile listing; the direct link still books, and both Learn more buttons use the direct link. What Hidden does affect is FAQ 3.1, which points investors at `cal.com/nascent` — the profile page, where a hidden event will not be listed. Unverified in a browser; a 200 proves the URL resolves, not that slots render.

**PMF is no longer load-bearing.** With the How it Works rebuttal gone, the acronym survives only in two FAQ bullets, the first of which spells it out.

Still deferred, both in Posty: the airplane-takeoff framing (waits for Ep034/035 + the ERNY episode) and whether the repeatability claim belongs in the intro sentence or in About Mike.

Backups: git tag `pre-simplify-ThuSep10th2026` and `archive/pre_simplify_ThuSep10th2026/`.

Session scratch now stale, safe to ignore: `open_items_ThuSep10th2026at256pm.md`, `...at315pm.md`, `...at318pm.md`. Mike moved off the markdown surface partway through and edited `index.html` directly.

## No other WIP.

---

## [~3:00 PM] PT Thu Sep 10th 2026

### Simplification built, awaiting Mike's ruling — superseded by the 3:45pm push

Sept 10th 2026, 3:00pm PT. The build is **done**. Session `nascentidea-com-98` cut `index.html` from 3,797 words to ~1,200, working from `HANDOFF_site_simplification_ThuSep10th2026at245pm.md`. Four commits now sit ahead of origin (`609636b`, `1e0adf3`, `dae3186`, `b8cf69c`) — **Mike pushes everything together when he is ready.** Neither analytics tag reports data until that push.

**Landed:** all cuts per spec (Pre-PMF diagram, Inputs/Deliverables flow, engagement, timeline, process flowchart, every pricing figure, 15 of 18 FAQ items). Podcast and Newsletter moved directly below How it Works. CTA is now **Learn more** everywhere including nav; every "Free" and "20-min" gone, meta tags included. New fit-call framing line in `#schedule`, benchmarked against paretogroup.io/how — the Cal.com event behind the link has always been 60 minutes. One new CSS rule, `.schedule-framing` in `style.css`.

**Two items open for Mike**, both flagged as `OPEN ITEM` HTML comments at the spot they sit in `index.html`:
1. The People in Pain™ / quantify-in-dollars paragraph — kept, reworded to drop the leading "Thus". Only sentence on the page that states the method.
2. The 2025 workshop credential (150 founders, 20 workshops) folded into About Mike from the deleted FAQ 2.5. Now the only proof point of scale left on the page.

**Known gap:** ~1,200 words against the spec's 700-900. About Mike (~330 words, spec said keep verbatim) and the three FAQ items (~180) drive the overage. Getting under 900 means cutting something the handoff said to keep — Mike's call, not taken unilaterally.

Deferred by Mike, both filed in Posty: the airplane-takeoff framing (waits for Ep034/035 + the ERNY episode) and whether the repeatability claim belongs in the intro sentence or in About Mike.

Backups before any of this: git tag `pre-simplify-ThuSep10th2026` and `archive/pre_simplify_ThuSep10th2026/`.


---

## [~1:47 PM] PT Thu Sep 10th 2026

### Analytics installed — closes the Jul 17th TODO

Both tags are in `index.html`, committed, not yet pushed. The funnel Mike wanted (page views → CTA clicks → booked meetings) is now instrumented for #1 and #2; #3 was always visible in Cal.com.

- **#1 page views** — Cloudflare Web Analytics, token `8756c084dbc84a7eaa70d69059ab627f`, last line before `</body>`. Mike created the property himself at 1:18pm.
- **#2 CTA clicks** — GA4 `G-RRVDK0C4VB`, stream `NascentIdea_GA4_Stream`, in `<head>`. Enhanced Measurement auto-tracks the Cal.com link as an outbound click; no custom event code needed. Mike created the property at 1:43pm.
- **Correction to the Jul 17th note:** Cloudflare Web Analytics does *not* require moving DNS off Namecheap — it is a JS beacon that works on any site. So the Cloudflare migration bought nothing here and was deferred a few months. Cloudflare also has no event model at all, so it cannot see CTA clicks; GA4 is the only one that answers #2.
- Still open: the cookie/consent notice. GA4 sets cookies, Cloudflare does not. Not a blocker for the push.
- Caveats worth remembering when reading the numbers: GA4 is heavily ad-blocked, so CTA clicks will be a floor rather than a count, and GA4 suppresses low-traffic rows.

### Live defect found: the CTA under-describes the offer by two thirds

The button read "Book a Free 20-min Call" and linked to `cal.com/nascent/founder` — which in Cal.com is "Founder intake - Zoom," **60 minutes**, and marked **Hidden**. The cut FAQ said the same wrong thing ("The calendar defaults to 20-minute meetings"). The hour-long fit call already existed; the site just described it as twenty minutes. Mike's fix, in progress: button becomes "Learn more," all "free 20-min" language removed, framing benchmarked against Pareto Group's *"We are not sure if we can help you. Our first call is an hour - and within that time, we will both know."*

### Pareto Group captured as a benchmark

`pareto_group_website_copy_ThuSep10th2026at216pm.md` (full verbatim site copy, five pages, under 500 words, no pricing anywhere) and `benchmark_pareto_group_ThuSep10th2026at213pm.md` (why it matters). Found by transcribing a six-month-old voice memo — see `Meetings/Ben_Jacobs/`.

---


## [~2:30 PM] PT Thu Jul 16th 2026

### Namecheap domain portfolio scoped — decision: null project

**Context:** Mike owns ~22 Namecheap domains (bmccontrarian.com, chiefpivotofficer.com, contrarianfounder.com, dollarsofpain.com, ernyvalue.com, quantifypain.com, etc.), bought ~a year ago (~$170), auto-renewed a couple weeks ago. Auto-renew now OFF — they lapse over the next year. Source: `~/Downloads/Domain List_july 16th 2026.pdf`.

**Decision: do nothing.** Scoped and closed as a null project:

- Redirecting all 21 unused domains to nascentidea.com rejected — near-zero traffic × domains dying within a year = zero ROI, not worth even 20 min.
- One-page GitHub Pages microsites / Google Doc rejected — zero-authority exact-match domains don't rank (Google devalued EMDs ~2012; thin microsite networks = doorway-page spam risk). Invisible to AEO too (LLMs retrieve from linked, crawled content).
- If SEO/AEO on coined terms (ERNY, QPG, disideation) is ever wanted, the play is content on nascentidea.com or Substack (where authority exists), not domains. Out of scope here.
- Domains lapse naturally on their expiration dates; $170 written off.
- Mike confirmed nascentstartups.com email + auto-renew settings are under control (not CC's concern).

---
