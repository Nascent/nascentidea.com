# nascentidea.com simplification — scope

Thu Sep 10th 2026, 1:55pm PT. Everything Mike needs is above the `# clutter` line. Notes CC used to bury in HTML comments are now plain text — Mike said he can't read them greyed out in MacDown, so they run as normal prose from here on.

Push: agreed, everything goes together. Both analytics tags (Cloudflare `8756c084…` before `</body>`, GA4 `G-RRVDK0C4VB` in `<head>`) are committed and waiting. Nothing counts until the push, which is why GA4 still reads "No data received in past 48 hours."

---

## The one open decision — How it Works, block by block

**Correction first: CC said this section was empty. It isn't.** Two things in it were never ruled on — "The engagement" and the People in Pain paragraph. CC lumped them into the cuts, which overstated how much was gone. That is what the red flag caught.

Here is every block in `#how-it-works`, in the order it appears on the page. Headers are bold; blocks that have no header are described so nothing is invisible.

| # | Block | Status |
|---|---|---|
| 1 | **Nascent vs. Conventional Entrepreneurship** (h2 — the section title) | open |
| 2 | **Conventional entrepreneurship divides startups by product-market fit (PMF)** (h3) | cut |
| 3 | Diagram: All Startups → Post-PMF / Pre-PMF, with founder's goals | cut |
| 4 | Para: "This conventional approach assumes PMF is achievable and ignores the cost…" | cut |
| 5 | Para: "Many 'experts' promise to get your startup to PMF. Nascent rejects this…" | cut |
| 6 | Para: "Conventional entrepreneurship gets the logic backwards…" | cut |
| 7 | **Nascent proposes a new goal for founders at Pre-PMF:** (h3) | cut |
| 8 | Diagram: Pre-PMF splitting into (2a) possible / (2b) doubtful | cut |
| 9 | Para: "A founder's top priority must be to decide quickly…" | open |
| 10 | Para: "Nascent helps founders quickly evaluate their chances of reaching PMF and why…" | open |
| 11 | Para: "So how can we identify a bad idea… search for People in Pain™ and quantify the Pain in dollars ($)" | open |
| 12 | Diagram: Discovery interviews → Nascent methodology → QPG / ERNY / Report | cut |
| 13 | **The engagement** (h3) | open |
| 14 | Para: "Mike embeds with your team to generate deliverables…" | open |
| 15 | The five what-to-expect bullets (kickoff, identify People, five interviews, analyze, iterate or stop) | open |
| 16 | Para: "After the in-person kickoff, we'll collaborate via Zoom, Slack…" | open |
| 17 | **What does the timeline look like?** (h3) | cut |
| 18 | Week 1 / Weeks 2–3 / Week 4 bullets | cut |
| 19 | Para: "Mike's goal is to get you to decisiveness within 30 days…" | cut |
| 20 | Bold para: "What if the founder reaches decisiveness before running interviews?" | cut |
| 21 | Para: "Some founders reach decisiveness during the methodology workshops alone…" | cut |
| 22 | **The Nascent process** (h3) | cut |
| 23 | Diagram: the branching Uncertain → sprint → analyze → possible/uncertain/doubtful flowchart | cut |
| 24 | **Pricing** (h3) | cut |
| 25 | The six pricing paragraphs, including $20,000, the $5,000 travel fee and the $5,000 interview budget | cut |
| 26 | "Book a Free 20-min Call" button at the section foot | keep |

**Nine blocks are open: 1, 9, 10, 11, 13, 14, 15, 16.** They fall into three groups, and each group is one call.

**Group A — the section title (block 1).** "Nascent vs. Conventional Entrepreneurship" was earned by the comparison, and the comparison is cut. If anything survives here it needs a new h2, probably "How Nascent works."

**Group B — the methodology core (blocks 9, 10, 11).** Block 11 is the load-bearing one: it is the only sentence on the page that says what Nascent actually does — search for People in Pain™, quantify the Pain in dollars. With the deliverables diagram cut and the FAQ down to two items, cutting 11 too would leave the page with no statement of the method at all. Blocks 9 and 10 are the "decide quickly whether PMF is possible or doubtful" framing, which is exactly the static language Mike wants to replace with the airplane. CC's read: keep 11, cut 9 and 10.

