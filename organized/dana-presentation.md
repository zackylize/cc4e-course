# Basecamp Rewards: The Turnaround Plan
**Prepared for Dana** | March 22, 2026

---

## Where We Are

Here's the honest picture:

| Metric | 6 Months Ago | Today | Target |
|--------|-------------|-------|--------|
| Monthly active users | ~5,250 | 2,100 (dropping) | 8,000 |
| 30-day retention | 45% | 27% | 60% |
| Program NPS | 34 | 12 | 50+ |
| Program ROI | 1.8x | 0.5x | 2x+ |
| Members at Trailblazer tier | — | 89% | <50% |

The program isn't failing loudly. It's failing quietly. People aren't leaving angry — they're leaving indifferent. Three separate customers, across three different months, used the same phrase to describe Basecamp Rewards: "fine but forgettable." That's not a fluke. That's a diagnosis.

The gap that matters most: our brand NPS is 67. Our program NPS is 12. People love Basecamp Coffee. They just don't feel anything about Basecamp Rewards. The program feels like it belongs to a different company.

This is not a brand problem. It's a program problem — and it has a clear cause.

**The program is purely transactional. There's nothing to engage with between purchases.**

No personality, no identity, no discovery. Just points accumulating toward a reward nobody feels excited about. We've spent six months trying to buy behavior with discounts. It hasn't worked. It won't work.

The program needs a soul.

---

## What Our Community Actually Asked For

The answers have been sitting in our own feedback data for months.

> "Your coffee has personality. Your rewards program doesn't. Fix that and you'd have something."

> "You know what I wish? That you could help me find new drinks to try."

> "What if you helped people find their signature drink?"

> "I've been coming here 2 years but the app treats me like a stranger."

These aren't edge cases. These are the four most representative signals from four months of member feedback — and they all point in the same direction. People want to be seen as individuals, not tracked as transactions.

Our baristas already know this. Every shift, someone leans over the counter and asks "what should I try?" — not "how do I get to Summit tier." A barista downtown had a regular who'd been coming in for two years. He suggested an Ethiopian pour-over. The customer's face changed: *"Wait, I'm a pour-over person? I didn't know that."* He came back the next day and brought a coworker.

That's the moment we need to bottle.

The previous manager had the idea — twice. His handoff notes mention it both in the body and in a P.S.: *"What if we helped people find their coffee personality? Like a quiz or something. Could be fun."* He called it "probably dumb" and moved on. The data says otherwise.

---

## The Solution: Coffee Personality Quiz

A short quiz that helps community members discover their coffee identity — then uses that identity to make Basecamp Rewards feel like it was built just for them.

Five questions. A result. A name for who you are as a coffee drinker.

**The four personalities:**

- **Bold Adventurer** → Double Espresso — *"You live for intensity — no half measures, no lukewarm moments."*
- **Sweet Enthusiast** → Caramel Latte — *"Life's too short for bitter. You find joy in every sip."*
- **Social Butterfly** → Cappuccino — *"Coffee is better with company. You make every cup an occasion."*
- **Indulgent Treat** → Mocha with Whip — *"Coffee is dessert. You believe the best things in life are worth savoring."*

What a personality unlocks isn't just a fun result — it's the infrastructure for everything the program has been missing:

- **Personalized drink recommendations** in-app, tailored to your type
- **Tailored challenges** that match who you are (a Bold Adventurer gets challenged to try single-origin espresso — not a seasonal latte)
- **A shareable identity** — "I'm a Social Butterfly at Basecamp" — which is the organic referral mechanic we've never had
- **A reason to open the app between purchases**, driven by curiosity rather than a discount countdown

And critically: no competitor offers this. Starbucks personalizes by past order history but gives you no named identity. Dutch Bros creates belonging through human energy but can't scale it digitally. Roast & Co. does it through expert baristas — at five locations. We have 45 locations and a mobile app, and this space is completely unclaimed.

---

## The Prototype

