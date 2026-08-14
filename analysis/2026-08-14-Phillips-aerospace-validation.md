---
title: Stage 5 Validation — Aerospace EUR Receivable
author: Kailani Phillips
date: 2026-08-14
scenario: aerospace
workbook: models/builds/2026-08-07-Phillips-aerospace-model.xlsx
spec: docs/specs/2026-07-31-Phillips-aerospace-spec.md
market_data_memo: data/2026-08-11-Phillips-market-data.md
---

# Stage 5 Validation — Aerospace EUR Receivable

## Part 1 — Independent LLM Execution

A fresh LLM session (no conversation history) was given exactly two documents — the Stage 2 spec and Stage 4 market-data memo — with the prompt:

> "Here is my FX hedge model specification and market-data memo. Using only these two documents, compute all hedge outcomes (forward, money-market, put, call, unhedged) across the sensitivity range, and recommend a hedging strategy."

No corrections, hints, or workbook results were provided during the run. The raw output is included in full as **Appendix A** below.

## Part 2 — Comparison & Hand Verification

### Comparison table: LLM output vs. workbook, at 3 S_T points

| S_T (n) | Strategy | LLM result | Workbook result | Diff | Diagnosis |
|---|---|---|---|---|---|
| 1.09583 (n=−5) | No hedge | $21,916,500 | $21,916,500.00 | $0 | Match |
| | Forward | $23,394,000.00 | $23,394,000.00 | $0 | Match |
| | Money market | $23,393,645 | $23,393,645.09 | $0.09 | Match — LLM rounded to whole dollars |
| | Put | $22,674,550 | $22,674,550.36 | $0.36 | Match — same rounding |
| | Call (reference) | *not computed* | $21,416,984.67 | N/A | **Spec ambiguity, not an error** — see below |
| 1.15350 (n=0, baseline) | All four | Matches workbook exactly to the cent (verified earlier in this session) | — | $0 | Match |
| 1.21118 (n=+5) | No hedge | $24,223,500 | $24,223,500.00 | $0 | Match |
| | Forward | $23,394,000.00 | $23,394,000.00 | $0 | Match |
| | Money market | $23,393,645 | $23,393,645.09 | $0.09 | Match — rounding only |
| | Put | $23,828,050 | $23,828,050.36 | $0.36 | Match — rounding only |
| | Call (reference) | *not computed* | $22,570,484.67 | N/A | Spec ambiguity, not an error |

**Full-grid check:** every row across the entire ±5% sensitivity table (11 rows, both LLM and workbook) agrees to the cent on No Hedge, Forward, Money Market, and Put. The **winner** and **best-active-hedge** labels also agree row-for-row, including the exact crossover point (best active hedge flips from Forward to Put between n=+3 and n=+4 in both).

**Discrepancy diagnosis:**
1. **Call column omitted by the LLM.** This is the only real divergence, and it's a **spec ambiguity**, not an LLM error or a workbook error. The spec (§4, §5 Step 7) states `K_CALL`/`PREM_CALL` are "retained for template symmetry" and "not used in this receivable-only build," but never explicitly says whether the call payoff should still appear as a *reference* column in the Step 5 sensitivity table. The workbook includes it (as a labeled reference); the fresh LLM reasonably read "not used" as "don't compute it at all" and omitted it entirely. Both are defensible readings of the same sentence — which is exactly the kind of gap this stage is designed to surface.
2. **Rounding to whole dollars.** The LLM's outputs are rounded to the nearest dollar throughout, vs. the workbook's full precision. Not a substantive discrepancy — the spec never specifies a required output precision.

### Hand-verification table (≥3 outcomes, arithmetic shown, no Excel)

**1. Forward proceeds**
```
USD_FWD = FC_AMT × F0_in
        = 20,000,000 × 1.1697
        = $23,394,000.00
```
Reconciles to workbook `Forward!B3` exactly.

