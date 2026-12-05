# Equity Research Dashboard

Read [conventions.md](conventions.md) for artifact paths, dates, units, and the report disclaimer. Use this reference when a dashboard is requested or included in a full research run.

## Inputs and evidence boundary

- FULL: verified data file, completed research report, and the assigned new HTML output path.
- UPDATE: those inputs plus the prior dashboard, the baseline data and intervening updates needed to reconstruct history, and the new output path.
- Use the supplied files for all figures, ratings, assumptions, conclusions, and news. Carry their period labels, currency, sources, and as-of dates into the dashboard.
- Return material data gaps or contradictions to sourcing/analysis before presenting a conclusion. Do not fetch new facts or create a valuation within the dashboard phase.
- Save to the assigned new path; preserve the prior dashboard. A temporary localhost preview server is acceptable; do not publish, externally host, or upload the artifact merely to preview it.

## Delivery and visual defaults

Produce one HTML file with inline application CSS, JavaScript, and data. Load Chart.js v4 and a compatible chartjs-plugin-annotation version from a CDN; use Prompt from Google Fonts with a sans-serif fallback. Pin compatible library versions for a new dashboard. The file needs network access for these dependencies and is not an offline bundle.

Use a white background, soft pastel accents, rounded cards, restrained shadows, and responsive grids. Preserve the following palette for a new dashboard unless the user specifies another design:

```css
:root {
  --primary: #ffffff;
  --secondary: #9BCEC1;
  --accent: #FFB6A6;
  --bg: #FFFFFF;
  --card-bg: #FFFFFF;
  --card-alt: #F8F9FA;
  --border: #E8E8E8;
  --text: #2D3748;
  --text-secondary: #718096;
  --text-muted: #A0AEC0;
  --buy: #48BB78;
  --sell: #FC8181;
  --neutral: #F6AD55;
}
.chart-card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 22px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, .06);
}
.chart-container {
  position: relative;
  height: clamp(250px, 40vh, 350px);
  width: 100%;
}
.chart-container.tall {
  height: clamp(300px, 50vh, 400px);
}
.chart-insight {
  margin-top: 14px;
  padding-top: 10px;
  border-top: 1px solid var(--border);
  color: var(--text-secondary);
  font-size: .9rem;
  line-height: 1.6;
}
```

Every canvas belongs inside a `.chart-container` with an explicit height and relative positioning. This prevents uncontrolled resizing when `maintainAspectRatio: false`. Each card contains a title, a subtitle stating periods and units, the chart or a visible unavailable-data explanation, and a `.chart-insight` paragraph.

Use `responsive: true`, `maintainAspectRatio: false`, Prompt defaults, and currency/percentage-aware tooltips. Label dual axes explicitly. Use annotation reference lines only where the input research supports the threshold. Ensure text remains readable against the selected backgrounds; communicate risk and rating with words as well as color.

## Page layout

1. **Header:** `.dashboard-header` with `linear-gradient(135deg, #2D3748 0%, #1a2535 50%, #0f1623 100%)`, company name, ticker/exchange, a short profile, analysis date, quote as-of date, current price, rating, base intrinsic value, and upside/downside. Keep margin of safety separately labeled when displayed.
2. **KPI row:** nine `.kpi-item` cards for market cap, revenue TTM, FCF margin, gross margin, net cash/debt, forward P/E, P/FCF, next earnings date, and analyst mean target. ARR may supplement revenue only when separately sourced and clearly labeled. Use sector equivalents where justified below.
3. **Charts:** five groups with `.section-title` and responsive `.charts-grid`, using the 19 slots below.
4. **News and catalysts:** dated `.news-card` entries with event tag, linked source, headline, concise thesis impact grounded in the research, and POSITIVE / NEUTRAL / NEGATIVE text. Include only consequential items supported by the inputs.
5. **Risk table:** Risk Factor, Likelihood, Impact, Severity, and Mitigation, reflecting the report's judgments.
6. **Thesis summary:** bull, base, and bear cases, followed by the report's one-sentence thesis.
7. **Footer:** analysis/data dates, linked sources, and the standard disclaimer from conventions.

Preserve the report's exact rating label, including STRONG BUY or AVOID; do not silently compress it to BUY/HOLD/SELL. Analyst price targets and the researcher's intrinsic values must remain distinct.

## Chart slots

Default annual history is ten available observations and quarterly history is the latest eight available quarters. State shorter coverage. Do not mix annual and TTM observations without distinct labels.

