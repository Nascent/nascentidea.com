# Benchmark: Pareto Group — the negotiation firm Ben Jacobs referenced

Thu Sep 10th 2026, 2:13pm PT. Found. **paretogroup.io**

---

## The line Mike wanted

> **"Our first call is an hour - and within that time, we both will know."**

Source: https://www.paretogroup.io/how — verbatim, hyphen and all, fetched Sep 10th 2026.

The two sentences that sit immediately around it on the same page do as much work as the line itself:

> "We only work with CEOs who have been introduced to us by VC's or other Athletes."

> "We are not sure if we can help you."

---

## How it was found

Not in any note or log. It was on the audio.

`Meetings/Ben_Jacobs/ben_jacobs_lunch_2026-03-10_scotties_pizza.m4a` — Tuesday March 10th 2026, 12:00–1:00pm, Scottie's Pizza Parlor SE, 2128 SE Division St. Ben Jacobs organized it. The recording sat untranscribed in `voice-memos-project/dump_voice_memos/_originals/` as `20260310_123645-1254C22C.m4a` for six months. Transcribed Sep 10th; the name is in the first thirty seconds.

Ben, at [00:26]:

> "…that's why I'm thinking of **Pareto**, which I texted you. Because, like, they're like, we're in it. Now it's spiky. Meaning, yeah, their own equity or take cash or whatever, but, like, it's not that we expect them to always be working twenty hours a week. They're really working twenty hours a week. It's more like when they're in a negotiation, they are there."

So Ben texted Mike the link. It is in iMessage, not in any file — which is why six local searches missed it.

---

## What Pareto Group actually is

Negotiation coaching for startup CEOs. Coaches Derek Blazensky and Todd Camp. Built on Jim Camp's "Start with No" — explicitly against the Getting-to-Yes school.

Homepage copy, verbatim:

> "Every startup is made or broken, by one CEO skill: NEGOTIATION"

> "Your Opponent will never know we exist."

> "When it comes to negotiating, we have one simple rule: the CEO is the athlete, we're the coach."

> "NEGOTIATING IS A PERFORMANCE SPORT." / "Negotiating is a skill you can develop. You are an athlete."

> "THIS IS NOT YOUR TYPICAL MBA NEGOTIATION CLASS." / "'Getting to Yes,' and 'Win-Win Negotiations,' will ensure you lose more."

> "You MAY Feel Uncomfortable. THAT's OKAY." / "You will learn to use your newly learned super-power of being quiet."

Contact is a bare email, `todd@paretogroup.io`, plus a "REQUEST MEETING" button. **No pricing anywhere on the site.**

---

## Why this matters beyond the one line

Three structural things Pareto does that bear on the nascentidea.com rewrite:

**1. The hour is a filter, not a sales call.** "We both will know" makes the qualification mutual and puts the burden on the prospect as much as on Pareto. "We are not sure if we can help you" is on the site as a statement, not a hedge. Compare nascentidea.com's FAQ 1.1 / 1.2 — same job, but done as a checklist rather than as a posture.

**2. Referral-gated intake.** "Only CEOs introduced by VC's or other Athletes." That is the FAQ 3.1 investor-referral route as the *front door* rather than as the last item in an 18-item FAQ. Mike kept 3.1 in this session; Pareto builds the whole business on it.

**3. No price, and a stated commitment instead.** Pareto shows no number and Ben's description is why — "we're in it," equity or cash, spiky engagement, "when they're in a negotiation, they are there." Cutting Nascent's pricing block leaves the same gap; Pareto fills it with a commitment claim rather than a number.

---

## The live defect this uncovered

nascentidea.com's CTA button reads **"Book a Free 20-min Call."** It links to `cal.com/nascent/founder`. In Cal.com that event type is **"Founder intake - Zoom," 60 minutes**, and it is currently marked **Hidden**. The FAQ pricing block being cut says the same wrong thing: *"The calendar defaults to 20-minute meetings."*

So the hour-long fit call already exists and is already what the button books. The site just describes it as twenty minutes.

That reframes the ask. This is not "adopt Pareto's offer" — it is "stop under-describing the offer Nascent already runs." Options:

- Change the button to an hour and write the Pareto-style fit framing around it.
- Keep 20 minutes as a real screen and change the Cal.com event to match.
- Two-step: 20-minute screen, then the hour.

Open. Not decided.

---

## Loose ends

- The March 10th event description in Google Calendar contains a quoted email thread starting *"On Fri, Jan 16, 2026 at 3:45 PM Mike Vladimer wrote: Ben— Thanks again for a fun, helpful, productive lunch…"* Not read. May contain the original link Ben texted, or more.
- The transcript has 173 flagged Deepgram issues and has not been through `correct_transcript_errors_via_API.py`. "Pareto" is confirmed correct by the website; other names in it are not verified.
- The rest of the 20-minute lunch is about Nascent's Phoenix engagement model — ten weeks rather than four, "we'll be with you as long as it takes to make the pivot," and the locksmith pricing analogy. Not mined yet.
