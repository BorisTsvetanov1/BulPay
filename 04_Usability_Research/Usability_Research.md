# Usability Research - Hypotheses, Results & Iteration Log

---

## 📐 Hypotheses

*Pass marks are based on a group of 6 participants. See [Results](#results) for the outcome of both rounds.*

### H1 - Core Flow Simplicity

In a first-time use test (n=6), at least **5/6 participants** will complete *"Send €15 to an already saved recipient"* — beginning from the login screen and ending at the *"Successful transfer"* screen — **without moderator assistance in 2 minutes or less**.

---

### H2 - Home Screen UI Clarity

At least **5/6 participants** will tap the correct entry point to start a transfer from the Home screen **within 15 seconds**, without exploring more than 1 unrelated feature *(e.g. tapping on "Add card" or "Help/Settings")*.

---

### H3 - Trustworthiness

After finishing the transfer, at least **5/6 participants** will:

- Rate their confidence that the money was sent at **≥ 5/7**, and
- Identify **at least two** confirmation cues from the UI *(e.g. "Successful transfer" message, green tick sign, receipt details, transaction reference)*.

---

### H4 - Security

After completing the transfer, at least **5/6 participants** will:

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

| Round | Prototype | Planned | Tested | Timing target (2 min) | Outcome |
|---|---|---|---|---|---|
| 1 | V1 | 6 | 3 | ❌ Not met | All 3 struggled with the Home screen. Nobody realised they had to tap the card before they could send money. |
| 2 | V2 (redesigned) | 5 | 5 new people | ✅ Met | All 5 had better scores, timing and feedback than in round 1. |

**Why I stopped round 1 early:** I planned to test V1 with 6 people. After the first 3 all struggled with the same thing, the problem was clear, so I skipped the remaining 3 sessions and went straight to building V2.

I deliberately recruited different people for round 2. Anyone who had seen V1 would already know the flow, which would have biased the result.

**What I measured:** I observed where each participant got stuck and timed how long each one took to complete the send-money task.

### Key finding: the card did not look tappable

In V1, the only way to start a transfer was to tap the card on the Home screen. That was intuitive to me, but it was a real obstacle for all three participants. Nothing on the screen told them that the card could be tapped.

In V2, the Home screen opens directly on the card, the available balance and a large **"Send Money"** button. The next step is now written on the screen, so users no longer have to guess it.

### Hypotheses: where they stand

| Hypothesis | V1 | V2 |
|---|---|---|
| **H1 - Core Flow Simplicity** | ❌ **Not met.** All 3 struggled, and the timing target was missed | All 5 tested participants improved on V1, and the timing target was met |
| **H2 - Home Screen Clarity** | ❌ **Not met.** 0 of 3 recognised the card as the entry point | Clear improvement: nobody struggled to start a transfer |
| **H3 - Trustworthiness** | Baseline round | Scores improved over V1 |
| **H4 - Security** | Baseline round | Scores improved over V1 |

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
| Home shows the card, its balance and a large "Send Money" button | In round 1, nobody realised they had to tap the card first |
| Card redesigned to look like a real bank card | To make it instantly recognisable |
| Separate login-method screen removed, straight to PIN | To simplify the flow |
| Inactive Face ID / fingerprint option removed | It did nothing in the prototype and cluttered the screen |
| "Continue" stays disabled when the amount exceeds the balance | To avoid the bad feeling of "I don't have enough money" |

### V2 → V3 (March-May 2026)

| What changed | Why |
|---|---|
| Swipeable card carousel | Delighter |
| Top-up, card details and persistent card freeze | More complete experience |
| Working Settings and Help screens | More complete experience |
| New logo and recipient photos | Visual polish |

V3 is the current version. It keeps V2's "Send Money" button on the Home screen and **has not been usability tested yet**.

---

## Next step

Test V3 with 5-6 people from the target segment, recording completion, time, ratings and quotes in every session, and score the results against H1-H4.
