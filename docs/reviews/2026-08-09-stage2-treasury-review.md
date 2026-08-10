# Stage 2 review — aerospace · Treasury sign-off

Kailani — you did something nobody else in the cohort did: you gave each currency leg its own day-count basis. `BASIS_USD` = 360 (ACT/360) and `BASIS_FC` = 365 (ACT/365), each as a *named range*, with a pointer to a §4 note on real-world EURIBOR basis. Everyone else applied one convention to both legs and flagged it as a simplification. You modelled the distinction properly and made it a parameter someone can change.

Your handling of the unused inputs is equally sharp: `K_CALL` and `PREM_CALL` are marked "retained for template symmetry — not used in this receivable-only build," with the Stage-4 source listed as N/A. A EUR call does nothing for a EUR receivable, and rather than quietly leaving two orphan inputs for a reader to puzzle over, you said why they exist and that you are not using them.

| Criterion | Score |
|---|---|
| Named-range contract & tab architecture | 30 / 30 |
| Calculation flow | 30 / 30 |
| Validation & sensitivity plan | 20 / 20 |
| Reproducibility & prompt log | 20 / 20 |
| **Total** | **100 / 100** |

**What you did well — and why it matters**

- **You framed the decision against policy, not preference.** "Evaluated against a board-approved policy of managing material transaction exposures rather than speculating on FX," and the objective of producing "a board-approvable recommendation rather than an unhedged bet on currency direction." That is the correct governance frame — the question is not what you think EUR will do, it is what policy requires.
- **You made the cost of protection an explicit objective.** "Protect the USD value... while keeping the true cost of that protection visible." Most specs treat the premium as a number to subtract. Treating cost transparency as a design goal is what produces a model a CFO can act on.
- **Your `K_PUT` instruction is executable.** "Reset to exactly equal live `S0_in` at Stage 4, same 4-decimal precision, unless the options desk's quote sheet specifies a rounding increment." That anticipates the real-world case where listed strikes come in fixed increments — a detail from actual options markets, not a textbook.
- **You stated that market inputs are the only cells an analyst touches.** That is the engineering requirement behind the named-range contract, written as a rule rather than left implicit.

**The one real problem — your placeholders do not satisfy parity**

This will cause your Stage 3 parity check to fail hard, so it is worth catching now.

Your placeholders are `S0_in` = 1.1505, `R_USD` = 3.63%, `R_FC` = 2.25%, `F0_in` = 1.0935. But covered interest parity with your own bases gives:

```
F = 1.1505 × (1 + 0.0363 × 365/360) / (1 + 0.0225 × 365/365)
  = 1.1505 × 1.036804 / 1.022500
  ≈ 1.1666
```

Your spec says 1.0935. The gap is **0.073 USD/EUR — about $1.46 million on a EUR 20,000,000 notional.**

The direction is the giveaway. `R_USD` (3.63%) exceeds `R_FC` (2.25%), so the euro must trade at a forward *premium* — the forward has to sit **above** spot. Your 1.0935 sits well below it, which is the pattern you would see if EUR rates exceeded USD rates. The forward and the interest rates are telling opposite stories.

You note `F0_in` is scenario-assigned, so the 1.0935 is not yours. But the two rates *are* yours, and the spec's job is to make the input set internally coherent before anything gets built. Two ways to fix it, either acceptable:

1. **Derive the placeholder forward from your rates** (≈1.1666) and mark it "indicative, CIP-derived," noting the scenario value will be replaced by a live quote at Stage 4. This is what your stronger classmates did.
2. **Keep the scenario's 1.0935** and back out the rate pair that makes it consistent — with `R_USD` at 3.63%, parity needs `R_FC` near 9.3%, which is implausible for the euro area and tells you the scenario's forward was never meant to reconcile with market rates.

Either way, say in §4 which you chose and why. A parity check is only a control if the inputs give it a chance to pass; right now yours is guaranteed to fail for a reason that has nothing to do with your model.

**One more for Stage 4**

Your listed rate sources are the **Fed H.15 effective federal funds rate** and the **ECB deposit facility rate**. Both are *overnight* rates, and your horizon is 365 days. Tenor-match them: FRED `DGS1` for the one-year Treasury CMT, and 12-month Euribor or the ECB euro-area one-year yield-curve point for the euro leg. Given how carefully you handled day-count basis, this is the same instinct applied one level up — the *tenor* has to match as well as the convention.

**Next — Stage 3**

Build from your calculation flow, then audit against your own validation rules. Your parity check will be the first thing to fail — that is useful. Document it as a finding, fix the placeholder set, and you will have exactly the kind of substantive audit note this stage is asking for.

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
