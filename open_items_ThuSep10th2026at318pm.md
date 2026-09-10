# nascentidea.com — Mike's notes are on the page

Thu Sep 10th 2026, 3:15pm PT. Both decisions are closed and applied. Mike's new copy is live in **How it Works**. Reload the browser tab — everything below is a thing to look at on the page, not to read here.

---

## What to look at, in order

**1. How it Works, new opening.** Mike's three paragraphs sit directly under the h2, above the PMF diagram. Verbatim except one fix: *"they try to techniques"* → *"they try to **apply** techniques."*

the PMF diagram - delete it

**2. The `1M startups/year fail` link.** Anchored on *"The most common reason that a startup fails is due to lack of customers"* → [Ep024, don't jump and assemble a plane](https://www.nascentstartups.com/p/024-no-dont-jump-and-assemble-a-plane). That is the episode with the million-startups-a-$0-exit segment at 07:12.

**3. Two episode links in the People in Pain™ paragraph.**
- *"anyone who's ever been a customer of anything ever, started as a Person in Pain"* → [Ep031, every product is a pain relief](https://www.nascentstartups.com/p/031-yes-every-product-is-a-pain-relief)
- *"search for People in Pain™"* → [Ep022, yes, search for People in Pain](https://www.nascentstartups.com/p/022-yes-search-for-people-in-pain)

Quantifying the Pain in dollars is not linked here because the intro paragraph already links that claim to [0323](https://www.nascentstartups.com/p/0323-yes-you-can-convert-customer). Three links in one paragraph reads like a footnote pile.

**4. About Mike, paragraph 2 — the one thing worth deciding on the page.** Mike's new opening says the same thing this paragraph says: same distinction, same shoehorn point, same conclusion. It is now stated twice, about 600px apart. There is a `<!-- CC: -->` comment on it in [index.html:196](index.html#L196) — delete the `<p>` if Mike agrees. Costs nothing but 89 words.

---

## h1 or h2 for `Nascent vs. Conventional Entrepreneurship`?

h2, and it already is. The hero headline *"Don't waste another year on a startup idea"* is the h1, and a page gets one. Visual size is a CSS question, not a tag question — if it should read bigger, that is a one-line change to `style.css`.

## Length

No ceiling — dropped that framing. Where it stands: the page was 1,040 words of visible prose, Mike's new copy added 110, so it is ~1,150 now. Cutting About paragraph 2 puts it back at ~1,060. The Lean Launchpad story is the only other block over 100 words, and Mike ruled keep.


## Verified against the spec

- "Free" and "20-min" / "20-minute" gone site-wide
- Both CTAs read **Learn more →**, both point at `cal.com/nascent/founder`
- CTA framing line: *"I'm not sure Nascent can help you. Our first call is an hour — and by the end of it, we'll both know."*
- "customer discovery interviews" throughout
- Podcast and Newsletter moved directly below How it Works
- FAQ down to 1.1, 1.2, 3.1 — `$500,000 of runway` bullet intact
- GA4 and Cloudflare tags untouched

## Not done, on purpose

- Airplane framing — deferred to Ep034/035
- Repeatability claim — unresolved: intro sentence or About Mike, and Mike had not decided
- **The Cal.com event "Founder intake - Zoom" is still marked Hidden.** Both Learn more buttons point at it. Booking is broken until Mike unhides it.

---

## Clutter

<!-- closed ThuSep10th2026at317pm -->
# Mike's notes

h1(?): Nascent vs. Conventional Entrepreneurship

Startups with customers face different challenges than startups with **no customers**. But conventional entrepreneurship strategies blur this crucial distinction. Moreover, conventional approaches detail the startup lifecycle, everything from idea to exit. So founders often struggle because they try to techniques for startups with customers to startups with no customers. 

Nascent is the only startup strategy specifically for founders of startups with no customers.
In contrast to the conventional lifecycle approach, Nascent has a prioritized approach. The most common reason that a startup fails is due to lack of customers, so a founder's top priority is to get a signal about their startup's potential to get customers. Everything else -- product, team, legal, etc. -- is a distraction. <!-- link to episode XX about 1M startups/year fail -->


## DECISION 1 of 2 — keep or cut the People in Pain™ paragraph?

Keep it. It is the only sentence on the page that says what Nascent actually does.

Where it sits: end of **How it Works**, right after "Conventional entrepreneurship gets the logic backwards." ([index.html:118](index.html#L118))

> So how can we identify a bad idea that won't meaningfully get customers? We believe that anyone who's ever been a customer of anything ever, started as a Person in Pain. To evaluate a startup idea, Nascent shows founders how to search for People in Pain™ and to quantify the Pain in dollars ($).

keep this + link to episodes





---

## DECISION 2 of 2 — keep or cut the workshop credential sentence?

Keep it. With Pricing, The engagement and fifteen FAQs gone, it is the only proof of scale left.

Where it sits: third paragraph of **About Mike**, folded in from the deleted FAQ 2.5. ([index.html:199](index.html#L199))

> Over the last 20 years, Mike has mentored hundreds of founders, co-created ten startups and worked in three corporate innovation labs, specializing in new product development. **In 2025 he taught Nascent to 150 founders across 20 workshops at Georgia Tech, Emory, the Technion and innovation hubs.** Mike earned an MBA from UC Berkeley Haas School of Business and an MS Electrical Engineering from Carnegie Mellon University.

Costs 24 words. Named institutions do the work the deleted pricing section used to do.

Mike:
i don't understand. i think you're proposing a move. if so, that's ok w me. 


---

## Length — 1,040 words, not 1,200

The 1,200 figure counted the two OPEN ITEM comments and the `<head>`. Visible prose:

- hero 89
- how it works 211
- podcast 4
- newsletter 12
- FAQ 177
- about 343
- testimonials 119
- CTA 85

140 words over the 900 ceiling, 
<!-- huh? there's no ceiling. we're just tyring to simplify. -->

and About is where it sits. The Lean Launchpad story is ~200 of that 343 — cutting it lands the page at 840. Mike ruled "keep both blocks" in the scope doc, so it stays unless Mike says otherwise. No action needed; noting it because the handoff flagged the number.

i need to see this on the page -- i don't get it here. 