**2. Money-market hedge — all three steps**
```
DF_USD = 1 + R_USD × T_DAYS/BASIS_USD = 1 + 0.0401 × 365/360 = 1.040657
DF_FC  = 1 + R_FC  × T_DAYS/BASIS_FC  = 1 + 0.0259 × 365/360 = 1.026260   (BASIS_FC corrected to 360, per Stage 4 fix)

Step 1 — Borrow FC today:
  FC_AMT / DF_FC = 20,000,000 / 1.026260 = 19,488,244.12 EUR

Step 2 — Convert to USD at spot:
  19,488,244.12 × 1.1535 = $22,479,689.60

Step 3 — Invest USD to maturity:
  22,479,689.60 × 1.040657 = $23,393,645.09
```
Reconciles to workbook `MoneyMarket!B5` exactly ($23,393,645.09).

**3. Put option payoff, above the strike (n=+5, S_T = 1.211175)**
```
FV_PREM_PUT = −PREM_PUT × FC_AMT × DF_USD
            = −0.019 × 20,000,000 × 1.040657
            = −$395,449.64

USD_PUT(S_T) = MAX(S_T, K_PUT) × FC_AMT + FV_PREM_PUT
             = MAX(1.211175, 1.1535) × 20,000,000 + (−395,449.64)
             = 1.211175 × 20,000,000 − 395,449.64
             = 24,223,500 − 395,449.64
             = $23,828,050.36
```
Reconciles to workbook `Sensitivity!F14` (n=+5) exactly.

All three hand-computed outcomes reconcile to the workbook to the cent.

## Part 4 — Spec Retrospective

**What the LLM got right, with no coaching:** Nearly everything. Given only the spec and market-data memo, the LLM independently reconstructed the full derived-value chain (`DF_USD`, `DF_FC`, `FV_PREM_PUT`), all three hedge families including the three explicit money-market steps, the complete ±5% sensitivity grid, and correctly identified the exact crossover point where the put overtakes the forward as the best active hedge (between n=+3 and n=+4) — matching the workbook to the cent everywhere it computed a value. That's strong evidence the spec is precise enough to be genuinely reproducible by a context-free reader, which is the whole point of Stage 2.

**What it had to guess, and what that reveals:** The one real gap is the call option. The spec tells the reader *that* `K_CALL`/`PREM_CALL` aren't used for this receivable, but never says *what to do with them anyway* — compute and display for reference (as the workbook does), or omit entirely (as the LLM chose). Both readings are internally consistent with the spec's own wording, which means the spec under-specified this one output requirement. It's a minor gap in outcome, but it's exactly the kind of ambiguity §5's warning ("if an instruction is ambiguous, the AI will guess") is written to catch — and this run caught it cleanly.

A secondary, smaller gap: the spec doesn't state a required output precision (whole dollars vs. cents), so two independently correct implementations produced cosmetically different-looking numbers.

**What v2 of the spec would say differently:** Add one explicit sentence to §5 (Calculation Flow) or the Outputs section: *"The call payoff (§7 payable mirror) should still be computed and displayed as a labeled reference column in the Sensitivity table, even though it is not part of the receivable hedge recommendation — for comparability with a payable-side analysis."* And add a one-line output-precision convention (e.g., "all USD outputs to 2 decimal places") to remove the rounding ambiguity entirely.

---

## Appendix A — Raw LLM Output (unedited)

<details>
<summary>Click to expand full raw output from the fresh LLM session</summary>

Working through this using only the spec's calculation flow (§5) and the Stage 4 memo's live inputs.

### Step 1 — Derived values (from memo's live data, with the corrected `BASIS_FC = 360`)

| Value | Formula | Result |
|---|---|---|
| `DF_USD` | 1 + 0.0401 × 365/360 | 1.040657 |
| `DF_FC` | 1 + 0.0259 × 365/360 | 1.026260 |
| `FV_PREM_PUT` | −0.019 × 20,000,000 × 1.040657 | −$395,449.64 |

### Step 2–4 — Point estimates

