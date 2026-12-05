# Shared conventions

These conventions apply to the requested equity-research work. Paths in this reference are relative to the chosen output workspace, not the installed skill. The skill contains instructions; company outputs belong in the user's workspace.

## Files and dates

Use the user's local date/time for run naming and state the timezone. Use the exchange's timezone and timestamp for market quotes. An analysis date does not imply the quote was traded that day; on non-trading days identify the latest available session.

| Mode | Default output path |
| --- | --- |
| FULL | `{TICKER}/{TICKER}_{TYPE}_{YYYYMMDD}.{ext}` |
| UPDATE | `{TICKER}/{YYYYMMDD}/{TICKER}_{TYPE}_{YYYYMMDD}.{ext}` |

`TYPE` is `data`, `research`, `dashboard`, or (UPDATE) `changes`. Use Markdown for the first, second, and fourth; HTML for dashboards. Preserve exchange suffixes/share classes when resolving identity; use a safe filename alias if the symbol contains path-reserved characters and record the original symbol.

Resolve all output paths before writing. Never modify or delete a prior run to create a new one. If any proposed output already exists, put the entire new run under `{TICKER}/{YYYYMMDD}/run-HHmmss/`, retaining the dated filenames. If that directory exists, add `-02`, `-03`, etc. until unused. Record `Run generated at` with an ISO timestamp and timezone in each output (an HTML comment is sufficient for dashboards). This distinguishes same-day runs without breaking dated-file discovery.

User-directed repairs of a specific artifact may be performed in place when explicitly requested; ordinary research refreshes preserve history. Do not modify the installed skill or legacy workflow definitions while running company research.

## Resolve an UPDATE baseline

1. Search the ticker directory recursively for `{TICKER}_{TYPE}_YYYYMMDD.ext`, including legacy dated subfolders and collision-run directories. Ignore unrelated tickers and temporary/incomplete outputs.
2. Find the latest usable report by greatest date suffix; for same-date candidates compare embedded run timestamps. If absent, examine report dates and coverage; filesystem modification time is only a hint. Resolve a genuinely ambiguous baseline before claiming changes. Undated legacy files are oldest unless the user explicitly selects one.
3. Treat that report as the anchor. Find its referenced data/dashboard and verify their company, currency, period coverage, and as-of dates. Do not blindly combine independently newest files from different runs. Later verified data can be new input, with its status disclosed.
4. A data file may be a **full snapshot** or an **incremental delta**. Follow predecessor links back to a full dataset, then apply subsequent deltas in chronological order. For older unlinked files, reconstruct from recorded coverage/source dates and document the mapping. Preserve unchanged history; a sourced restatement supersedes the old figure only in the new dataset and is logged.
5. If a data link is missing, recover the needed periods from earlier files or sources. If a dashboard is missing, regenerate it. If no usable report exists, build the missing baseline and say that prior rating/thesis/value comparisons are unavailable. Do not invent baseline values.

Extract prior analysis/data cutoffs, last reported quarter, quote timestamp, rating/conviction, scenario values and valuation date, currency/share basis, model assumptions, thesis, moat, financial health, and risk assessment. Pass the anchor paths and full data-chain paths to dependent phases.

Each new data file starts with company/exchange, mode, run timestamp, data cutoff, `Dataset type: FULL` or `DELTA`, predecessor/full-baseline paths, coverage, reporting currency, trading currency, and units. Links should remain usable relative to the new file. Record corrections separately from newly reported periods.

## Evidence and numerical conventions

- Company filings, investor-relations releases, exchange disclosures, and regulators are primary financial evidence. Use the relevant jurisdiction's filings, not only SEC EDGAR. Official statistical agencies/central banks support macro facts. Yahoo Finance, TradingView, Google Finance, Stock Analysis, and Macrotrends are useful secondary sources; availability varies.
- Retrieve and verify current quotes, filings, estimates, management, and events when making current claims. Historical/as-of work excludes information published after its cutoff. If live retrieval is unavailable, label the result as based on the supplied snapshot rather than current.
- Cross-check revenue, net income, EPS, and FCF against a second reliable source where accessible. If only one is available, identify it and the verification limit. For discrepancies above 5%, retain both values and investigate definitions, period, restatements, and currency before choosing a figure; do not average incompatible facts. Flag smaller differences when they affect the decision.
- Link claims and tables to sources, with fiscal period, publication/filing date, retrieval/as-of date, currency, units, and reported versus adjusted basis. End data files with **Data Quality Notes** containing source URLs, discrepancies, unresolved gaps, and normalization choices. A URL list alone does not establish which number it supports.
- Use reporting currency and millions for statement amounts; per-share values, percentages, ratios, and share counts have explicit separate units. Keep quoted price in trading currency. Translate valuation into that quote's currency and share/ADR basis using sourced FX and the correct conversion ratio before comparing. Do not sum peer amounts across currencies without conversion.
- Missing facts are `N/A` with a reason; economically meaningless ratios are `NM`. Neither is zero. Keep reported facts, derived calculations, estimates, and analyst assumptions visibly distinct. A forecast is not missing historical data filled in.
- Define CapEx as a positive outflow in calculations, so `FCF = OCF - CapEx`; display negative CapEx only when a chart deliberately uses signed flows. Document alternate source sign conventions. Do not add SBC back twice or silently label reported OCF-minus-CapEx as FCFF.
- Sum four non-overlapping standalone quarters for TTM flows. Balance-sheet stocks are point-in-time values. Derive standalone quarters from cumulative YTD periods before summing. Record cash-flow and EPS methodology; split/ADR changes and weighted-average shares can make naive EPS sums inconsistent.
- Percentage-point changes and percent changes are different. Avoid percentage-change claims with zero or nonpositive bases when misleading. CAGR uses elapsed intervals: ten annual observations normally span nine years; a true ten-year CAGR requires an earlier endpoint. Use `NM` where the growth formula is not meaningful.

## Update materiality

The following thresholds prompt review; they do not prohibit corrections or other demonstrably important updates. Compare like periods and state the comparator. Rate changes are absolute differences, percentage changes use a meaningful prior base.

| Trigger | Material threshold |
| --- | --- |
| Revenue growth rate change | More than 3 percentage points |
| Gross/operating/net margin change | More than 50 basis points |
| EPS estimate revision | More than 5% |
| Valuation multiple change | More than 15% |
| Valuation cash-flow base change | More than 5% |
| Margin-of-safety shift | More than 10 percentage points |
| Guidance raised/lowered; new/resolved risk or catalyst | Review whenever present |
| Rating, conviction, or thesis change | Always material |

Use `UNCHANGED`, `MINOR UPDATE`, or `MATERIAL UPDATE` per section in the changes summary, with reasons. Keep status labels outside preserved blocks. Reassess valuation when margins, discount rates, FX, capital structure, dilution, acquisitions/disposals, or other model drivers change materially. Always refresh current share count and the cash/debt bridge when new inputs exist, even if long-term operating assumptions stay the same.

## Disclaimer

Retain the established disclaimer at the end of full research reports and dashboards. Focused chat answers need not repeat the entire report footer.

> **IMPORTANT DISCLAIMER**: This analysis is for educational and research purposes only. It is not financial advice. The intrinsic value estimates are based on assumptions that may prove incorrect. All investments carry risk of permanent capital loss. Past performance does not guarantee future results. Consult qualified financial professionals before making investment decisions. Always do your own due diligence.
