# Worked example: fictional owner-earnings valuation

This is a small FOCUSED demonstration using invented inputs for **Example Manufacturing (DEMO)**. DEMO is a teaching label, not a security identifier. All amounts, dates, prices, and assumptions below are synthetic. No live source or real company is represented.

## 1. Define the request and evidence

```text
Use $equity-research in FOCUSED mode to value Example Manufacturing from
the supplied synthetic assumptions. Show normalized earnings power,
bear/base/bull scenarios, margin of safety, and upside. Then show how a
change in shares and price affects the base case. No dashboard is needed.
```

The evidence register for this exercise is deliberately simple:

| Input | Synthetic value | Status |
| --- | --- | --- |
| Example cutoff | 2026-12-04 | Teaching date |
| Quote | USD 30.00 per common share | Assumed price at the example cutoff |
| Current fully diluted shares | 100 million | Assumed current denominator |
| Normalized owner earnings available to common equity | USD 400 million per year | Assumption, after maintenance investment, working-capital needs, financing obligations, and economic SBC cost |
| Required return on common equity | 10% | Analyst assumption |
| Long-term growth | 0% | No-growth earnings-power model |
| Excess non-operating assets or additional claims | None | Simplifying assumption |

These inputs are sufficient to demonstrate arithmetic. They do not establish business quality, sustainable earnings, or a supported investment recommendation. A real run would trace earnings and adjustments to financial statements and evidence.

## 2. Match the model to the cash-flow claim

The assumed earnings already belong to common equity. Capitalize them at the cost of equity:

```text
Equity value = sustainable annual common-equity owner earnings / cost of equity
Value per share = equity value / current fully diluted shares
Margin of safety = (value per share - price) / value per share
Upside/downside = (value per share - price) / price
```

Do not subtract debt again from a cash-flow claim defined after financing obligations. This example has no additional non-operating asset adjustment. A real model must reconcile those definitions explicitly.

## 3. Calculate scenarios

Scenario owner earnings and required returns are assumptions, not statistical forecasts. All scenarios use 100 million shares and a USD 30.00 quote.

| Scenario | Owner earnings, USD m | Cost of equity | Equity value, USD m | Value/share, USD | Margin of safety | Upside/downside |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bear | 300 | 12% | 2,500.00 | 25.00 | -20.00% | -16.67% |
| Base | 400 | 10% | 4,000.00 | 40.00 | 25.00% | 33.33% |
| Bull | 450 | 9% | 5,000.00 | 50.00 | 40.00% | 66.67% |

Base-case reproduction:

```text
400 / 0.10 = USD 4,000 million equity value
4,000 / 100 = USD 40.00 per share
(40 - 30) / 40 = 25.00% margin of safety
(40 - 30) / 30 = 33.33% upside
```

The different denominators explain why a 25% margin of safety is not 25% upside. Negative values in the bear case are retained.

## 4. Apply a hypothetical update

Assume a later synthetic snapshot has 110 million shares and a USD 32.00 quote, while base owner earnings and the required return remain unchanged. There is no new financial quarter in this exercise.

```text
Equity value = 400 / 0.10 = USD 4,000 million
Updated value per share = 4,000 / 110 = USD 36.363636...
Updated margin of safety = (36.363636... - 32) / 36.363636... = 12.00%
Updated upside = (36.363636... - 32) / 32 = 13.63636...%
Margin-of-safety shift = 12.00% - 25.00% = -13.00 percentage points
```

The base business assumption has not changed, but dilution reduces per-share value and the higher quote reduces the discount further. A real UPDATE must refresh the current share denominator and relevant cash/debt/FX inputs even when long-term growth assumptions stay unchanged. A margin-of-safety shift above 10 percentage points prompts review under the skill's conventions.

For a full artifact update, the changes summary would identify the new share and price assumptions, the revised per-share value, and the 13-percentage-point margin-of-safety decline. Unaffected business discussion would stay verbatim, and the prior run would remain available.

## 5. Deliver the conclusion with its limits

**Rating: INSUFFICIENT EVIDENCE.** The starting synthetic base value is USD 40.00 per share, with a 25.00% margin of safety against the assumed USD 30.00 quote. The hypothetical update produces USD 36.36 per share, a 12.00% margin of safety, and 13.64% upside against USD 32.00.

This example demonstrates model consistency, share-basis discipline, update logic, and arithmetic. It does not provide verified financial history, moat evidence, peers, or independent valuation perspectives. It is not a completed FULL research pass or an investment recommendation.
