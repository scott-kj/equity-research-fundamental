# Data Sourcing

Read [conventions.md](conventions.md) first. Collect and reconcile facts; leave valuation, ratings, and investment conclusions to analysis. Use the assigned mode, company identity, peer list, input files, and absolute output path.

## Source and period discipline

- Start with company filings, investor relations releases, annual reports, and the relevant securities regulator or exchange. Prefer the latest restated comparative figures and preserve the original figures in prior artifacts.
- Use Yahoo Finance, TradingView, Google Finance, Stock Analysis, Macrotrends, and other reliable aggregators for discovery, historical gaps, quotes, estimates, and cross-checks. Resolve disagreements against the underlying filing rather than choosing a convenient number.
- Cross-check revenue, net income, EPS, and FCF against a second source where accessible. Record unavailable corroboration, each unresolved difference, and the reason for the selected value; apply the discrepancy rules in conventions.
- Record fiscal period start/end, publication date, retrieval date, currency, units, accounting basis, and source URL beside tables or through source IDs. Distinguish reported GAAP/IFRS, company-adjusted, consensus, and calculated values.
- Annual coverage targets the latest 10 completed fiscal years; quarterly coverage targets the latest 8 reported quarters. A recent IPO or different reporting frequency is a documented limitation, never a reason to invent history.
- Obtain earlier year-ago comparators when needed: displaying YoY growth for all 8 quarters can require 12 quarters of underlying observations. Keep supplementary comparator data separate from the displayed rolling window.
- Convert cumulative flows to standalone quarters only from compatible same-fiscal-year figures: Q2 = H1 minus Q1; Q3 = nine months minus H1; Q4 = FY minus nine months. Label derivations and retain their inputs. Do not subtract cumulative EPS or average share counts to manufacture quarterly EPS or shares.
- Build TTM flows from four non-overlapping standalone quarters, or a reconciled FY + current YTD minus prior comparable YTD bridge. Show the covered dates. Never sum balance-sheet snapshots or average ratios to create TTM ratios.
- For TTM EPS, identify whether the figure is reported, a sum of comparable split-adjusted quarterly EPS, or a calculation from attributable earnings and an appropriate diluted share basis. Do not silently mix those methods.
- Keep historical statements in reporting currency and millions, except per-share figures, ratios, and percentages. Record quote currency, quote time, exchange, share class, ADR ratio, and any FX conversion used to reconcile per-share valuation or peer amounts.
- Use `N/A` with a reason for missing or inapplicable observations; distinguish it from zero. Use `NM` for a ratio that is not economically meaningful, such as P/E on nonpositive earnings. Preserve actual negative earnings and cash flow.
- Derived values are allowed when inputs and formulas are traceable. Define CapEx as a positive outflow amount for `FCF = OCF - CapEx`; retain the reported sign in source notes. Explain any broader company-defined FCF adjustment.

## FULL: collection checklist

Collect available applicable fields below. Explicitly identify unsupported fields and meaningful sector substitutions rather than silently dropping them.

### Company identity and operating context

Company name, ticker, exchange, security/share class, reporting and trading currencies, fiscal year-end, sector/subsector, business model and revenue segments, headquarters, founded year, employee count, CEO and tenure. Collect evidence needed to assess customer/supplier concentration, market position, governance, insider ownership, incentives, and capital allocation.

### Financial statements

| Dataset | Fields |
| --- | --- |
| Income statement: annual, quarterly, TTM | Revenue; COGS; gross profit; R&D; SG&A; total operating expenses; EBITDA with definition/reconciliation; EBIT; interest expense; pretax income; tax expense; net income and income attributable to common shareholders; basic/diluted EPS; basic/diluted weighted-average shares; gross, operating, and net margins. |
| Balance sheet: annual and quarterly snapshots | Cash and equivalents; short-term investments; receivables; inventory; current assets; net PP&E; goodwill; other intangibles; total assets; payables; short-term debt; current portion of long-term debt; current liabilities; noncurrent debt; total liabilities; retained earnings; common/total equity; noncontrolling interests where relevant. |
| Cash flow: annual, quarterly, TTM | Net income; D&A; SBC; working-capital changes; OCF; CapEx; acquisitions/disposals; investing cash flow; dividends paid; repurchases and issuances separately; debt issuance and repayment separately; financing cash flow; calculated FCF. |