| # | Group / chart | Default presentation |
|---|---|---|
| 1 | Income: annual revenue and income | Revenue bars plus net or operating income line; label both axes |
| 2 | Income: diluted EPS | Annual bars, reporting currency per share |
| 3 | Income: annual profit margins | Gross, operating, and net margin lines |
| 4 | Income: quarterly revenue | Revenue bars and YoY growth line with separate percentage axis |
| 5 | Income: quarterly margins | Gross and net margin lines |
| 6 | Balance sheet: overview | Annual grouped assets, liabilities, and equity bars |
| 7 | Balance sheet: liquidity | Current ratio trend; 1.0 reference where meaningful |
| 8 | Balance sheet: cash versus debt | Quarterly cash/investments and total debt grouped bars |
| 9 | Balance sheet: assets composition | Latest-year doughnut of non-overlapping categories reconciled to total assets |
| 10 | Cash flow: annual cash generation | OCF and negative CapEx bars with FCF; use one consistent sign convention |
| 11 | Cash flow: FCF margin | Annual FCF/revenue percentage line |
| 12 | Returns: capital efficiency | Latest ROE, ROA, ROIC; compare each only to an economically appropriate benchmark |
| 13 | Valuation: scenarios | Bear/base/bull per-share values and current-price reference; name the valuation method actually used |
| 14 | Valuation: multiples | Horizontal P/FCF, forward P/E, P/S, P/B, EV/revenue bars; tall container |
| 15 | Peers: growth | Comparable-period revenue YoY growth bars |
| 16 | Peers: profitability | Gross, operating, and FCF margin grouped bars |
| 17 | Peers: forward earnings multiple | Forward P/E bars using comparable forecast periods |
| 18 | Peers: financial health | Current ratio and debt/equity grouped bars where appropriate |
| 19 | Street expectations | Low/mean/high targets plus current price; show recommendation counts separately if available |

For every slot, write a two- or three-sentence `.chart-insight` that explains the business implication or valuation sensitivity supported by the report. Cite specific periods and figures when useful; explain limitations rather than inventing a trend.

## Sector substitutions and missing data

Keep 19 analytical slots for the standard full dashboard, but do not force inappropriate industrial-company metrics on other sectors. Follow the sector treatment already justified in the research and explicitly name substitutions in titles and subtitles.

For banks, examples include NIM and cost-to-income for operating margins; regulatory liquidity/capital ratios for current ratio; loans/deposits for cash/debt; distributable earnings/dividends for conventional FCF; ROE versus cost of equity for ROIC; and DDM/residual-income scenarios for an industrial DCF. Preserve reported definitions such as transitional versus fully phased-in CET1. Use the same sector definitions for peers.

Do not make a new sector modeling choice only to fill a chart. If the report lacks an appropriate replacement, return the issue to analysis or retain the slot with an explanation.

- Represent missing numerical observations as JavaScript `null`, with `spanGaps: false` for lines. Never replace missing data with zero, interpolate it silently, or insert demo values.
- Display `N/A` for unavailable data and `NM` for a ratio that is not meaningful, following the research. Keep both out of numeric bars and calculations.
- If a whole series/slot is unavailable, show a readable explanation and preserve its card; do not draw a fake or empty-looking result without context.
- Keep labels and every corresponding data array aligned, including null entries. Filter invalid values when determining scales, summaries, and tooltips.
- Use actual observation dates and forecast periods. Do not label a historical peer metric or stale analyst target as current.
- Display negative values honestly; do not use doughnuts for negative or overlapping asset categories.

## UPDATE procedure

Start from a copy of the prior dashboard. Preserve CSS, layout, canvas IDs, chart configuration, and unaffected content. Repair a demonstrated rendering defect only as necessary, and disclose the repair; an update does not otherwise authorize redesign.

1. Reconcile the prior dashboard against its baseline, then use the new verified data and completed report to identify every affected value and conclusion.
2. Refresh header dates, quote, rating, intrinsic values, upside/downside, KPI row, analyst targets, and source dates when fresh inputs exist. Mark unavailable/stale fields rather than implying they were refreshed.
3. Roll quarterly windows forward by actual new quarters, retaining the latest eight available quarters. Extend annual histories only when a new full fiscal year is reported; label TTM separately. Apply sourced restatements with an explanatory note.
4. Refresh every affected chart, including balance-sheet overview, liquidity, asset composition, and returns (6, 7, 9, 12). Updating only the revenue and cash-flow arrays leaves these charts stale.
5. Update scenario values when analysis revises them and the current-price reference whenever price changes. Keep scenario assumptions unchanged when the report does. Refresh all affected peer and analyst-target series from verified inputs.
6. Rewrite insights only where data, reference prices, assumptions, or the report's interpretation changed. Preserve other insight text verbatim.
7. Replace outdated routine news, retain still-active significant catalysts, and update risk/thesis content only in line with the report. Identify the prior analysis date and source file in the footer.
8. Save to the new output path and verify that the prior file is untouched.

## Verification before delivery

- Reconcile price, rating, per-share value, MoS/upside, KPI values, dates, units, peer periods, and scenarios against the completed research. Verify arithmetic used for display separately from formatting.
- Check all 19 slots, unique canvas IDs/bindings, fixed-height wrappers, source links, insight text, disclaimer, valid finite numbers/nulls, and array/label lengths. Confirm charts never treat `N/A` or `NM` as zero.
- If a browser tool is available, open the local file and inspect desktop and narrow layouts, library loading, chart visibility, tooltips, text clipping, scrolling, and console errors. Repair material defects and recheck the affected views.
- If browser inspection is unavailable, perform the structural/data checks and explicitly state that rendering was not verified. Do not report a successful visual check from file existence alone.
- For UPDATE, inspect the diff: changes should track new evidence or necessary repairs, unchanged text/design should remain stable, and historical files must remain intact.
