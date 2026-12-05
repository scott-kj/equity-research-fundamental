# Analysis and research updates

Read [conventions.md](conventions.md). Work from the verified dataset and, for UPDATE, the prior report plus reconstructed data history. If a needed fact is missing, return it to sourcing or qualify the conclusion. Do not silently add unsupported facts during analysis.

Evaluate the business as an owner with a long horizon. Distinguish business quality from attractiveness at the quoted price. Explain downside, contrary evidence, and what would invalidate the thesis. Acknowledge an insufficient basis for a rating or valuation instead of forcing a number.

## FULL report structure

Start with company/ticker/exchange, analysis date and cutoff, quote/currency/timestamp, market capitalization, and links to input files. Use these nine sections for a full report; narrow requests use only the relevant material.

### 1. Executive summary

Give rating (`STRONG BUY`, `BUY`, `HOLD`, `AVOID`, or `SELL`) and conviction where supportable, base-case intrinsic value, margin of safety, upside/downside, and a short thesis. State what the market would need to be mispricing. Do not equate a consensus price target with intrinsic value. Use `INSUFFICIENT EVIDENCE` when a conclusion cannot be supported.

### 2. Business quality assessment

Explain products, customers, revenue model/segments, unit economics, geographic exposure, and relevant macro conditions. Include PEST (political, economic, social, technological) and SWOT (strengths, weaknesses, opportunities, threats) grounded in company-specific evidence.

Address each moat source: **brand, switching costs, network effects, cost advantages, intangible assets, efficient scale**. Rate presence/strength, cite evidence and counterevidence, then assess overall moat as wide/narrow/none and its durability. Assess management tenure, allocation record, ownership, incentives, and candor using documented behavior rather than ungrounded character judgments.

### 3. Financial deep dive

| Subsection | Coverage and analysis |
| --- | --- |
| Annual income statement | Ten observations: revenue, gross profit, EBITDA, EBIT, net income, diluted EPS, share counts, margins; historical P/E only with a consistent historical price/earnings basis |
| Quarterly momentum | Latest eight quarters: revenue, YoY/QoQ growth, diluted EPS and growth, gross/operating/net margins; distinguish seasonality from acceleration |
| Balance-sheet health | Five-year view plus latest snapshot: assets, liabilities, equity, cash/investments, debt, liquidity/coverage, goodwill, ROE/ROA, maturities and obligations |
| Cash-flow quality | Ten annual observations plus TTM: OCF, positive-outflow CapEx, FCF, D&A, SBC, distributions, owner earnings, FCF margin/yield and OCF/NI where meaningful |
| Return on capital | Ten-year ROIC trend and average, calculated consistently and compared with a justified cost of capital; sector substitutes where appropriate |

Include five-year and ten-year growth rates when the endpoints exist; label shorter spans correctly. Reconcile non-recurring items, acquisition effects, restatements, tax effects, share dilution, and reported versus adjusted earnings.

### 4. Holistic financial analysis

Connect revenue -> margins -> working capital -> OCF -> reinvestment -> returns on capital. Test organic versus acquired growth, receivable/inventory growth versus sales, cash conversion, capital intensity, leverage, and SBC dilution. The pipeline is an explanatory bridge, not a claim that all stages are additive or cash equivalents.

Use evidence-backed red/green flags and a 1-10 scorecard for profitability, balance-sheet strength, cash-flow quality, capital efficiency, and growth consistency. Explain scoring and weighting; scores are judgments, not measured precision. Do not treat generic industrial ratio thresholds as universal standards.

### 5. Peer comparison

Use the supplied peers or at least three defensible operating peers for a full pass when available. Explain differences in business mix, accounting, geography, growth, or capital intensity. Compare growth, margins, returns, valuation, liquidity/leverage, and distributions on comparable periods and bases. Label a small selected group's median **peer median**, not industry median. Keep stale peer as-of dates visible and qualify rankings.

### 6. Valuation

Use the valuation discipline below. Aim for three appropriate perspectives: scenario DCF or sector equivalent, normalized earnings power, and comparable multiples; historical valuation is an additional check when available. Explain overlap between methods instead of calling correlated outputs independent confirmation. Do not average them mechanically or force a model with unsupported inputs.

Present bear/base/bull assumptions, per-share values, margin of safety, sensitivity, and a defensible valuation range. Separate consensus targets from your estimates. Include relevant current multiples versus peer and historical ranges with dates.

### 7. Capital allocation

Review the long-term record and a recent five-year/TTM table of reinvestment, M&A, dividends, buybacks/issuance, and debt repayment. Evaluate maintenance versus growth investment, acquisition returns, dividend coverage, and buybacks relative to value and net share-count change.

### 8. Risk assessment

Cover business, financial, and valuation risks with specific likelihood, impact, evidence, and mitigation. Include a three-year pre-mortem: if the investment lost half its value, what plausible chain of events caused it? Identify thesis-breaking conditions and observable monitoring indicators.

### 9. Recommendation summary

Summarize rating/conviction, base-case value, quote, margin of safety, moat, financial health, allocation quality, and a supported holding horizon. End with a one-sentence thesis and the standard disclaimer. Do not invent a personal portfolio allocation; include sizing only when requested and sufficient investor context is available.

## Valuation discipline