Reconcile assets to liabilities plus equity, cash changes to the cash-flow statement including FX/other adjustments, and net income to the relevant statement basis. Avoid double-counting debt categories or including goodwill within both goodwill and other intangibles. Capture debt maturities, leases, pension obligations, and other material claims needed for valuation and risk work.

### Statistics and supporting inputs

| Category | Fields |
| --- | --- |
| Valuation | Trailing/forward P/E, P/B, P/S, P/FCF, EV/EBITDA, EV/revenue, PEG when meaningful; historical multiples with dated prices and consistent earnings basis. |
| Profitability | Gross/operating/net/FCF margins, ROE, ROA, ROIC; underlying average balance inputs, tax rate, and invested-capital definition for calculated returns. |
| Leverage/liquidity | Debt/equity, debt/EBITDA, current/quick ratios, interest coverage, total debt, net cash/debt; distinguish restricted from available cash. |
| Efficiency | Asset/inventory turnover, DSO, DPO, and working-capital drivers. |
| Distributions | Dividend yield, payout ratio, dividend-growth history, buyback yield, share-count changes, SBC dilution, authorized versus executed repurchases. |
| Market data | Price and timestamp, market cap, enterprise value and bridge inputs, current shares outstanding, 52-week high/low, beta and period, average volume (10-day/3-month), institutional/insider ownership, short interest and date, 52-week return. |
| Dashboard/valuation inputs | Next earnings date and confirmed/estimated status; sourced ARR if relevant (never relabel revenue as ARR); maintenance versus growth CapEx disclosures; historical and current capital costs or assumptions supplied for analysis. |

For banks/insurers or other specialized businesses, collect the relevant regulatory capital, liquidity, asset-quality, underwriting, or operating measures. Keep the chosen definitions and period basis visible; do not force industrial FCF or current-ratio metrics onto businesses where they are inapplicable.

### Estimates, guidance, and events

- Consensus revenue and EPS for explicit fiscal years (current/next), analyst count, estimate date, and GAAP/adjusted basis; avoid comparing a rolling "current year" label across different fiscal years.
- Analyst price targets (low/mean/high), target horizon, quote currency, count, and recommendation distribution (Strong Buy/Buy/Hold/Sell/Strong Sell). Keep these separate from the researcher's valuation and rating.
- Latest earnings release/call, management revenue/EPS/margin guidance, prior guidance, and key management/Q&A statements with attribution. For beats/misses, obtain consensus recorded before the release; current consensus is not a substitute.
- Relevant GDP, inflation, policy rates, industry trends, regulation, competitive changes, and technology developments. Prefer official statistical agencies, central banks, World Bank, IMF, and FRED for macro series; record observation and release dates.
- The 5-10 most significant recent company/industry news items, or fewer when fewer exist: event date, publication date, headline, concise factual summary, source link, and relevant business exposure. Any POSITIVE/NEGATIVE/NEUTRAL thesis-impact tags are analytical judgments, not sourced facts; obtain them during analysis.

### Peer set

Honor explicit peers; otherwise identify at least three relevant listed competitors and explain comparability by business mix, geography, scale, and reporting basis. If fewer defensible peers exist, state the limitation.

For each peer collect company/ticker/exchange, market cap, TTM revenue/net income/FCF, revenue/EPS/FCF growth, gross/operating/net/FCF margins, ROE/ROA/ROIC, trailing/forward P/E, P/B, P/S, EV/EBITDA, P/FCF, debt/equity, current ratio, interest coverage, dividend yield/payout ratio, beta, and 52-week return, where applicable.

Record individual price and financial as-of dates. Normalize absolute peer amounts into a disclosed comparison currency when necessary; ratios still require comparable definitions and periods. Label stale or differently dated data. A median of the selected peers is a **peer median**, not an industry-wide median.

## FULL output

Write the assigned dated data file with these sections:

1. Run metadata: company/security identity, mode, collection cutoff, fiscal calendar, currencies/units, and coverage achieved.
2. Company Profile and Peer Companies Identified.
3. Income Statement: Annual + TTM, then Quarterly.
4. Balance Sheet: Annual, then Quarterly.
5. Cash Flow: Annual + TTM, then Quarterly.
6. Key Statistics & Ratios, including formulas and underlying periods.
7. Analyst Estimates, Guidance, and Earnings Call Facts.
8. Peer Comparison Data with dates and definitions.
9. Macro-Economic & News Summary with linked sources.
10. Data Quality Notes: source register, reconciliations, discrepancies, missing/inapplicable fields, restatements, and collection limitations.

Use metric rows and dated period columns for financial tables. Attach sources at table/row level; a source list alone must not leave figures untraceable.

## UPDATE: incremental collection

Follow the baseline-chain rules in [conventions.md](conventions.md). Read the prior report and reconstruct its data from the latest compatible full dataset plus subsequent incremental files; the latest data file may contain only one quarter.

The new file records changes, not a re-created history. Identify the full baseline and ordered incremental input paths in its metadata so another run can reconstruct the dataset. Use that reconstructed history to compute rolling 8-quarter tables, YoY comparators, and TTM metrics downstream.

Collect information released since the baseline cutoff, including restatements of older periods. Refresh current market data and estimates even when no new quarter exists. Retrieve missing historical inputs only when required to close a known gap; label these as backfills rather than newly reported periods.

| Update area | Collect and record |
| --- | --- |
| New periods | Newly released quarterly/annual statement fields from the FULL checklist, fiscal end dates, release dates, standalone/YTD basis, same-period prior-year comparators, and explicit new-quarter list. |
| Balance sheet | Latest snapshot, prior comparable snapshot, cash/investments/debt/equity and relevant sector ratios; new maturities or changes in capital structure. |
| Cash flow | New standalone flows, OCF/CapEx/FCF/dividends/buybacks/SBC, and reconciled TTM values with inputs from the baseline chain. |
| Market snapshot | Updated price/time, market cap, EV, current shares, current multiples, dividend/buyback yields, 52-week range, ownership/short-interest dates, and next earnings date. |
| Estimates/guidance | Current versus prior estimates for the same fiscal period and basis, analyst targets/counts, new guidance versus prior guidance, and latest earnings-call statements. |
| Corporate actions | Dividend declarations, executed/authorized buybacks, M&A/disposals, equity/debt offerings, leadership changes, partnerships, product launches, and regulatory/legal events. |
| News/macro | Material new developments and resolved earlier events; keep both event and publication dates. Avoid padding the list with old routine news. |
| Peers | Refresh affected/current peer metrics needed for the requested comparison; reuse unchanged history with its original as-of date. Never present old peer values as current. |

For each changed key metric show prior value/date, updated value/date, absolute change, and relative change where meaningful. Use percentage points or basis points for rate differences. With a zero or negative baseline, show the absolute change and explain why a conventional percentage growth figure is not meaningful.

If no new quarter is available, say so; do not append a duplicate quarter or refresh historical data merely to make the update appear substantive. If a source is inaccessible, retain the last verified value with its date or use `N/A`; do not imply a successful refresh.

## UPDATE output and handoff

Use these sections in the assigned incremental data file:

1. Metadata: baseline report, full baseline and intervening data files, prior/current cutoffs, new quarters/years, backfills, and restatements.
2. Updated Market Data with prior/current/delta columns.
3. New Financial Results and Latest Balance Sheet; include clearly labeled TTM calculations derived using prior data.
4. Updated Analyst Estimates and Earnings Call/Guidance Facts.
5. Corporate Actions, News, and Macro/Industry Updates.
6. Peer Updates or the unchanged peer snapshot dates.
7. Data Quality Notes and source register, including inaccessible sources and unresolved gaps.

Before handing off, reconcile the collected data, check units and period ordering, and identify any facts needed by analysis or the dashboard that remain unavailable. Hand off the new file **and** the resolved baseline-chain paths. The analyst must be able to reproduce the rolling metrics without sourcing silently from memory.
