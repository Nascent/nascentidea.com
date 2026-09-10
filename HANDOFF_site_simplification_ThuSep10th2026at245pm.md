# HANDOFF — nascentidea.com simplification

Thu Sep 10th 2026, 2:45pm PT. Written by the `ns-nascent` session for whoever picks this up in VS Code. Assume zero shared history: everything needed is here.

**Job:** cut `index.html` from 3,797 words to roughly 700–900 and rework the CTA. Copy has not been touched yet — the file is still the full live version plus two analytics tags.

**Do not push.** Two commits are already ahead of origin. Mike pushes everything together when he's ready.

---

## Backups — already in place, nothing to create

- git tag `pre-simplify-ThuSep10th2026`
- `archive/pre_simplify_ThuSep10th2026/` — original `index.html`, `style.css`, and `site_copy_full_ThuSep10th2026at115pm.md` (every word of the old page in plain text, for restoring anything cut)

---

## Build spec

Reuse the existing CSS classes in `style.css`. No new framework, no redesign — this is a subtraction job.

### Nav
Trim to: How it Works · Podcast · Newsletter · FAQ · About · CTA button.

### Hero
Keep the headline as is. CTA button relabeled — see **CTA** below.

### "Hi, I'm Mike" intro
Keep. Replace the positioning sentence. Old:

> That's why I created **Nascent** 🪺: the [first repeatable methodology](#faq-2) to reveal startup ideas worth pursuing.

New:

> That's why I created **Nascent** 🪺: the first way to [quantify customer discovery interviews in dollars](https://www.nascentstartups.com/p/0323-yes-you-can-convert-customer). You can't prove a startup idea is good — but you can quickly **recognize and avoid bad ideas**.

### How it Works — the section that changes most

**Keep:**
- h2 `Nascent vs. Conventional Entrepreneurship`
- h3 `Conventional entrepreneurship divides startups by product-market fit (PMF)`
- the diagram under it (All Startups → Post-PMF / Pre-PMF with founder's goals)
- the three argument paragraphs under that diagram ("This conventional approach assumes PMF is achievable…", "Many 'experts' promise…", "Conventional entrepreneurship gets the logic backwards…")

**Cut:**
- h3 `Nascent proposes a new goal for founders at Pre-PMF:` and its diagram
- the Inputs → Nascent methodology → Deliverables flow diagram
- h3 `The engagement`, its intro paragraph, its five bullets, and the Zoom/Slack line
- h3 `What does the timeline look like?` and everything under it
- h3 `The Nascent process` and its flowchart
- h3 `Pricing` and all six paragraphs — every dollar figure ($20,000, $5,000 travel, $5,000 interview budget), the early-decision credit and "Mike only supports a few clients"

**One thing left open.** Three paragraphs sat under the cut Pre-PMF heading. The third is the only sentence anywhere on the page that states the method:

> So how can we identify a bad idea that won't meaningfully get customers? We believe that anyone who's ever been a customer of anything ever, started as a person in pain. Thus to evaluate a startup idea, Nascent shows founders how to search for People in Pain™ and to quantify the Pain in dollars ($).

Mike never ruled on it. Recommendation: keep that one (reworded to drop "Thus"), cut the other two, since they carry the "decide quickly whether PMF is possible or doubtful" framing Mike wants to replace later. Show him rendered and let him call it.

### Podcast, then Newsletter
Move both **up**, directly below How it Works. They are currently near the bottom. This is the point of the whole exercise — the site was built before either existed.

### Testimonials
Keep both (Doug Ambort, Ellen Classen). "ok to keep for now."

### FAQ
Three items only: **1.1** (When should you work with Mike?), **1.2** (When should you NOT work with Mike?), **3.1** (Can investors refer a portfolio company?). Delete the other fifteen.

Keep the `$500,000 of runway` bullet inside 1.1 — Mike ruled "keep."

### About Mike
Keep both blocks including the Lean Launchpad story. Optional, never ruled on: fold the credential line from the deleted FAQ 2.5 into the third paragraph — *"In 2025 he taught Nascent to 150 founders across 20 workshops at Georgia Tech, Emory, the Technion and innovation hubs."*

### CTA — the other real change
Mike's note, verbatim: *"Learn more = CTA = We'll talk and within an hour you'll know if Nascent"* and *"remove 'free 20min' throughout. simplify."*

- Button label becomes **Learn more**. Not "Book a Free 20-min Call."
- Link is unchanged: `https://cal.com/nascent/founder?ref=nascentidea.com`
- Remove every "20-min" / "20-minute" / "Free" on the page.
- The framing line is benchmarked against Pareto Group's, which Mike wants to steal from: *"We are not sure if we can help you. Our first call is an hour - and within that time, we will both know."* Full site copy at `pareto_group_website_copy_ThuSep10th2026at216pm.md`; why it matters at `benchmark_pareto_group_ThuSep10th2026at213pm.md`. **Read both before writing the CTA copy.**

Worth knowing: the Cal.com event behind that link is "Founder intake - Zoom," **60 minutes**, currently marked **Hidden**. The site has been promising 20 minutes and booking an hour. The hour-long fit call already exists.

### Wording, site-wide
Every instance of "discovery interviews" becomes **"customer discovery interviews."** Mike: *"just say 'customer discovery interviews' throughout."*

---

## Do not touch

Two analytics tags are installed and working. Leave them exactly where they are.

- GA4 `G-RRVDK0C4VB` — in `<head>`, right after the viewport meta
- Cloudflare Web Analytics, token `8756c084dbc84a7eaa70d69059ab627f` — last line before `</body>`

Neither reports data until the site is pushed. That is expected.

---

## Deferred — not this round

- **The airplane framing.** Mike wants to replace "decide quickly whether PMF is possible or doubtful" (static, one-time) with a dynamic can-this-plane-take-off framing: 2mph → 3mph → 4mph never flies; 2mph → 5mph → 12mph might. He wants this to be a podcast first — Ep034/035 are in progress, an ERNY episode after — then come back to the site. Do not put it on the page now.
- **Repeatability.** Mike is happy to claim it if it links to `https://www.nascentstartups.com/p/030-yes-founders-trick-themselves`. Open question is whether it belongs in the intro sentence (two claims at once) or in About Mike next to the workshop credential. Unresolved — ask before adding.

---

## Full decision history

`site_simplification_scope_ThuSep10th2026at157pm.md` — Mike's working copy, with his answers inline. Everything above the `# clutter` line is current; below it is settled or deferred.
