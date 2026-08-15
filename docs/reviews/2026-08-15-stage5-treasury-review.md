# Stage 5 review — aerospace LLM analysis & validation · Treasury sign-off

Kailani — you did something in this submission that only a handful of people did, and it is the thing that makes a validation checkable: **you committed the raw LLM output in full**, inside a collapsible appendix, in the same file as the analysis. Every derived value, the whole eleven-row grid, the winner labels, and the model's own recommendation are all sitting there for a reader to audit against your workbook. A validation whose evidence lives somewhere the reader cannot see is an assertion; yours is a record.

And the reconciliation itself is genuinely strong — an eleven-row grid agreeing to the cent on four strategies, with the winner and best-active-hedge labels matching row for row, is a real result. It is the cleanest evidence in this cohort that a Stage 2 spec was precise enough to rebuild the model from scratch, which is exactly what that stage was for.

| Criterion | Score |
|---|---|
| LLM execution & comparison | 25 / 25 |
| Hand verification | 25 / 25 |
| Recommendation & executive voice | 25 / 25 |
| Spec retrospective | 17 / 17 |
| Repo polish | 4.8 / 8 |
| **Total** | **97 / 100** |

**What you did well — and why it matters**

- **You future-valued the premium, correctly, and it flows through everything.** `FV_PREM_PUT = 0.019 × 20,000,000 × 1.040657 = $395,449.64` ✓, and every put cell in the grid carries it. Roughly half this cohort netted the raw premium against settlement-date proceeds; you did not, and it means your put floor of $22,674,550.36 is directly comparable to the forward's lock.
- **Your money-market chain reconciles to the cent.** `20,000,000 / 1.02625972 = €19,488,244.1` ✓ → `× 1.1535 = $22,479,689.60` ✓ → `× 1.040657 = $23,393,645` ✓. And the $355 gap against the forward is exactly what a four-decimal `F0_in` produces: the CIP value is 1.1535 × 1.04065694 / 1.02625972 = **1.169683**, which rounds to your 1.1697 ✓.
- **You caught the `BASIS_FC` correction and carried it.** The note *"(BASIS_FC corrected to 360, per Stage 4 fix)"* is small but it is the difference between a euro leg on ACT/360 and one on ACT/365 — a distinction that cost a classmate $1,251 when their LLM got it wrong.
- **You classified the call omission as ambiguity and quoted both readings.** *"The spec tells the reader that `K_CALL`/`PREM_CALL` aren't used for this receivable, but never says what to do with them anyway."* Then your v2 fix is a literal sentence to paste into §5. Specification fixes that are drop-in text rather than aspirations are the ones that actually get made.
- **Your §C states the decision rule, not just the outcomes.** *"The put only wins in a scenario where the firm is effectively betting on further EUR strength — which is a directional view, not a hedge."* That is the correct principle, stated in the CFO's language.

**The one substantive correction — you reject directional reasoning, then use it**

Your §C and §D are emphatic and right: the put is *"a bet on direction, not a hedge against risk."*

But look at what justifies the forward. §B: *"This is **$324,000 better** than today's spot-equivalent proceeds, because the forward currently trades at a premium."* And §D: *"it currently locks in proceeds above today's spot rate, **a favorable position that isn't guaranteed to persist**."*

That second clause is a directional argument — hedge now, because the carry is attractive and might disappear. It is a view about the future path of the USD-EUR interest differential, which is exactly the class of reasoning you disqualified the put for.

And the $324,000 is not a gain. It is dollars-in-365-days compared against dollars-today, and the difference is the interest differential — 4.01% versus 2.59%, which you name correctly in §A. **Your own money-market hedge is the proof:** it reaches $23,393,645 by borrowing euros, converting at spot, and investing dollars, with no forward contract anywhere in it. If the $324,000 were something the forward earned, the replication could not produce the same number.

This matters because "the forward is above spot, so hedging is cheap right now" is one of the most common ways a desk talks itself into a position on carry rather than on exposure. Under covered interest parity the forward sits above spot **whenever** `R_USD > R_FC` — always, mechanically, and it says nothing about whether today is a good day to hedge. Had EUR rates exceeded USD rates, the forward would sit *below* spot and the same sentence would read as a reason not to hedge, with nothing about the exposure having changed.

The fix keeps your recommendation intact and makes it stronger: the forward is right because the mandate is to protect the USD value of a contracted receivable and the firm holds no view on EUR. The forward premium is the price of carry, not evidence for the trade. Delete "a favorable position that isn't guaranteed to persist" and restate the $324,000 as the interest differential.

**Two smaller items**

1. **You call it "the exact crossover point" and then give an interval.** *"correctly identified the exact crossover point (best active hedge flips from Forward to Put between n=+3 and n=+4)."* An interval is a bracket, not a point. You had everything needed to state it: `S_T* = (23,394,000 + 395,449.64) / 20,000,000 = **1.18947**`, or **3.12% above spot**. That single number is more useful to a CFO than the whole grid, because it converts "the put wins if EUR rallies enough" into "the euro must rise 3.1% before the put is worth what you paid for it." Your §B's *"roughly 3%"* is the right ballpark — just derive it and say it.

2. **The "Overall winner" column is a hindsight column.** It reads "No hedge" in four of eleven rows, because ex post, if the euro rallies, not hedging beats hedging. That is true and it is unactionable — you do not know `S_T` when you place the trade. Your memo correctly ignores it, but the label sits in the workbook a CFO may open, and "No hedge wins" in 36% of rows is a sentence someone will quote back at you. Either rename it (*"best outcome in hindsight"*) or drop it in favor of the best-active-hedge column, which is the one that answers a decision you can actually make in advance.

**Repo polish — 3.2 points**

`LICENSE` and the one-line repository description are the only two open items — per-directory READMEs, public status, and commit history are all in place. Both take about two minutes, and they are the entire gap between this and a 100.

— Treasury

---

### How to work this review — professional workflow

Treat this PR the way an analyst treats feedback from Treasury — a review is a proposal to engage with, not a checklist to rubber-stamp:

1. **Read it yourself first.** Understand each point and form your own view before changing anything. Disagreeing *with a documented reason* is a legitimate, senior response.
2. **Stress-test it with an LLM (pushback pass).** Paste this review and your spec into your AI assistant and ask it to (a) explain anything you're unsure of more deeply, and (b) argue the *other side* — where might the reviewer be wrong, and what would you give up by making each change. You're building judgment, not just executing edits.
3. **Decide, then draft the changes with the LLM.** For the points you accept, have the AI help implement them — you specify exactly what and why. Your spec is the prompt; precise in, correct out.
4. **Verify — non-negotiable.** Re-run your own checks (`scripts/recalc.py`, the parity tie-out, sensitivity continuity, no error cells) and confirm the numbers before you commit. An AI will hand you a confident wrong edit; verification is what makes the result *yours*.
5. **Close the loop on the PR.** Reply in the thread with what you changed, what you pushed back on and why, then commit and push. Writing down the reasoning is exactly how this works on a real team.

*This is the same human-in-the-loop discipline the whole project is built on: the LLM drafts, you edit and verify, and you own the result.*
