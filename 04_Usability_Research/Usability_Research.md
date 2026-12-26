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
| **H1 - Core Flow Simplicity** | ❌ **Not met (0/3).** I had to help all 3, and all took longer than 2 minutes | ✅ **Met (4/5).** All 5 finished within 2 minutes, and 4 did it without help. I had to remind P3 of the task |
| **H2 - Home Screen Clarity** | ❌ **Not met (0/3).** Nobody found how to start within 15 seconds | ✅ **Met (5/5).** Everyone found how to start within 15 seconds |
| **H3 - Trustworthiness** | ❌ **Not met (2/3).** P3 rated confidence 4/7 and named one cue | ✅ **Met (4/5).** Everyone rated confidence 6/7 or higher. P3 named only one cue |
| **H4 - Security** | ❌ **Not met (2/3).** P3 rated safety 4/7. Nobody questioned the second PIN | ✅ **Met (5/5).** Everyone rated safety 5.5/7 or higher, and nobody questioned the second PIN |

### Key finding: it was not clear how to start a transfer

In V1, the only way to start a transfer was to tap the card on the Home screen. That was intuitive to me, but it was a real obstacle for all three participants. Nothing on the screen told them that the card could be tapped.

In V2, the Home screen opens directly on the card, the available balance and a large **"Send Money"** button. The next step is now written on the screen, so users no longer have to guess it.

### Round 1 session notes (V1)

The interviews were in Bulgarian and the quotes are translated.

| | P1 | P2 | P3 |
|---|---|---|---|
| **Finished without help** | No | No | No |
| **Total time** | 2 min 45 sec | 2 min 25 sec | 3 min 10 sec |
| **Found how to start within 15 seconds** | No, over a minute | No, over a minute | No |
| **What they tapped first** | "View Balance", then the card | "Add Card" and the "Select payment method" text | "View Balance", then "Add Card" |
| **Confidence that the money was sent** | 5/7 | 6/7 | 4/7 |
| **Feeling of safety** | 5/7 | 5/7 | 4/7 |
| **Confirmation cues they named** | Green tick, "Payment sent" message | Green tick, recipient's name, amount | Green tick |
| **Second PIN step** | Good and easy | Wanted it, as it gave reassurance. A fingerprint would be even better | Did not question it |
| **Compared with their usual payment apps** | Similar to the good ones, on the easier side | Similar, because the logic is the same | Similar, but somewhat confusing |
| **Where they got stuck** | Found "Add Card" and the words "Select payment method" confusing. Briefly wondered whether there was enough money in the account | Opened "Add Card" and tried to add the recipient as a card | Mainly on the Home screen, which was very confusing |

The main difficulty was at the start, on the Home screen. P1 and P2 trusted the payment once it was sent, while P3 was less sure.

> *"There aren't many steps and it can be done quickly."* (P1, on why the app felt easy)

> *"That it happens right away and there is no fee."* (P1, on what would make them use the app)

> *"Everything is very easy if you have the person's name."* (P2, on sending money)

### Round 2 session notes (V2)

| | P1 | P2 | P3 | P4 | P5 |
|---|---|---|---|---|---|
| **Finished without help** | Yes | Yes | No, needed a small nudge and a reminder of the task | Yes | Yes |
| **Total time** | 1 min | 1 min 14 sec | 1 min 37 sec | 38 sec | 1 min 3 sec |
| **Found how to start within 15 seconds** | Yes | Yes | Yes | Yes | Yes |
| **What they did before "Send Money"** | Nothing else | Scrolled down to the recent transactions | Opened the Cards screen | Nothing else | Nothing else |
| **Confidence that the money was sent** | 6.5/7 | 6.5/7 | 6/7 | 7/7 | 6/7 |
| **Feeling of safety** | 6.5/7 | 7/7 | 6/7 | 7/7 | 5.5/7 |
| **Confirmation cues they named** | Green tick, "Your payment was successful", receipt | Green tick, "Your payment was successful" | Green tick | Green tick, receipt | Green tick, receipt |
| **Second PIN step** | Did not question it | Did not question it | Did not question it | Did not question it | Did not question it |
| **Compared with their usual payment apps** | Very easy to use | Very easy to use | Easier to use | Much easier to use | Much easier to use |
| **Where they hesitated** | Nowhere | Slightly on the Home screen, perhaps because they expected no recent transactions in a new app | Forgot the task and explored the app out of curiosity | Nowhere | Nowhere |

> *"Nice app."* (P4)

> *"Very intuitive and easy to use wallet app."* (P5)

> *"Great app overall."* (P2)

**Request from P2:** an overview of several cards on the Home screen. This is why V3 has a card carousel.

### What the V1 notes showed and what V2 does

| Finding in V1 | In V2 |
|---|---|
| "Add Card" drew P2 and P3 away from sending money | The Home screen has no "Add Card" button. "Send Money" is the main action |
| "Select payment method" was unclear, and P2 tapped the text itself | The instruction is gone from the Home screen |
| P1 and P3 tapped "View Balance" first, and P2 preferred to see the balance without tapping | The available balance is always visible on the Home screen |
| P2 would have tapped the card if it had shown their name | The card shows the cardholder's name |

**Idea for a later version:** P1 in round 1 wanted a notification once the recipient has received the money.

### What I'd improve in my test setup

- **Ask a more concrete last question.** "What would need to be true for you to use this for a real transfer?" was too abstract. P1 and P2 in round 1 answered literally, for example "to have money on the card".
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
| Swipeable card carousel | In round 2, P2 wanted to see several cards on the Home screen |
| Top-up, card details and persistent card freeze | More complete experience |
| Working Settings and Help screens | More complete experience |
| New logo and recipient photos | Visual polish |

V3 is the current version. It keeps V2's "Send Money" button on the Home screen and **has not been usability tested yet**.

---

## Next step

Test V3 with 5-6 people from the target segment, recording completion, time, ratings and quotes in every session, and score the results against H1-H4.