**Group C — the engagement (blocks 13, 14, 15, 16).** Never ruled on. The 30-day timeline under it is cut, so what remains is the five bullets describing what actually happens: on-site kickoff and case-study workshop, identify People to interview, run at least five interviews, Mike analyzes, you iterate or stop. This is the only place the page says what Mike does for the money — which matters more now that the price is gone, not less.

Mark each group keep or cut in the blank space below. That is the last thing needed before the build.



<br>

---

## Then VS Code

Agreed — markdown has gone as far as it usefully can. Once the three groups above are called, CC edits `index.html` directly and Mike reacts to the rendered page instead of a description of it.

Everything else is already settled and needs no further discussion: the cuts, the FAQ down to three, the "customer discovery interviews" wording, the rewritten positioning line and its 032.3 link, Podcast and Newsletter moving up, both analytics tags. Nothing pushes until Mike says so.

To see it live while editing, VS Code's Live Preview extension serves the folder and reloads on save. Or `open index.html` and refresh — no build step, it is a static page.

<br>




---

# clutter 

## mike's notes

That's why I created Nascent 🪺: the first repeatable methodology
I'm now pitching Nascent as the first way to quantify customer discovery interviews in dollars -- and we can link to https://www.nascentstartups.com/p/032-yes-we-can-value-startup-ideas and https://www.nascentstartups.com/p/033-yes-talking-about-customers-harms 

i'm happy to cite Nascent's repeatability, that'd need to link to https://www.nascentstartups.com/p/030-yes-founders-trick-themselves 
overall, pls look at https://www.nascentstartups.com/archive?sort=new in case there are more publications worth linking to 

<!-- 
ss
Can you please clean up the text below? I can't easily read what's in a comment
If you want to draft something, I think, at this point, the best thing we can do is go into VS Code so I can actually see what the website looks like and react to it there. It doesn't make a lot of sense to me at this point to stay in Markdown
The one thing I think we should do first, though, is at least agree on the sections that we want to keep and kill in the How It Works section

It's 1:54 pm. I'm going to stop here for another iteration
 -->

**CC —** Read the archive. One post beats both of the ones named above for the dollars claim — 032.3 "Yes, you can convert customer discovery interviews into dollars" (Aug 31st), which is the claim verbatim. 032 is the parent post and sets up the argument; 032.3 delivers it. Recommend linking 032.3 for "in dollars" and keeping 032 only if two links are wanted.

