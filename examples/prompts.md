# Example prompts

Paste these prompts into a Codex session where the skill is installed. Company names demonstrate how to request work; no company research or recommendation is embedded in these examples. Replace dates, destinations, and securities as needed.

## Full research

```text
Use $equity-research for a full research pass on CLBT.
Confirm the company, exchange, and share class. Use the latest available
filings and quote, state their dates, and select at least three defensible
peers where possible. Save the data, research report, and HTML dashboard
in ./research. State coverage gaps and source limitations.
```

Expected behavior: resolve security identity and paths, verify the financial evidence, write the nine-section report, then build the dashboard from those artifacts. Short histories or inaccessible data are disclosed.

## Earnings update

```text
Use $equity-research to update ONON after its latest earnings release.
Find the coherent baseline in ./research/ONON, including its complete data
history. Refresh the quote, estimates, valuation inputs, report, and dashboard.
Preserve prior runs and unaffected content. Add a changes summary showing
what changed in the results, valuation, rating, and thesis.
```

Expected behavior: reconstruct the baseline plus deltas, collect new evidence, and save a dated update. If no usable report exists, build the missing baseline and explain that an incremental thesis comparison is unavailable. If no new quarter exists, do not invent one.

## Focused valuation comparison

```text
Use $equity-research to compare HSBC and OCBC's valuations.
Resolve the listed share classes and quote currencies. Use bank-appropriate
metrics, explain comparability limits, and show the assumptions behind any
per-share values. Answer in Markdown without a dashboard or full report.
```

Expected behavior: use only relevant sourcing and analysis. Keep currencies and share bases explicit, and use bank-appropriate capital and return measures.

## Moat assessment

```text
Use $equity-research to assess the moat of the company I selected.
Evaluate brand, switching costs, network effects, cost advantages,
intangible assets, and efficient scale. Cite evidence and counterevidence,
then identify what would weaken the moat. Keep this to a focused memo.
```

Expected behavior: resolve the company from context, or ask if materially ambiguous. Assess each moat source without generating a full artifact set.

## Historical cutoff

```text
Use $equity-research to assess the selected company as of 2025-12-31.
Use only information published on or before that cutoff, identify the
latest available trading-session quote, and record publication dates.
Do not incorporate later earnings, restatements, or hindsight.
```

Expected behavior: apply the publication cutoff to all evidence, forecasts, and market claims. If a historical input is unavailable, state the gap.

## Reproduce the fictional example

```text
Use $equity-research in FOCUSED mode with only the synthetic inputs in
examples/worked-example.md. Recompute the scenario values, margin of
safety, upside, and update arithmetic. Explain why the example is
insufficient for an investment rating. Do not fetch current market data.
```

Expected behavior: reproduce the arithmetic from supplied assumptions and retain the fictional-data limitation. See the [worked example](worked-example.md).
