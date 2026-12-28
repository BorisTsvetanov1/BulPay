# BulPay - A Digital Wallet for Tech-Shy Adults in Bulgaria

> **About this project:** BulPay is a self-initiated project I used to learn
> product management by doing: interviewing users, running an experiment canvas,
> prototyping, testing and iterating. The 10 interviews and two rounds of
> usability tests are real. BulPay is not a real company, and I did not try to
> validate a business model. The dashboard uses simulated data from an imagined
> successful launch, to show how I choose and read product metrics.

> A product management case study covering problem definition, market discovery, user  
> research, experiment design, prototyping, usability testing, iteration and success metrics dashboard

---

## The Problem

Older, low-income Bulgarian adults are stuck between two bad options. 
Local bank apps are confusing, crash-prone, and charge fees that eat 
into tight budgets. Neobanks like Revolut are cheaper, but they feel 
foreign, their support starts with a chatbot whose Bulgarian is far 
from perfect, and most users have no person to call. 
They were never designed for someone who learned to bank at a physical branch.

The result: people avoid digital payments where they can, and pay utility bills 
in cash to dodge fees. One person I interviewed even checks their balance every 
other day out of anxiety.

**BulPay** is a digital wallet built to close that gap.
📄 *See:* [Competitor analysis](01_Experimentation/Competitor_Analysis.md)

---

## Finding the Opportunity

The idea came to me from a real moment: helping my uncle and aunt (both ~50 years old, 
not particularly tech-savvy) set up a Revolut account. I watched them 
struggle with steps I considered obvious - KYC, first transfer, basic 
navigation. They were confused and frustrated, close to giving up until I helped.

That observation became a question: are they an exception, or a pattern?

I spent several weeks reviewing both local bank apps and foreign 
alternatives (e.g. Revolut, Wise). I paid close attention to the user behavior in this demographic 
and I came to the conclusion that this was a pattern. No payment services app was meaningfully designed 
for this segment.

My market research covers the market size, the competitors and the main risks.

📄 *See:* [Market research](01_Experimentation/BulPay_Market_Research.md)

To pressure-test this before building anything, I used the **MVP 
Experiment Canvas by Bram Kanstein** to sharpen my customer segment, 
value proposition, and riskiest assumption.

📄 *See:* [MVP experiment canvas](01_Experimentation/MVP_Experiment_Canvas_Preview.png)

---

## Talking to Users Before Building

I interviewed **10 people** matching my target profile using the  
**Mom Test** framework - focusing on real behaviours and pain points, not 
opinions about my idea.

I recruited them through my personal network, so their answers may be kinder than 
a stranger's.

**What I assumed going in:** this segment would prioritize simple UI, 
fast payments, and the psychological safety of a Bulgarian-branded app 
with easy to reach local support.

**What the interviews revealed:** my assumptions held except for one. Speed 
was not among the core frustrations of my targeted audience. **Fees and anxiety were.** 
Users feel stressed and confused when dealing with digital payments, and they highly dislike local banks' high fees. Speed matters for them, but it's not the biggest priority.

I also learned that 7 of the 10 people did not know what blink P2P is. It is 
the closest alternative to BulPay: a service inside Bulgarian bank apps that 
sends money to a phone number. It is guaranteed free up to €150, and some banks, 
such as DSK, charge nothing above that either. If you don't know a feature 
exists, you don't look for it, and your eyes skip over it even if it is 
positioned on the home screen. BulPay puts "Send Money" at the centre.

**Why not just use DSK or Revolut?** Both can already send money for free, so price 
is not what sets BulPay apart. The gap I found is confidence: 7 of the 10 people did 
not know blink P2P, 9 were not confident on their first Revolut transfer, and 5 still 
ask their children for help with it. BulPay's answer is a simpler app, clear steps in 
Bulgarian and a person to call. I have not tested whether people would choose BulPay 
over the apps they already have.

This shifted BulPay's core promise from *"simple fast payments"* to 
**"simple, stress-free payments."**

Once I completed the interviews I gathered all my insights to define the patterns and similarities among my target audience.
This led me to create my User Persona: George, a 53-year-old cashier 
from Sofia - who grounds every design decision that followed.

📄 *See:* [Interview summary](01_Experimentation/Interview_Summary.md) · [User persona](01_Experimentation/User_Persona.md)

---

## Designing the MVP Prototype

With a clear direction, I narrowed the MVP prototype to one core flow: 
**sending money.** Not budgeting, not investing - just the most 
fundamental wallet action, done simply and with enough signals of confirmation 
to make George feel safe.

I moved through two design phases:

- **Lo-fi wireframes in Balsamiq** — mapped the core flow and logic at first, then added a few extra screens such as login and "add new card" functionality to give the prototype a more complete look.
- **Hi-fi wireframes in Figma** — here I focused on making the screens easy to read and use: a large font size (bigger is better),
clear button labels with no jargon, clear confirmation screens, and a choice of colors that feel trustworthy rather than flashy.