Here is the intro rewritten, replacing "the first repeatable methodology to reveal startup ideas worth pursuing":

  That's why I created Nascent 🪺: the first way to
  [quantify customer discovery interviews in dollars](https://www.nascentstartups.com/p/0323-yes-you-can-convert-customer).
  You can't prove a startup idea is good — but you can quickly
  recognize and avoid bad ideas.

Repeatability is the harder one. It was a load-bearing word in the old line, and 030 supports it, but stacking "first way to quantify… and repeatable…" into one sentence gives the visitor two claims to evaluate before the paragraph ends. Suggest carrying repeatability on the 030 link in the About Mike section instead, where the 20-workshop credential already sits. Not doing that unless Mike says so.

Ep033 "talking about customers harms" cuts against the phrase "customer discovery interviews" rather than supporting it — see DECISION 2.

nascentidea.com says "discovery interviews" 
let's simplify "customer discovery interviews" 

"Nascent proposes a new goal for founders at Pre-PMF:"
this section needs to be a podcast sooner than later -- i don't think it stands well on it's own as a webpage. right now i'm working on ep034 and 035 (quantified pain graph + interview greenlight idea lab). soon i'll have a podcast on ERNY value. after that, i'd be happy to circle back to this new goal and call it smth like "new goal = navigate Nascent uncertainty" 

**CC —** reverted "Nascent" back to lowercase "Nascent" on the line above. The lexicon pass capitalized it as the brand, but Mike wrote it as the adjective — "Nascent uncertainty" is early-stage uncertainty, which is the whole point of the phrase. The brand reading makes it circular.

I want to transition from static to dynamic
"Decide quickly whether PMF is possible or doubtful." => implies one-time decision
I think the better way to think about this is dynamically. as in, can the airplane take off. 
first design = 2mph. next design = 3mph, and then 4mph = too slow to increase meaningfully = never gonna fly. 
vs
first design = 2mph. next design = 5mph, and then 12mph = increasing meaningfully = maybe gonna fly. 

**CC —** Agreed the static framing is a real problem, and it is not confined to the diagram — "Decide quickly whether PMF is possible or doubtful" is the goal line in the diagram, the h2 above it, and the phrasing in four of the FAQs. Cutting the diagram removes the picture but leaves the one-time-decision language everywhere else.

Two observations on the airplane, offered as reactions, not as copy:

First, it needs three data points to work. 2 → 3 → 4 only reads as "never gonna fly" because there are three of them showing a decaying rate. One batch of interviews gives one number, so the analogy implicitly commits Nascent to repeat batches — which is true of the methodology, but the old site sold a single 30-day engagement ending in one decision. The framing and the offer would need to agree.

Second, it replaces the speedometer, which was doing the same job in the FAQ Mike just cut ("Nascent is like the speedometer on your car — 2 MPH or 200 MPH"). The airplane is better: a speedometer reports a state, takeoff speed is a threshold you either clear or don't, and the rate of change is the whole signal. Worth knowing the old analogy is already gone from the page, so nothing needs untangling.

Per Mike's sequencing note above, none of this goes on the site yet — it waits for Ep034/035 and the ERNY episode. Recording it here so it is not re-derived later.






---

## Cloudflare migration — answering "no immediate benefit, right?"

Correct, close to zero. 

Agreed: wait a few months.

pls confirm cloudflare beacon is installed.

**CC —** Confirmed installed. The real beacon, not the commented placeholder — Mike's token arrived before CC wrote the placeholder version, so it went straight in.

  Location: last line before </body> in index.html
  Token:    8756c084dbc84a7eaa70d69059ab627f
  Commit:   1e0adf3
  Pushed:   no

Cloudflare's dashboard already shows "Web Analytics are now set up" on its side. It will report zero until the push, because the beacon only exists in the local file. Same for GA4.

---

## Not in question — already agreed

**Cuts, all confirmed by Mike:**

- The entire Pricing section: $20,000 deliverables fee, $5,000 international travel fee, $5,000 interview budget, early-decision credit, "Mike only supports a few clients."
- The conventional-PMF diagram and the three argument paragraphs under it.
- "The Nascent process" flowchart.
- The Pre-PMF split diagram — *"meh. cut it."*
- The deliverables flow diagram, the 30-day timeline, the moneyback guarantee — *"definnitely cut"* on each.
- FAQ 1.3 through 3.3 — *"CUT EVERYTHING BELOW"* after 1.2. See DECISION 3 for the one consequence worth a second look.

**Keeps:**

- Hero, unchanged.
- The "Hi, I'm Mike" intro, with the positioning line rewritten — no longer "keep as is," per Mike's note at the top.
- Podcast and Newsletter, moved up directly below How it Works.
- Testimonials — *"ok to keep for now."*
- About Mike, including the Lean Launchpad story.
- FAQ 1.1 and 1.2.
- FAQ 3.1, the investor route — *"good catch. ok to keep this FAQ."* So the FAQ is three items, not two: 1.1, 1.2, 3.1.
- The $500,000 runway bullet inside FAQ 1.1 — *"keep."*

**Wording, settled:** *"just say 'customer discovery interviews' throughout."* Applies everywhere on the page. The site currently says "discovery interviews" in four places; all four change.

**Done:**

- Cloudflare Web Analytics beacon, 1:19pm. Real token, before `</body>`.
- GA4 `G-RRVDK0C4VB`, 1:47pm, in `<head>`. Enhanced Measurement auto-tracks the Cal.com CTA as an outbound click, so no custom event code is needed.
- Both committed, neither pushed.

**Still unanswered from the GA4 setup:** the cookie/consent notice. GA4 sets cookies; Cloudflare does not. Not a blocker for the push, and not one of the four decisions above — raise it whenever.

---

## Closed — decisions 1-4, resolved Sep 10th

Mike's answers are inline, in his words. Kept for the record; nothing here is still open.

<!-- closed ThuSep10th2026at146pm

<!-- closed ThuSep10th2026at155pm
## DECISION 2 of 4 — "discovery interviews" or "customer discovery interviews"?

Mike's note reads both ways: *"nascentidea.com says 'discovery interviews' / let's simplify 'customer discovery interviews'"* — either standardize the site up to the longer phrase, or simplify the longer phrase down to what the site already says.

**For "customer discovery interviews":** Mike's own published titles use it — 030.2 *"Yes, apply content analysis to customer discovery interviews"* and 032.3 *"Yes, you can convert customer discovery interviews into dollars."* His new positioning sentence in this file uses it too.

**For "discovery interviews":** the site's own nomenclature argument, and Ep033 *"Yes, talking about 'customers' harms most founders."*

CC is not guessing on this one — the two readings produce opposite edits across the whole page.

tldr 
i don't understand the question
just say "customer discovery interviews" throughout


<br>

<!-- closed ThuSep10th2026at155pm
## DECISION 3 of 4 — "CUT EVERYTHING BELOW" also cuts the investor route. Intended?

The line lands after FAQ 1.2, so it takes 3.1 *"Can investors refer Nascent to a struggling portfolio company?"* with it. That is the only path on the page for a visitor who is not a founder, and the only place `vc@nascentidea.com` appears.

Flagging because investor conversations are the current push. If the cut is intended, say so and it goes; CC is not going to quietly keep something Mike marked for deletion.

good catch. ok to keep this FAQ

<br>

<!-- closed ThuSep10th2026at155pm
## DECISION 4 of 4 — the $500,000 runway line

FAQ 1.1 survives, and it contains *"Your startup has more than $500,000 of runway in the bank."* Once every other dollar figure is gone this is the only number on the page, and a reader may take it as a price signal rather than a qualifier.

Keep it, cut the bullet, or reword it to a non-numeric qualifier.

keep

<br>
## DECISION 1 of 4 — Does the Pre-PMF split diagram stay?

The tree diagram: All Startups → Post-PMF / Pre-PMF, with Pre-PMF splitting into "(2a) PMF is possible" and "(2b) PMF is doubtful," and the goal line "Decide quickly whether PMF is possible or doubtful."

**Case for keeping:** it is the one picture of the argument. Greenlight has no equivalent — their differentiation is a six-tile grid of claims. This diagram is the shape of the Nascent claim, not a claim about Nascent.

my point in Sharing green light is just to show what they're doing and how simple it is, and not overly prescriptive. 

**Case for cutting:** it needs the conventional-PMF diagram (already agreed cut) to land as a *contrast*. Standing alone it reads as a taxonomy a first-time visitor has to study. It also carries the page's heaviest CSS — five nested diagram classes.

**Third option:** keep the split, drop the tree. One line: "Your job at Pre-PMF isn't to reach PMF. It's to decide quickly whether PMF is possible or doubtful." That is the whole diagram in a sentence.

meh. cut it. 

<br>

<!-- closed ThuSep10th2026at146pm
## DECISION 2 of 4 — Which of these four survive?

Listed separately because they do different jobs. Mike flagged the group as uncertain.

- **Deliverables flow** (Discovery interviews → Nascent methodology → Quantified Pain Graph / ERNY / Report). The only place the three deliverables appear as a set outside the FAQ. Cheap: three boxes and two arrows.
definnitely cut. 

- **30-day timeline** (Week 1 / Weeks 2–3 / Week 4). Answers "what am I signing up for." With pricing gone this is the only remaining concreteness about the engagement — which cuts both ways: it may be the last thing holding the page down, or the thing that stops it floating away.
definnitely cut. 

- **Moneyback guarantee.** Was a bullet inside the Pricing section. Cutting Pricing orphans it. It is a risk-reversal line, and risk reversal without a stated price is odd — it answers a question the page no longer raises.
definnitely cut. 

- **Testimonials** (Doug Ambort, Ellen Classen). Two quotes, both about deciding to stop. Greenlight has no testimonials on the homepage; they run an Insights feed instead — which is what Podcast + Newsletter now do here.
ok to keep for now. 


<br>

<!-- closed ThuSep10th2026at146pm
## DECISION 3 of 4 — Confirm the FAQ cut

Correction: 18 items, not 22. Miscounted earlier.

The principle behind the cut — with Pricing gone and Podcast/Newsletter moved up, the FAQ has three jobs left: **qualify or disqualify the visitor**, **answer the "how is this actually different" objection**, and **route investors**. Everything else is methodology explanation the podcast and newsletter now carry better, at length, in Mike's voice.

| # | FAQ | Keep? | Why |
|---|---|---|---|
| 1.1 | When should you work with Mike? | **Keep** | Qualifies. The single most useful item on the page. |
| 1.2 | When should you NOT work with Mike? | **Keep** | Disqualifies. Contrarian and memorable; earns trust. |


CUT EVERYTHING BELOW


| 1.3 | New ideas only, or refine my current idea? | Cut | Answer is "both, same process" — already implied by 1.1. |
| 2.1 | Is Nascent the only methodology for this? | Cut | The Paul Graham "I don't know!" story is the best thing in here, but it is a 300-word essay defending novelty. Podcast territory. |
| 2.2 | Different from Lean Startup / customer discovery? | **Keep, trimmed** | The core objection. Trim from four gaps to three; drop the Eric Ries block quote and the Steve Blank history. |
| 2.3 | What are the deliverables? | **Keep, trimmed** | Defines QPG, ERNY, Report. Load-bearing if the deliverables flow diagram gets cut in Decision 2. |
| 2.4 | ERNY vs. TAM/SAM/SOM? | **Keep** | Shortest, sharpest item on the page. Fish-in-the-ocean analogy does more in 90 words than 2.1 does in 300. |
| 2.5 | What has Nascent accomplished to date? | Cut → move | The "150 founders, 20 workshops, Georgia Tech / Emory / Technion" credential is real proof. Proposal: move that one sentence into About Mike, drop the rest. |
| 2.6 | Who decides — Mike or the founder? | Cut | Speedometer analogy is good but the answer ("the founder") surprises nobody. |
| 2.7 | How does Nascent help startups get to PMF? | Cut | Rejects the question's premise. Already the point of the whole page. |
| 2.8 | vs. ChatGPT or Claude? | Cut | Ages badly and reads defensive. |
| 2.9 | vs. hiring a marketing or growth expert? | Cut | Real objection, but a niche one, and the answer restates 2.7. |
| 2.10 | Can Mike run the interviews alone? | Cut | Scoping detail for someone already in conversation with Mike. |
| 2.11 | Can we use previously recorded interviews? | Cut | Same — a sales-call question, not a website question. |
| 2.12 | What sets off a founder's bullshit detector? | Cut | Naming the objection then answering it in three bullets reads thin. |
| 3.1 | Can investors refer a portfolio company? | **Keep** | Only path on the page for a non-founder visitor, and investors are the current focus. Distinct email (`vc@`). |
| 3.2 | What happens after "PMF is possible"? | Cut | Answer is "that's beyond Nascent." |
| 3.3 | What happens after "PMF is doubtful"? | Cut | Iterate / start fresh / stop. Good writing, but it is a fourth restatement of the thesis. |

Keeps: 1.1, 1.2, 2.2, 2.3, 2.4, 3.1. Six of eighteen.

Open sub-question: is 2.5's credential line (150 founders / 20 workshops / Georgia Tech, Emory, Technion) worth moving into About Mike, or does it go too?



<br>

<!-- closed ThuSep10th2026at146pm
## DECISION 4 of 4 — GA4 now, or later with the Cloudflare move?

**What it takes, end to end: about 20 minutes, most of it Mike's.**

1. Mike creates a free GA4 property at analytics.google.com and copies the Measurement ID (`G-XXXXXXXXXX`). Mike's step — needs his Google account.
2. CC pastes the gtag.js snippet into `<head>`. Two minutes.
3. Enhanced Measurement is on by default and auto-tracks outbound link clicks. The CTA `https://cal.com/nascent/founder?ref=nascentidea.com` is off-domain, so clicks land as `click` events with the destination URL. No custom event code needed.
4. Cookie/consent notice. GA4 sets cookies. Mike's call how far to go on this.

**Three things worth knowing before saying yes:**

- **Ad blockers.** GA4 is the most-blocked script on the web. For a technical founder audience, expect a meaningful share of visits and clicks to go uncounted. The CTA-click number will be a floor, not a count.
- **Data thresholding.** At low traffic GA4 suppresses rows to protect anonymity. Some reports may show nothing for a while.
- **What Cloudflare does and does not give.** Cloudflare Web Analytics is free, cookieless and needs no consent banner — but it has no event model at all, so it cannot see CTA clicks. It covers page views only. The two products do not overlap; GA4 is the only one that answers Mike's question #2.

Recommendation: GA4 answers the actual question, Cloudflare does not. Do GA4 whenever, independent of any Cloudflare move.

Update 1:19pm — Cloudflare Web Analytics is now installed, so funnel step #1 (page views) is covered as soon as the site is pushed. This decision is now only about step #2, CTA clicks.



ss

<!-- Google tag (gtag.js)
<script async src="https://www.googletagmanager.com/gtag/js?id=G-RRVDK0C4VB"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-RRVDK0C4VB');
</script>


Stream details
Stream Name
NascentIdea_GA4_Stream
Stream URL
https://nascentidea.com
Stream ID
15756189999
Measurement Id
G-RRVDK0C4VB





