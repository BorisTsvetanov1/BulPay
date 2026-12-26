# Usability Research - Hypotheses, Results & Iteration Log

---

## 📐 Hypotheses

*Pass marks are for a group of 5 participants, the size of round 2. See [Results](#results) for the outcome of both rounds.*

### H1 - Core Flow Simplicity

In a first-time use test (n=5), at least **4/5 participants** will complete *"Send €15 to an already saved recipient"* — beginning from the login screen and ending at the *"Successful transfer"* screen — **without moderator assistance in 2 minutes or less**.

---

### H2 - Home Screen UI Clarity

At least **4/5 participants** will tap the correct entry point to start a transfer from the Home screen **within 15 seconds**, without exploring more than 1 unrelated feature *(e.g. tapping on "Add card" or "Help/Settings")*.

---

### H3 - Trustworthiness

After finishing the transfer, at least **4/5 participants** will:

- Rate their confidence that the money was sent at **≥ 5/7**, and
- Identify **at least two** confirmation cues from the UI *(e.g. "Successful transfer" message, green tick sign, receipt details, transaction reference)*.

---

### H4 - Security

After completing the transfer, at least **4/5 participants** will:

- Rate their feeling of safety when sending €15 as **5 or higher** on a 7-point scale, and
- Fewer than **2 participants** will question or resist the additional PIN confirmation step.

---

## 🎬 Test Scenario

> *"Imagine you are on your lunch break at work. Your daughter Andrea calls you urgently asking you to send her €15 so she can purchase new study books for school."*

---

## ❓ Post-Test Questions

1. On a scale from **1 to 7**, how confident are you that the money got sent? What on the screen made you feel that the transfer was successful?
2. On a scale from **1 to 7**, how safe did you feel sending this money? How did the second PIN confirmation step feel to you?
3. Compared to the payment apps you normally use, did this feel **simpler, similar, or more complex**? Why?
4. Where did you feel **unsure or slow down**, and what made you hesitate?
5. Was there any step or information that felt **unnecessary**?
6. Let's go back to the home screen. Was there anything on this screen that you expected to **work differently**?
7. Is there anything else that we haven't discussed, that you would like to add?

---

## Results

I ran two rounds of usability testing on the clickable prototype, with 8 different people in total.

| | Round 1: V1 | Round 2: V2 (redesigned) |
|---|---|---|
| **Participants** | 3 of 6 planned | 5 of 5 planned, all new people |
| **Finished without help** | 0 of 3 | 4 of 5 |
| **Found how to start within 15 seconds** | 0 of 3 | 5 of 5 |
| **Finished within 2 minutes** | 0 of 3 | 5 of 5 |
| **Average time** | 2 min 47 sec | 1 min 6 sec |
| **Average confidence that the money was sent** | 5.0/7 | 6.4/7 |
| **Average feeling of safety** | 4.7/7 | 6.4/7 |

The slowest V2 participant (1 min 37 sec) was faster than the fastest V1 participant (2 min 25 sec).

**Why I stopped round 1 early:** I planned to test V1 with 6 people. After the first 3 all struggled with the same thing, the problem was clear, so I skipped the remaining 3 sessions and went straight to building V2.

I deliberately recruited different people for round 2. Anyone who had seen V1 would already know the flow, which would have biased the result.

**What I measured:** I observed where each participant got stuck and timed how long each one took to complete the send-money task.

### Hypotheses: where they stand

The pass mark is 4 out of 5 participants (80%).

| Hypothesis | V1 | V2 |
|---|---|---|
| **H1 - Core Flow Simplicity** | ❌ **Not met (0/3).** I had to help all 3, and all took longer than 2 minutes | ✅ **Met (4/5).** All 5 finished within 2 minutes, and 4 did it without help. I had to remind one participant of the task |
| **H2 - Home Screen Clarity** | ❌ **Not met (0/3).** Nobody found how to start within 15 seconds | ✅ **Met (5/5).** Everyone found how to start within 15 seconds |
| **H3 - Trustworthiness** | ❌ **Not met (2/3).** One participant rated confidence 4/7 and named one cue | ✅ **Met (4/5).** Everyone rated confidence 6/7 or higher. One participant named only one cue |
| **H4 - Security** | ❌ **Not met (2/3).** One participant rated safety 4/7. Nobody questioned the second PIN | ✅ **Met (5/5).** Everyone rated safety 5.5/7 or higher, and nobody questioned the second PIN |

### Key finding: it was not clear how to start a transfer

In V1, the only way to start a transfer was to tap the card on the Home screen. That was intuitive to me, but it was a real obstacle for all three participants. Nothing on the screen told them that the card could be tapped.

In V2, the Home screen opens directly on the card, the available balance and a large **"Send Money"** button. The next step is now written on the screen, so users no longer have to guess it.

### Round 1: patterns across 3 people (V1)

| Topic | Pattern |
|---|---|
| **Starting a transfer** | All 3 got stuck on the Home screen and needed my help |
| **Main distractions** | "Add Card" confused all 3, and 2 of 3 tapped "View Balance" first |
| **What convinced them** | All 3 named the green tick |
| **Second PIN** | Nobody questioned it, and 1 of 3 said it gave reassurance |
| **Compared with their usual app** | All 3 said similar, and 1 of them found it somewhat confusing |

The interviews were in Bulgarian and the quotes are translated.

> *"Nice prototype, but the home screen is confusing."*

> *"That it happens right away and there is no fee."* (on what would make them use the app)

> *"Everything is very easy if you have the person's name."* (on sending money)

### Round 2: patterns across 5 people (V2)

| Topic | Pattern |
|---|---|
| **Starting a transfer** | 3 of 5 went straight to "Send Money", and the other 2 looked around briefly first |
| **Where they hesitated** | 3 of 5 nowhere, 1 slightly on the Home screen, and 1 forgot the task and needed a reminder |
| **What convinced them** | All 5 named the green tick, 3 of 5 the receipt, and 2 of 5 the success message |
| **Second PIN** | Nobody questioned it |
| **Compared with their usual app** | All 5 found it easy to use, or easier than their current apps |

> *"I like that there are no fees here."*

> *"Very intuitive and easy to use wallet app."*

> *"Great app overall."*

> *"There aren't many steps and it can be done quickly."* (on why the app felt easy)

**Request from one participant:** an overview of several cards on the Home screen. This is why V3 has a card carousel.

**Follow-up with one participant:** they found the process of sending money very clear, and would prefer BulPay over other fintech apps.

### What V1 showed and what V2 does

| Finding in V1 | In V2 |
|---|---|
| "Add Card" drew 2 of 3 participants away from sending money | The Home screen has no "Add Card" button. "Send Money" is the main action |
| "Select payment method" was unclear, and one participant tapped the text itself | The instruction is gone from the Home screen |
| 2 of 3 participants tapped "View Balance" first, and the third preferred to see the balance without tapping | The available balance is always visible on the Home screen |
| One participant would have tapped the card if it had shown their name | The card shows the cardholder's name |

**Idea for a later version:** one participant in round 1 wanted a notification once the recipient has received the money.

### What I'd improve in my test setup

- **Ask a more concrete last question.** "What would need to be true for you to use this for a real transfer?" was too abstract. Two participants in round 1 answered literally, for example "to have money on the card".
- **Say that the recipient is already saved.** I forgot to mention this before the task.
- **Explain the starting point in the scenario.** Participants should know that the app is already set up, with a card added, money in it and recent transactions.
- **Keep the task visible.** One V2 participant forgot the task and started exploring. A written task card would prevent that.

---

## Iteration Log

### V1 refinements (27-28 February 2026)

| What changed | Why |
|---|---|
| Choosing a recipient scrolls smoothly to the amount field | So users can see where to enter the amount |
| Home screen reduced from two cards to one | To prevent decision paralysis |
| Saved recipients reduced from four to three, with familiar Bulgarian names | To make the task easier for testers |
| Name removed from the greeting | To avoid confusing testers who have a different name |
| Larger text across the app | Readability on mobile |

### V1 → V2 (March 2026)

| What changed | Why |
|---|---|
| Home shows the card, its balance and a large "Send Money" button | In round 1, all 3 participants struggled to find how to start a transfer |
| Card redesigned to look like a real bank card | To make it instantly recognisable |
| Separate login-method screen removed, straight to PIN | To simplify the flow |
| Inactive Face ID / fingerprint option removed | It did nothing in the prototype and cluttered the screen |
| "Continue" stays disabled when the amount exceeds the balance | To avoid the bad feeling of "I don't have enough money" |

### V2 → V3 (March-May 2026)

| What changed | Why |
|---|---|
| Swipeable card carousel | In round 2, one participant wanted to see several cards on the Home screen |
| Top-up, card details and persistent card freeze | More complete experience |
| Working Settings and Help screens | More complete experience |
| New logo and recipient photos | Visual polish |

V3 is the current version. It keeps V2's "Send Money" button on the Home screen and **has not been usability tested yet**.

---

## Next step

Test V3 with 5-6 people from the target segment, recording completion, time, ratings and quotes in every session, and score the results against H1-H4.
