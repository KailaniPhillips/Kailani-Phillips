---
title: Stage 4 Market-Data Memo — Aerospace EUR Receivable
author: Kailani Phillips
date: 2026-08-11
scenario: aerospace
workbook: models/builds/2026-08-11-Phillips-aerospace-model.xlsx
---

# Market-Data Memo — Aerospace EUR Receivable

All values below were retrieved as of market close on 2026-08-11 (the day this stage began) unless otherwise noted. An auditor should be able to re-pull every number from the cited source.

## 1. Retrieved Inputs

| Named range | Live value | Source | Retrieval timestamp | Notes |
|---|---|---|---|---|
| `S0_in` | 1.1535 | Investing.com, EURUSD real-time quote | 2026-08-11 | Mid-market spot; cross-checked against TradingEconomics (1.15376), agrees to 4 decimals |
| `R_USD` | 4.01% | FRED, series `DGS1` — 1-Year Treasury Constant Maturity yield | Data point dated 2026-08-07 (most recent available at retrieval; next FRED release was 2026-08-11) | See rate-choice rationale below |
| `R_FC` | 2.59% | TradingEconomics, Germany 12-Month Bubill Yield | Data point dated 2026-08-12 (most recent available; TradingEconomics' feed was a day ahead of local retrieval time) | See rate-choice rationale below |
| `F0_in` | 1.1697 | CIP-implied (computed, not a live quoted forward — see §2) | Computed 2026-08-11 from the S0_in/R_USD/R_FC above | No live 1-year EURUSD outright forward quote was available on the free sources checked (Yahoo Finance, Investing.com) |
| `K_PUT`, `K_CALL` | 1.1535 | Set exactly at live `S0_in`, no rounding | 2026-08-11 | Per scenario convention (strike at spot) |
| `PREM_PUT`, `PREM_CALL` | 0.019, 0.024 | Unchanged — scenario-given (`scenarios.md`) | N/A | Kept as-is per Stage 4 instructions; retail-accessible option quotes are unreliable. **Explicitly noted as an assumption**, not a live market price. |
| `FC_AMT`, `T_DAYS` | 20,000,000 / 365 | Scenario | N/A | Fixed by contract, unchanged |

### Rate-choice rationale
- **R_USD — FRED DGS1 (1-Year Treasury Constant Maturity):** chosen over the Fed funds rate because it's a term rate that actually matches the 365-day horizon of this receivable, rather than an overnight rate. It's also the standard, freely available USD benchmark for exactly this kind of 1-year money-market leg.
- **R_FC — Germany 12-Month Bubill Yield:** chosen as the closest freely available proxy for a 1-year risk-free EUR rate. Germany is the natural benchmark issuer for the euro area (lowest credit risk within the currency union), and the Bubill is a genuine 1-year instrument, unlike the ECB deposit facility rate (an overnight policy rate) or 1-year EURIBOR (a interbank offered rate with embedded credit spread, not risk-free). The choice trades a small amount of specificity (Germany vs. a blended euro-area rate) for a cleaner match to the receivable's actual tenor.

## 2. CIP-Implied Forward — Computation Shown

No live 1-year EURUSD outright forward quote was found on the free sources available (Yahoo Finance, Investing.com). Per the Stage 4 instructions, `F0_in` is therefore **CIP-implied**, computed directly from the retrieved spot and rates:

```
F0_in = S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360)
      = 1.1535 × (1 + 0.0401 × 365/360) / (1 + 0.0259 × 365/360)
      = 1.1535 × 1.040657 / 1.026260
      = 1.1697
```

**This uses ACT/360 for both legs**, matching the FX Hedging Lab's explicitly stated course convention ("Simple interest, ACT/360 — course convention") — not the ACT/365 EUR-leg convention the Stage 3 workbook originally used. See §3 for why that matters.

### Gap vs. the scenario's indicative forward
The scenario's indicative forward was 1.0935. The live, CIP-implied forward is 1.1697 — a gap of **0.0762 (≈6.97%)**. This is a large, real move, not noise: the euro has strengthened meaningfully against the indicative level the scenario was built around, and the model's own USD interest rate now sits well above the EUR rate (4.01% vs. 2.59%), which pushes the forward-implied rate above spot (EUR trades at a forward *premium* here, the opposite relationship implied by the original mismatched placeholders in the Stage 2/3 draft). This is exactly the kind of "reality check" Stage 4 is designed to produce.

## 3. FX Hedging Lab Cross-Check — Discrepancy Found and Resolved

**What I checked:** The Lab's own page states its convention explicitly: *"Named ranges: `FC_AMT`, `S0_in`, `F0_in`… Simple interest, ACT/360 — course convention,"* with the money-market step shown as `FC_AMT / (1 + R_FC × T/360)`.

**What I found:** The Stage 3 workbook had been built with `BASIS_FC = 365` (an "ACT/365, GBP/EUR convention" borrowed from the legacy course template), while the Lab — the stage's designated check-figure oracle — uses **ACT/360 for both legs, with no currency-specific split**. This is a real, structural disagreement between the submitted workbook and the course's own grading reference, not a rounding artifact: it would have produced a forward and a money-market proceeds figure that don't match what the Lab (or the grading script) expects.

**What I did:** Changed `BASIS_FC` from 365 to 360 in the Inputs tab, recomputed `F0_in` using the corrected CIP formula (§2), and re-ran the parity check. Before the fix, using the same live data with the old `BASIS_FC = 365`, the CIP-implied forward would have been 1.1701 instead of 1.1697 — a small (~4 pip) but real and avoidable inconsistency with the course's stated convention.

**Independent verification (manual cross-check):** I do not have a way to drive the Lab's interactive JavaScript widget directly from here, so I instead recomputed every hedge output by hand using the Lab's exact published formulas, independently of the workbook:

| Output | Hand-recomputed (Lab formulas) | Workbook cached value | Match? |
|---|---|---|---|
| Forward proceeds | $23,394,000.00 | $23,394,000.00 | ✅ |
| MM Step 1 (borrow FC) | 19,488,244.12 | 19,488,244.12 | ✅ |
| MM Step 3 (USD_MM) | $23,393,645.09 | $23,393,645.09 | ✅ |
| Implied forward | 1.1697 | 1.1697 | ✅ |
| Put proceeds, baseline | $22,674,550.36 | $22,674,550.36 | ✅ |

All five match exactly. **I still recommend running the actual interactive Lab with these same inputs as a final check before submitting** — this manual recomputation is a strong substitute but isn't literally "the Lab," and the assignment specifically asks for that step.

## 4. Post-Population Checks

- **Parity check:** now **PASSES** — relative difference between `USD_MM` and `USD_FWD` is 0.0015%, well inside the 0.05% tolerance (previously failed by design in Stage 3, on intentionally mismatched placeholders).
- **Put continuity check:** **PASSES**.
- **Sensitivity table and chart:** recalculate correctly around the new `S0_in` = 1.1535 (baseline row, `n=0`).
- **Zero formula errors** after recalculation (139 formulas).
- **Named-range input cells only:** every live value was entered through the Inputs tab's yellow input cells; no formulas elsewhere in the workbook needed to change except the one structural fix in §3 (`BASIS_FC`), which is itself a named-range input cell, not a formula rewrite.
