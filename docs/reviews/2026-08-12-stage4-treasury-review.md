# Stage 4 review — aerospace market data & population · Treasury sign-off

Kailani — the strongest sentence in this memo is the one that undercuts your own verification:

> "I still recommend running the actual interactive Lab with these same inputs as a final check before submitting — this manual recomputation is a strong substitute but isn't literally 'the Lab,' and the assignment specifically asks for that step."

You did the work, the work checked out five for five, and you then told the reader precisely where your evidence stops being what was asked for. Almost nobody volunteers the limit of their own check. It is what separates a verification from a claim of verification, and it is the same instinct that makes an audit note worth reading.

| Criterion | Score |
|---|---|
| Data quality & provenance | 50 / 50 |
| Model resolves cleanly | 33 / 33 |
| Lab cross-check | 17 / 17 |
| **Total** | **100 / 100** |

**What else you did well**

- **You found a real structural defect and fixed it.** `BASIS_FC = 365`, inherited from the legacy template, against the course convention of ACT/360 on both legs. That is not a rounding artifact — it is the model and its check-figure oracle computing different quantities. You changed it, recomputed, and published the before/after: 1.1701 on the old basis against 1.1697 on the corrected one. I reproduced both to four decimals.
- **Every cross-check figure ties exactly.** Forward proceeds USD 23,394,000.00; borrowed EUR 19,488,244.12; `USD_MM` USD 23,393,645.09; CIP forward 1.169682; put baseline USD 22,674,550.36. I recomputed all five independently from your stated inputs and they match to the cent — including the 0.0015% parity residual.
- **You argued against the alternatives you rejected, not just for the one you picked.** The ECB deposit rate is an overnight policy rate; 1-year EURIBOR carries an interbank credit spread and is not risk-free; the 12-month Bubill is a genuine one-year instrument from the euro area's benchmark issuer. Ruling out the competing choice is a stronger defence than asserting your own, and it means a reviewer can attack your reasoning rather than guess at it.
- **You cross-vendored the spot.** Investing.com 1.1535 against TradingEconomics 1.15376, agreeing to four decimals. One quote is a number; two agreeing quotes is evidence.
- **You disclosed the awkward timestamp instead of burying it.** `R_FC` carries a data point dated 2026-08-12 — a day *ahead* of your own as-of date, because the feed ran ahead of local retrieval time. That detail makes your memo look momentarily untidy and makes it considerably more trustworthy. Keep doing that.

**The one thing to fix — you got the right answer from the wrong authority**

Your §3 justifies the ACT/360 change like this: the Lab "is the stage's designated check-figure oracle," it uses ACT/360, your workbook used ACT/365, therefore the workbook was wrong.

The conclusion is correct. The reasoning is not the reason.

ACT/360 is right for your EUR leg because of what `R_FC` *is*, not because of what the Lab says. German Bubills — like EURIBOR and essentially the whole euro money market — quote on ACT/360. Day-count is a property of the instrument you took the rate from. The Lab agrees with that because the Lab is right, not the other way round.

The distinction matters the moment the oracle is wrong. Argue from the tool and you have no way to detect that case; you would have propagated the error with exactly as much confidence as you corrected it with here. And you already know this is a live risk on this project — your own §3 notes the Lab's premium convention differs from what several specs require, so the tool is demonstrably not infallible.

Rewrite the justification in one sentence — *"`R_FC` is a Bubill yield, which quotes ACT/360, so `BASIS_FC` must be 360; this also reconciles the workbook to the Lab"* — and the finding becomes portable to any instrument you meet later, rather than being a fact about one course tool.

**To push it further**

- **Your premiums no longer belong to your market data.** `PREM_PUT = 0.019` and `PREM_CALL = 0.024` are scenario-given and you correctly kept them per the Stage 4 instructions, flagging them as assumptions. But now that spot and both rates are live, they sit against a live forward of 1.169682 with strikes at 1.1535, and put-call parity says the spread between the two should be `(F0_in − K)/DF_USD = 0.015550`, not the 0.005 the scenario supplies — a 0.01055 USD/EUR discrepancy, about USD 211,000 on a EUR 20m notional. You do not need to re-quote them; the instructions say keep them. But one line in the memo noting that the retained premiums are no longer internally consistent with the live forward would close the last open edge in the model, and it is exactly the observation Stage 5 will want.
- **Name the workbook's fix in the workbook.** The `BASIS_FC` change is documented beautifully in the memo and invisible in the file. A note cell next to the input — *"360 per Bubill ACT/360 convention; changed from 365 on 2026-08-11"* — means the next reader inherits the reasoning rather than a bare number.

**Next — Stage 5**

Run the Lab for real first, so the one open item in this memo closes. Then hand your spec and this memo — nothing else — to a fresh LLM, and pay particular attention to whether it reproduces your `BASIS_FC = 360`: if your spec does not state the day-count convention explicitly, the model will guess, and that guess is a ready-made finding for your spec retrospective. Hand-verify at least three outcomes with the arithmetic written out, and write the recommendation in a CFO's voice.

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
