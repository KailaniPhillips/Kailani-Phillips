---
title: FX Hedge Recommendation — Aerospace EUR Receivable
author: Kailani Phillips
date: 2026-08-14
scenario: aerospace
firm: U.S. Aerospace Manufacturer
stage: 5
---

**TO:** Chief Financial Officer
**FROM:** Kailani Phillips, Treasury Analyst
**RE:** Hedge Recommendation — EUR 20,000,000 Receivable, 365-Day Settlement

## A. Exposure Summary

Our aerospace division holds a contracted EUR 20,000,000 receivable, due in 365 days, that must ultimately be converted to USD. As flagged in the original framing memo, this is a straightforward transaction exposure with no offsetting operational hedge: our costs and reporting are in USD, and the receivable's dollar value moves one-for-one with the EUR/USD rate at settlement. Live market data confirms the exposure is real and current: spot sits at 1.1535, and the euro currently commands a forward premium over spot (1.1697) because USD rates (4.01%) exceed EUR rates (2.59%).

## B. Hedge Outcomes

Four outcomes were modeled and validated (Stage 2 spec, Stage 3–4 workbook, and independently reproduced by a fresh LLM run from the spec and market-data memo alone — see the validation document for the full reconciliation):

- **Unhedged:** $23,070,000 at today's spot; ranges from $21,916,500 to $24,223,500 across the ±5% scenario grid — full exposure to EUR movement in both directions.
- **Forward:** locks in **$23,394,000**, certain, regardless of where spot lands at settlement. This is $324,000 better than today's spot-equivalent proceeds, because the forward currently trades at a premium.
- **Money market:** synthetically replicates the forward at **$23,393,645** — a $355 difference, confirming covered interest parity holds cleanly on live, mutually consistent data (0.0015% gap, well inside the model's 0.05% tolerance).
- **Put option:** floors proceeds at **$22,674,550** (the premium-adjusted strike value) if EUR weakens, but only overtakes the forward if EUR appreciates more than roughly 3% from today's spot — and even then, it carries the put premium as a permanent cost in every other scenario.

## C. Sensitivity Interpretation

The sensitivity grid makes the trade-off concrete. Below today's spot, the forward and money-market hedges are strictly better than every other option — they're flat, certain lines sitting above both the unhedged and put outcomes across the entire downside half of the grid. Above spot, unhedged proceeds and the put's payoff both rise with EUR, but the put always trails the forward until EUR has appreciated by roughly 3–4%, at which point the put's uncapped upside (net of premium) finally overtakes the forward's fixed proceeds. In other words: the put only wins in a scenario where the firm is effectively betting on further EUR strength — which is a directional view, not a hedge.

## D. Recommendation

**We recommend the forward contract.** It is economically equivalent to the money-market hedge (the two differ by less than 0.002%) but operationally simpler — one instrument, one counterparty, no EUR borrowing or lending arrangement to set up and unwind. Against the put, the forward is superior across the majority of realistic outcomes: it costs no premium, and it currently locks in proceeds above today's spot rate, a favorable position that isn't guaranteed to persist. The put would only be the better outcome if EUR appreciates meaningfully from here — a bet on direction, not a hedge against risk.

## E. Executive Justification

- **Cash-flow stability & budget certainty:** the forward converts a $2.3 million range of possible outcomes (from the sensitivity grid) into a single known number, which is the core objective stated in the original framing memo — protecting the USD value of the receivable, not speculating on it.
- **Liquidity:** unlike the money-market alternative, the forward requires no separate EUR borrowing facility, no draw on credit lines, and no unwind mechanics at settlement — it settles net, in USD, against the contracted receivable.
- **Optionality cost:** the put's floor is materially worse than the forward's certainty ($22,674,550 vs. $23,394,000, a $719,450 gap) in every downside and near-flat scenario, and its premium is a sunk cost regardless of outcome. That optionality is only worth paying for if Treasury has a specific, board-approved view that EUR will strengthen substantially — which is outside the current mandate.
- **Premium cost:** zero for the forward, versus a real, upfront-committed cost for the put that only pays off in a minority of the scenario range modeled.
- **Accounting implications:** not evaluated in this analysis; if hedge accounting treatment (ASC 815) is a consideration, that determination should be made jointly with the accounting team before execution, as noted as a limitation in the original model specification.

We recommend proceeding with a forward contract sized to the full EUR 20,000,000 receivable, subject to normal counterparty and credit approval processes.
