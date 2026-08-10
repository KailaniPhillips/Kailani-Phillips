# Stage 3 review — aerospace build & audit · Treasury sign-off

Kailani — I owe you a correction. In your Stage 2 review I flagged that your placeholder set was not parity-consistent — `S0_in` 1.1505 with `R_USD` 3.63% and `R_FC` 2.25% implies a forward near 1.1666, not the 1.0935 in your table — and I wrote it as something to catch. **You had already caught it.** Your spec predicted the failure in §4/§7.3, and Finding 1 here confirms it against the workbook. That review's framing was unfair to you, and I've noted it.

What you did with it is the thing worth praising:

> "No formula fix was needed — this is not a defect... I confirmed the check itself computes and displays correctly, and **left the documented flag in place rather than forcing a false pass**."

Your parity check reads FAIL. You could have nudged a rate until it went green — one of your classmates did exactly that on the same scenario, adopting a 5.3% euro rate that no euro-area market has seen. You left it failing, explained precisely why it fails, and specified the condition under which it should be re-verified: "once Stage 4 replaces all four inputs with mutually consistent, same-timestamp live data." A red light you understand is worth more than a green one you manufactured.

| Criterion | Score |
|---|---|
| Contract compliance | 50 / 50 |
| Structure & presentation | 25 / 25 |
| Audit note | 0 / 25 *(instructor-adjusted — see below)* |
| **Total** | **100 / 100** |

**A note on the grade.** The audit-note detector scored this 0/25 as "missing." It is not missing — it is committed as `models/builds/audit`, with **no file extension** and filed beside the workbook rather than under `analysis/`, so neither the path nor the suffix regex matches. I read it by hand, found three substantive findings, and scored full credit. Please still fix the filing: `git mv "models/builds/audit" "analysis/2026-08-07-Phillips-build-audit.md"`. Without the `.md` extension GitHub renders it as plain text — your headings and bold are currently not displaying, which is why the note reads as a flat wall of words.

**What you did well — and why it matters**

- **Your numbers reconcile.** I recomputed Finding 1: `USD_MM` = (20M / 1.0225) × 1.1505 × 1.036804 = $23,331,896 against `USD_FWD` = 20M × 1.0935 = $21,870,000, a 6.68% gap. Both figures land exactly where you put them.
- **Finding 2 is a design finding, and those are rare.** You scanned every gray `#D9D9D9` cell to check the colour was used only for genuine named outputs, and found headers sharing the Outputs colour — so "a reader couldn't tell, by colour alone, whether a gray cell was a header label or an actual named result." Then you introduced `#E6F2EF` for headers and reserved gray for real outputs. Auditing a workbook's *legend* against its own use is a level of care almost nobody applies.
- **Finding 3 is a proper controlled experiment.** Disposable test copy, `S0_in` 1.1505 → 1.2000, and you checked not just that values moved but that they moved to the *right* values: No Hedge $23,010,000 → $24,000,000 (= 1.2000 × FC_AMT, verified by hand), and the put "correctly switching from the flat-floor regime to the `S_T`-tracking regime once spot moved above `K_PUT`." Predicting the regime change before observing it is the difference between testing and watching.
- **You confirmed the submitted workbook was left untouched.** "The submitted workbook retains the original placeholder values unchanged." Test hygiene stated explicitly.

**To push it further (real-desk nuance)**

- **Your Stage 4 will resolve Finding 1 — make sure it resolves in the right direction.** The scenario's 1.0935 is stale relative to a live spot near 1.15. When you pull live data, `R_USD` around 4% against euro rates around 2.5% will put the CIP forward near 1.17, roughly 0.08 above the scenario value. Use the CIP-implied forward, document the gap as a finding, and do *not* adjust live market rates to make 1.0935 reconcile.
- **Watch the tenor on both legs.** Your spec named the Fed H.15 effective federal funds rate and the ECB deposit facility rate — both *overnight*, against a 365-day horizon. Use FRED `DGS1` for the dollar leg and 12-month Euribor (or the ECB euro-area 1-year yield-curve point) for the euro leg.
- **Three findings, all substantive, but only one is a defect.** Findings 2 and 3 are a design fix and a confirmation. That is a good stage. At Stage 5, aim at whether a number is *right*, not only whether the machinery is sound.

**Next — Stage 4**

Not yet in. Pull live spot from the ECB reference rate, tenor-matched rates on both legs, then re-run your parity check — it becomes informative for the first time. Cross-check the populated workbook against the FX Hedging Lab and report both sets of figures, not just that they agree.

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