I then used **Cursor AI** to turn the designs into a clickable 
prototype. It does not process real transactions but replicates the 
full send-money experience with enough fidelity to generate genuine user reactions.

📁 *See:* [Wireframes and design](02_Design/) · [Clickable prototypes](https://boristsvetanov1.github.io/BulPay/)

---

## Hypotheses

I tested four hypotheses. I wrote them before testing, with a pass mark of at least 80%. 
That means 5 of 6 participants, or 4 of 5 in round 2. The numbers below are for round 2:

**H1 - Core Flow Simplicity:** At least 4/5 participants will complete 
"Send €15 to a saved recipient" beginning from login screen and ending at “Successful transfer” screen 
without moderator assistance in ≤ 2 minutes.

**H2 - Home Screen Clarity:** At least 4/5 participants will tap the correct entry point to start 
a transfer from the Home screen within 15 seconds, without exploring more 
than 1 unrelated feature (e.g. tapping on “Add card,” or “Help/Settings”)

**H3 - Trustworthiness:** After finishing the transfer, at least 4/5 participants will rate confidence 
that the money was sent at ≥ 5/7 and can identify at least two confirmation cues from the UI 
(e.g., “Successful transfer” message, green tick, receipt details, transaction reference).

**H4 - Security:** At least 4/5 participants will rate their feeling of safety at ≥ 5/7,  
and fewer than 2 participants will question or resist the additional PIN confirmation step.

---

## What Testing Taught Me

**Round 1 - V1, 3 participants.** I planned for 6, but the first three all struggled to find how to start a transfer on the Home screen. 
The only way was to tap the card. It felt intuitive to me because I had designed it. 
All three needed my help and took longer than the 2-minute target. The problem was clear, so I skipped the last three sessions and went straight to V2.

**What I changed.** In V2, the Home screen shows the card, the balance and a large "Send Money" button. 
I also redesigned the card to look like a real one and removed a login screen.

**Round 2 - V2, 5 new participants.** I chose different people so that nobody already knew the flow. 
All five found how to start within 15 seconds and finished within 2 minutes. The average time fell from 2 min 47 sec to 1 min 6 sec, 
average confidence rose from 5.0 to 6.4 out of 7, and the feeling of safety rose from 4.7 to 6.4. V2 met all four hypotheses. V1 met none.

V3 adds extras such as a card carousel, top-up and working 
settings, and has not been tested yet.

📄 *See:* [Usability research](04_Usability_Research/Usability_Research.md)

---

## Building a Success Metrics Dashboard

After two rounds of testing, I shifted focus to answering a harder question: **if this product were live, how would I know it was working?**

I started by identifying the **North Star Metric (NSM)**: the single number that best captures whether BulPay is delivering real value to its users. For BulPay, that is **transactions completed per active user per month** — because a user who keeps sending money is a user who trusts the product. All other metrics were evaluated in relation to how well they predict or explain movement in the NSM.

From there I synthesised a longlist of candidate metrics, prioritised it, and grouped the final **30 metrics into seven sections**:

- **Health Pulse:** transactions per active user (NSM), monthly active rate and cohort retention - the metrics that tell you whether the product is fundamentally working.
- **Financial Performance:** gross and average transaction value, revenue, revenue per registered user and money under management.
- **Unit Economics:** lifetime value, customer acquisition cost, revenue per active user and gross margin.
- **Growth & Acquisition:** registrations, channel split, onboarding funnel and activation rate by channel.
- **User Behaviour & Card Ecosystem:** session heatmap, payment frequency, time to first payment, linked cards and bilateral transactions.
- **Payment Flow & Quality:** send-payment funnel, time to complete, PIN attempts and post-commit success rate.
- **Trust, Safety & Compliance:** crash rate, uptime, KYC pass rate, regulatory incidents and Net Promoter Score.

A summary row at the top shows the headline numbers, including monthly churn and D30 retention.

I then built a **single-page interactive HTML dashboard** using Chart.js and PapaParse. BulPay is not a live product, so the dashboard runs on **simulated data**: four CSV files covering 768 users and 28,044 sessions from April 2024 to March 2026, generated to represent an imagined successful launch.

📊 *See:* [Interactive dashboard](https://boristsvetanov1.github.io/BulPay/05_Success_Metrics_Dashboard/)

---

## Reflections

This project taught me that the best product insights rarely come from 
a whiteboard. They come from paying attention to the people around you 
and being empathetic towards their struggles.

**What I got wrong**
- I assumed speed was a top priority. Interviews showed that fees and anxiety mattered more.
- I assumed tapping the card was obvious. All three V1 testers struggled to find how to start a transfer.

**What I would do differently**
- Check first whether people would choose BulPay over the app they already use. I only tested whether they could use it, and an easy app still fails if nobody switches to it.
- Test the riskiest screen earlier, before polishing the rest of the flow.

**What comes next**
- Test V3 with 5-6 people from the target segment. Score it against H1-H4, and ask which app they would choose for a larger transfer to family, and why.

---