- Define the cash-flow claim before discounting. **FCFF** is cash available to all capital providers; discount at WACC to enterprise value, then bridge to common equity with debt, excess/non-operating cash/assets, preferred claims, non-controlling interests, and other relevant claims. **FCFE/equity distributions** are discounted at cost of equity directly to equity value; do not subtract debt a second time. Explain any necessary non-operating asset adjustment without double counting it.
- Reported `OCF - CapEx` is a useful cash metric but is not automatically FCFF. Reconcile interest/tax treatment and operating classifications to the selected model. Divide equity value by an appropriate current fully diluted share basis, accounting for securities and ADR/share-class conversion. A historical weighted-average EPS denominator is not automatically the current ownership denominator.
- For a conventional DCF show the base flow, years 1-5 and 6-10 assumptions (or another justified horizon), taxes/reinvestment, discount rate, terminal method, enterprise-to-equity bridge, and share denominator. A perpetuity terminal value is `CF[n+1] / (r - g)`; require `r > g` and coherent currency, nominal/real rates, growth, and reinvestment. Discount terminal value to the valuation date. Show sensitivity to the dominant drivers and terminal value's contribution.
- **Owner earnings** should reflect sustainable cash available to owners after maintenance investment and required working-capital investment. State whether you start with earnings or OCF, reconcile non-cash adjustments, and avoid double-counting working capital already in OCF. If maintenance CapEx is undisclosed, show a labeled assumption/range or withhold a precise owner-earnings estimate. Treat SBC's economic cost/dilution explicitly.
- **EPV** capitalizes normalized no-growth earnings/cash generation at the matching required return, with sustainable maintenance/reinvestment needs. Identify equity versus enterprise basis and use the matching bridge. Do not use peak cyclical earnings as normalized earnings without justification.
- **Multiples** pair equity value with equity metrics (P/E, P/B) and enterprise value with enterprise metrics (EV/EBITDA, EV/revenue). Keep forward/TTM and reported/adjusted definitions aligned. Negative earnings make conventional P/E `NM`; do not treat a negative multiple as cheap. Apply a sourced or justified peer multiple and bridge to per-share value where needed.
- For price `P` and positive intrinsic value `V`, **margin of safety = (V - P) / V**, while **upside/downside = (V - P) / P** for positive `P`. Calculate both explicitly for each scenario; do not interchange them. If a denominator is nonpositive or unavailable, report `NM` or `N/A` and explain. Separate today's margin of safety from any required entry discount.
- Recompute all modeled values with a calculator or code, show assumptions and formulas, and retain enough intermediate values to reproduce the result. Price, FX, value, and share basis must match before comparison.

## Sector adaptation

Preserve analytical intent rather than forcing inappropriate ratios. For banks, emphasize net interest income/margin, credit quality and provisions, CET1/capital adequacy, deposits/funding/liquidity, ROE/ROTCE versus cost of equity, distributable capital, and P/B or P/TBV. DDM, residual-income/excess-return, or justified P/B may be more meaningful than industrial FCFF/EV/EBITDA. Do not classify deposits as ordinary corporate debt for a generic net-debt bridge.

For other sectors, justify analogous adaptations (for example, REIT FFO/AFFO and NAV, insurer reserves/solvency, or normalized commodity earnings). Record definitions and missing inputs. Carry the selected metrics consistently through data, report, and dashboard.

## Mermaid visuals

The established full report uses diagrams for PEST/SWOT, annual revenue and earnings, EPS and historical P/E, quarterly revenue and margins, five-year balance sheet and ratios, asset composition, cash flow, ROIC, scenario values, cash conversion, peer positioning, and risks. Use sector equivalents when justified. Show numerical diagrams only when supported; use a labeled table/gap note otherwise.

Keep unlike units on separate plots if the renderer cannot support separate scales. Use non-overlapping asset categories that reconcile to total assets. Derive and disclose any normalization used for peer-positioning coordinates. Replace all template placeholders, allow negative values in axes, and keep labels aligned with arrays. Do not assume every Markdown viewer renders every Mermaid chart type; tables remain the numerical record.

## UPDATE procedure

Apply these steps to the requested deliverables. For a memo-only update, include the necessary calculations and provenance in that memo without generating unrequested data, report, or dashboard files.

1. Read the anchor report, its dataset chain, and the new delta. Build a change map using the thresholds in conventions. Distinguish new information, corrected history, changed assumptions, and market-price movement.
2. Copy the report into the resolved new output path. Keep unaffected text, numbers, and diagrams verbatim. Maintain structure and encoding/newlines when practical; inspect the diff rather than regenerating the whole document from memory.
3. Always refresh the header, current price/market cap, executive and recommendation summaries, rolling eight-quarter momentum and relevant TTM metrics, and current multiples. If no new quarter was published, say so and do not invent one or advance the coverage window. In updated tables identify new/corrected periods and their sources.
4. Rewrite other sections only when evidence or error correction requires it. Add `[UPDATED]` to modified headings without duplicating existing tags. Record `UNCHANGED`/`MINOR UPDATE`/`MATERIAL UPDATE` and reasons in the changes summary; avoid inserting status labels into unchanged blocks.
5. Reassess the valuation when any material input changes. Always recompute price-dependent margin of safety/upside and use new share/cash/debt/FX inputs when available. If operating assumptions remain valid, retain them and explain why. A pre-existing mislabeled formula or calculation error is corrected and identified as a correction, not an economic change.
6. Recompute dependent growth rates and charts when endpoints or data change. Refresh annual history when a newly reported year or restatement warrants it. Preserve unaffected history; do not replace older valid observations with guesses.
7. Write a separate changes file: prior/new file and dates; periods added; before/after rating, conviction, values, quote and margin of safety; section change map; results versus pre-release consensus if available on a matching accounting basis; guidance/estimate revisions; actions, catalysts and risks; thesis status (`UNCHANGED`, `STRENGTHENED`, `WEAKENED`, `FUNDAMENTALLY CHANGED`); model revision or retention rationale; limitations and next indicators.
8. Verify the source report remains untouched, unaffected blocks survived, and all changed conclusions reconcile with data. Pass both reconstructed history and new deltas plus the updated report to the dashboard phase.
