*Stage 2 spec — 
draft/fix iteration Prompt: "Draft a Stage 2 FX hedge spec from my Stage 1 memo and scenario data, following the required sections and named-range contract." Gap found: the AI's first draft (before the real template-spec.md was available) set K_PUT to a rounded placeholder (1.1500) instead of the exact spot value, netted option premiums at face value instead of compounding them forward per the actual template's FV_PREM_PUT formula, and added a collar structure the template doesn't call for on the receivable side. Fix: reset K_PUT to the unrounded spot value with an explicit Stage-4 reconfirmation rule, switched to the template's compounded-premium formula (DF_USD-based), and removed the collar in favor of the template's put-only receivable hedge.

*Stage 3 build — 
AI-assisted, spec-driven
Prompt: "Build the workbook specified in my Stage 2 spec, following the Stage 3 build contract exactly (10 named ranges, formulas-only, cover/legend/inputs/per-hedge tabs, sensitivity + chart, validation checks live)."
Iteration: audit found table headers shared the same gray fill as named outputs, diluting the Legend/Key color contract — fixed by introducing a separate header color and reserving gray strictly for true outputs. Confirmed via a live recalculation test that the sensitivity grid updates correctly when inputs change.

*Stage 4 — Market Data + Population 
Prompt: "Retrieve live EURUSD spot, 1-year USD and EUR rates, and a live or CIP-implied 1-year forward as of today. Populate the Stage 3 workbook's named-range input cells with the live values, document sources and timestamps, re-run the validation checks, and cross-check against the FX Hedging Lab." 
What the AI did:
Retrieved S0_in (Investing.com), R_USD (FRED DGS1), and R_FC (TradingEconomics, Germany 12-Month Bubill) as of 2026-08-11, with sources and timestamps recorded.
No live 1-year EURUSD outright forward was available on free sources, so F0_in was computed as CIP-implied per the assignment's formula.
Populated all live values through the Inputs tab's named-range input cells only.

*Stage 5 - LLM Analysis &amp; Validation: 
Here is my FX hedge model specification and market-data memo. Using only these two documents, compute all hedge outcomes (forward, money-market, put, call, unhedged) across the sensitivity range, and recommend a hedging strategy.