We built a working version before bringing this meeting.

**Try it:** https://quiz-project-five-sigma.vercel.app

Five questions, warm visual design, full personality breakdown with percentage results. It runs on the current tech stack. The dev team has the bandwidth.

What's not in the prototype yet — and deliberately so: push notification integration, tier mechanics, personalized challenge logic. Those are Phase 2. Phase 1 is proving the concept works and people want it.

---

## Why This Works — The Case for Leadership

**For the CFO:**
The program is at 0.5x ROI — we're losing money on every engaged member. Any improvement is incremental gain. This requires zero additional budget; dev capacity is already allocated. If the quiz doesn't hit 1,000 completions in 30 days, we pause and diagnose before scaling. It's a minimum viable test, not a full commitment. For reference: Roast & Co. achieved 3.2x ROI after introducing identity-driven engagement features.

**For the CEO:**
No competitor does this at scale digitally. This isn't gimmick innovation — it's the most Basecamp thing Basecamp has ever put in the app. Warm, personal, community-first. The story writes itself: *"We asked our community what they wanted. They told us. We built it."*

**For store managers:**
Baristas now have a talking point: *"Have you taken the coffee personality quiz in the app?"* A member's quiz result creates a natural in-store conversation — *"Oh, you're a Bold Adventurer? You need to try what just came in."* The quiz does the "getting to know you" work the app has never done. It also gives new baristas an instant connection point with regulars they've never met.

Three different advisors — an exec, a product designer, and a barista lead — reviewed the research independently and converged on the same recommendation from completely different directions. That doesn't happen often.

---

## What We'll Measure

| Metric | Baseline | 30 Days | 60 Days | 90 Days |
|--------|----------|---------|---------|---------|
| Quiz completions | 0 | 1,500 | 4,000 | 8,000+ |
| Monthly active users | 2,100 | 2,800 | 5,000 | 8,000 |
| 30-day retention | 27% | 35% | 48% | 60% |
| Program NPS | 12 | 20 | 35 | 50+ |
| Program ROI | 0.5x | 0.8x | 1.4x | 2x+ |
| Non-purchase app opens | baseline only | +20% | +40% | +60% |

Quiz completions are the leading indicator. If 1,500 people take the quiz in the first 30 days, the downstream numbers follow. If we don't hit 1,000 completions by day 30, we pause and diagnose before scaling — no additional resources committed.

Priya can set up the tracking dashboards before launch. No new tooling needed.

---

## 90-Day Rollout

**Days 1–30: Launch**
- Finalize quiz in the mobile app (dev team, existing bandwidth)
- Resolve IT ticket #4521 — push notifications need to work for this mechanic to reach its potential
- Brief baristas at all 45 locations: what the quiz is, how to talk about it, what to do when a member mentions their result
- Launch in-app with push notification to existing 2,100 MAUs
- Fix birthday rewards auto-send (table stakes — should already be working)
- Priya sets up tracking dashboard

**Days 31–60: Personalize**
- Analyze quiz result data — which personalities dominate? Do they cluster by location?
- Deploy first round of personality-based push notifications (*"Bold Adventurers: our new Ethiopian single-origin just landed"*)
- Launch tailored challenges per personality type — replaces the generic streak/points campaigns that never moved the needle
- Iterate on in-store barista talking points based on what's actually resonating

**Days 61–90: Scale**
- Activate refer-a-friend mechanic — now it has something worth sharing
- Present 60-day data to leadership with a go/no-go for expanded investment
- Evaluate renaming tier levels to align with personality types — a quick brand win with no legal or accounting implications

Constraints respected throughout: points structure unchanged, no new budget allocated, all changes via existing mobile app update process.

---

## The Ask

Thirty days and the dev team's time that's already allocated.

Our community already told us what they want — they just never got it. This is the most Basecamp thing Basecamp has ever put in the app. Let's give the program the personality it's always been missing.

If you're ready to move forward, I can have the dev brief ready by end of week.