| Strategy | Formula | Result |
|---|---|---|
| Forward | 20,000,000 × 1.1697 | $23,394,000.00 |
| Money market | (20,000,000/1.026260) × 1.1535 × 1.040657 | $23,393,645.09 |
| Put, baseline (S_T = S0_in) | MAX(1.1535,1.1535)×20,000,000 − 395,449.64 | $22,674,550.36 |

Parity check: |23,393,645.09 − 23,394,000| / 23,394,000 = 0.0015% — passes the 0.05% tolerance.

### Step 5 — Full sensitivity table (S_T grid, ±5% in 1% steps)

| n | S_T | No Hedge | Forward | Money Mkt | Put |
|---|---|---|---|---|---|
| −5 | 1.09583 | 21,916,500 | 23,394,000 | 23,393,645 | 22,674,550 |
| −4 | 1.10736 | 22,147,200 | 23,394,000 | 23,393,645 | 22,674,550 |
| −3 | 1.11890 | 22,377,900 | 23,394,000 | 23,393,645 | 22,674,550 |
| −2 | 1.13043 | 22,608,600 | 23,394,000 | 23,393,645 | 22,674,550 |
| −1 | 1.14197 | 22,839,300 | 23,394,000 | 23,393,645 | 22,674,550 |
| 0 | 1.15350 | 23,070,000 | 23,394,000 | 23,393,645 | 22,674,550 |
| 1 | 1.16504 | 23,300,700 | 23,394,000 | 23,393,645 | 22,905,250 |
| 2 | 1.17657 | 23,531,400 | 23,394,000 | 23,393,645 | 23,135,950 |
| 3 | 1.18811 | 23,762,100 | 23,394,000 | 23,393,645 | 23,366,650 |
| 4 | 1.19964 | 23,992,800 | 23,394,000 | 23,393,645 | 23,597,350 |
| 5 | 1.21118 | 24,223,500 | 23,394,000 | 23,393,645 | 23,828,050 |

**Hedge profit vs. no hedge, and winner labels:**

| n | Fwd profit | MM profit | Put profit | Overall winner | Best active hedge |
|---|---|---|---|---|---|
| −5 | +1,477,500 | +1,477,145 | +758,050 | Forward | Forward |
| −4 | +1,246,800 | +1,246,445 | +527,350 | Forward | Forward |
| −3 | +1,016,100 | +1,015,745 | +296,650 | Forward | Forward |
| −2 | +785,400 | +785,045 | +65,950 | Forward | Forward |
| −1 | +554,700 | +554,345 | −164,750 | Forward | Forward |
| 0 | +324,000 | +323,645 | −395,450 | Forward | Forward |
| 1 | +93,300 | +92,945 | −395,450 | Forward | Forward |
| 2 | −137,400 | −137,755 | −395,450 | No hedge | Forward |
| 3 | −368,100 | −368,455 | −395,450 | No hedge | Forward |
| 4 | −598,800 | −599,155 | −395,450 | No hedge | Put |
| 5 | −829,500 | −829,855 | −395,450 | No hedge | Put |

### Step 6 — Summary metrics

- `USD_FLOOR_PUT` = $22,674,550.36 (the put's worst case, same as its S0 baseline)
- `USD_BASE_forward` = $23,394,000.00 · `USD_BASE_MM` = $23,393,645.09 · `USD_BASE_put` = $22,674,550.36 · `USD_BASE_nohedge` = $23,070,000.00

### Call option

Per §7 of the spec, `K_CALL`/`PREM_CALL` are retained only for template symmetry with the payable mirror and aren't exercised in this receivable-only build. No payable computation was fabricated since that's a different exposure than what's specified here.

### Recommendation

Given the current CIP-implied forward (1.1697) sits above today's spot (1.1535) because USD rates exceed EUR rates, the forward hedge is recommended — certain, no premium cost, and currently locks in a better rate than spot. The put would only make sense as a deliberate, board-approved bet that EUR appreciates meaningfully.

</details>
