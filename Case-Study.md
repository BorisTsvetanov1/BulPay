# BulPay - A Digital Wallet for Tech-Shy Adults in Bulgaria

> A product management case study covering problem definition, market discovery, user  
> research, experiment design, prototyping, usability testing, iteration and success metrics dashboard  
> **Status:** Core case study complete. Next step: usability testing of prototype V3.

---

## The Problem

Older, low-income Bulgarian adults are stuck between two bad options. 
Local bank apps are confusing, crash-prone, and charge fees that eat 
into tight budgets. Neobanks like Revolut are cheaper, but they feel 
foreign, their support starts with a chatbot whose Bulgarian is far 
from perfect, and they have no local branches where someone can help 
face to face. They were never designed for someone who learned to bank at a physical branch.

The result: people avoid digital payments where they can, pay utility bills 
in cash to dodge fees, and check their balance every other day out 
of anxiety - not habit.

**BulPay** is a digital wallet built to close that gap.
📄 *See:* [01_Experimentation/Competitor_Analysis](01_Experimentation)

---

## Finding the Opportunity

The idea came to me from a real moment: helping my uncle and aunt (both ~50 years old, 
not particularly tech-savvy) set up a Revolut account. I watched them 
struggle with steps I considered obvious - KYC, first transfer, basic 
navigation. They were confused and frustrated, close to giving up until I helped.

That observation became a question: are they an exception, or a pattern?

I spent several weeks reviewing both local bank apps and foreign 
alternatives (e.g. Revolut, Wise, etc.). I paid close attention to the user behavior in this demographic 
and I came to the conclusion that this was a pattern. No payment services app was meaningfully designed 
for this segment.

To pressure-test this before building anything, I used the **MVP 
Experiment Canvas by Bram Kanstein** to sharpen my customer segment, 
value proposition, and riskiest assumption. I went through several 
feedback iterations with my mentor before I had answers I could defend.

📄 *See:* [01_Experimentation/MVP_Experiment_Canvas](01_Experimentation)

---

## Talking to Users Before Building

I interviewed **10 people** matching my target profile using the  
**Mom Test** framework - focusing on real behaviours and pain points, not 
opinions about my idea.

**What I assumed going in:** this segment would prioritize simple UI, 
fast payments, and the psychological safety of a Bulgarian-branded app 
with easy to reach local support.

**What the interviews revealed:** my assumptions held except for one. Speed 
was not among the core frustrations of my targeted audience. **Fees and anxiety were.** 
Users feel stressed and confused when dealing with digital payments, and they highly dislike local banks' high fees. Speed matters for them, but it's not the biggest priority.

I also learned that 7 of the 10 people did not know what blink P2P is. It is 
the closest alternative to BulPay: a service inside Bulgarian bank apps that 
sends money to a phone number, free up to €150. If you don't know a feature 
exists, you don't look for it, and your eyes skip over it even if it is 
positioned on the home screen. BulPay puts "Send Money" at the centre and 
stays free above €150.

This shifted BulPay's core promise from *"simple fast payments"* to 
**"simple, stress-free payments."**

Once I completed the interviews I gathered all my insights to define the patterns and similarities among my target audience.
This led me to create my User Persona: George, a 53-year-old cashier 
from Sofia - who grounds every design decision that followed.

📄 *See:* [User_Persona.md](01_Experimentation/User_Persona.md)

---

## Designing and Prototyping the MVP

With a validated direction, I narrowed the MVP to one core flow: 
**sending money.** Not budgeting, not investing - just the most 
fundamental wallet action, done simply and with enough signals of confirmation 
to make George feel safe.

I moved through two design phases:

- **Lo-fi wireframes in Balsamiq** — mapped the core flow and logic at first, then added a few extra screens such as login and "add new card" functionality to give the prototype a more complete look.
- **Hi-fi wireframes in Figma** — here I focused on design mentality, thinking about the font size (bigger is better),
clear button labels with no jargon, clear confirmation screens, and a choice of colors that feel trustworthy rather than flashy.

I then used **Cursor AI** to turn the designs into a clickable 
prototype. It does not process real transactions but replicates the 
full send-money experience with enough fidelity to generate genuine user reactions.

📁 *See:* [02_Design](02_Design/) · [03_Prototype](03_Prototype/)

---

## Hypotheses

I tested four hypotheses, with pass marks for a group of 5 participants, the size of round 2:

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

📄 *See:* [04_Usability_Research](04_Usability_Research/) · [Usability_Research.md](04_Usability_Research/Usability_Research.md)

---

## Building a Success Metrics Dashboard

After two rounds of testing, I shifted focus to answering a harder question: **if this product were live, how would I know it was working?**

I started by identifying the **North Star Metric (NSM)**: the single number that best captures whether BulPay is delivering real value to its users. For BulPay, that is **transactions completed per active user per month** — because a user who keeps sending money is a user who trusts the product. All other metrics were evaluated in relation to how well they predict or explain movement in the NSM.

From there I synthesised a longlist of candidate metrics, prioritised it, and grouped the final **30 metrics into seven sections**:

- **Health Pulse:** transactions per active user (NSM), Monthly Active Users (MAU) and cohort retention - the metrics that tell you whether the product is fundamentally working.
- **Financial Performance:** gross and average transaction value, revenue, revenue per user and money under management.
- **Unit Economics:** lifetime value, customer acquisition cost, revenue per active user and gross margin.
- **Growth & Acquisition:** registrations, channel split, onboarding funnel and activation rate by channel.
- **User Behaviour & Card Ecosystem:** session heatmap, payment frequency, time to first payment, linked cards and bilateral transactions.
- **Payment Flow & Quality:** send-payment funnel, time to complete, PIN attempts and post-commit success rate.
- **Trust, Safety & Compliance:** crash rate, uptime, KYC pass rate, regulatory incidents and Net Promoter Score.

I then built a **single-page interactive HTML dashboard** using Chart.js and PapaParse. BulPay is not a live product, so the dashboard runs on **simulated data**: four CSV files covering 768 users and 28,044 sessions from April 2024 to March 2026, generated to represent a realistic early-growth curve. The dashboard can be filtered by month range, device, age group and payment type, and broken down by week, month or quarter.

The visual design uses the **exact same color tokens and typography as the BulPay prototype** — a deliberate signal that the dashboard and the product are one coherent system, not two separate artefacts.

📁 *See:* [05_Success_Metrics_Dashboard](05_Success_Metrics_Dashboard/)

---

## Reflections

This project taught me that the best product insights rarely come from 
a whiteboard. They come from paying attention to the people around you 
and being empathetic towards their struggles.

**What I got wrong**
- I assumed speed was a top priority. Interviews showed that fees and anxiety mattered more.
- I assumed tapping the card was obvious. All three V1 testers struggled to find how to start a transfer.

**What I would do differently**
- Publish the results right after each round, while every detail is fresh.
- Test the riskiest screen earlier, before polishing the rest of the flow.

**What comes next**
- Test V3 with 5-6 people from the target segment and score it against H1-H4.

---
