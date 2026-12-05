# Research workflow

The [skill entrypoint](../SKILL.md) selects the scope and coordinates the work. Its central dependency is **verified data → analysis → dashboard**. Collection establishes facts; analysis interprets them; the dashboard presents the completed research. A gap discovered later returns to the phase that can resolve it.

```mermaid
flowchart TD
    A[Resolve company, security, cutoff, and deliverables] --> B{Choose mode}
    B -->|FULL| C[Collect and reconcile financial evidence]
    B -->|UPDATE| D[Resolve prior report and reconstruct its data chain]
    D --> E[Collect new evidence and write a delta]
    E --> F[Analyze verified data]
    C --> F
    B -->|FOCUSED| G[Collect evidence for the requested question]
    G --> F
    F --> H{Dashboard requested or included?}
    H -->|Yes| I[Build or update dashboard from data and report]
    H -->|No| J[Verify and deliver]
    I --> J
    F -. Evidence gap .-> C
```

## Choose a mode

| Mode | Use it for | Default result |
| --- | --- | --- |
| FULL | A new company or an explicitly complete research pass | Financial data, nine-section report, and HTML dashboard |
| UPDATE | Earnings, revised guidance, corporate actions, or other changes to existing research | Incremental data, updated report/dashboard, and changes summary |
| FOCUSED | A limited valuation, moat, peer, or screening question | The requested answer or artifact |

Natural language is sufficient; flags such as `--update` and `--peers` are optional. Explicit instructions about language, cutoff, destination, peers, or deliverables take precedence over defaults. A memo-only update remains a memo-only task.

## 1. Resolve the research inputs

Identify the company, exchange, security/share class, reporting currency, trading currency, fiscal calendar, and requested cutoff. Resolve output paths before writing. For historical research, exclude information published after that cutoff.

Read [shared conventions](../references/conventions.md) first. Company outputs belong in the selected workspace, outside the installed skill. Default paths are:

| Mode | Path |
| --- | --- |
| FULL | `{TICKER}/{TICKER}_{TYPE}_{YYYYMMDD}.{ext}` |
| UPDATE | `{TICKER}/{YYYYMMDD}/{TICKER}_{TYPE}_{YYYYMMDD}.{ext}` |

Types are `data`, `research`, `dashboard`, and, for updates, `changes`. Data, research, and changes use Markdown; dashboards use HTML. If a proposed output already exists, place the whole new run in an unused dated `run-HHmmss` subdirectory. Record the run timestamp and timezone. Preserve earlier runs.

## 2. Collect verified evidence

Follow [data sourcing](../references/data-sourcing.md). Begin with filings, investor-relations releases, regulators, and exchanges. Use reliable secondary sources for discovery, gaps, market data, and corroboration. Link figures to their sources and record fiscal period, publication date, retrieval/as-of date, currency, units, and accounting basis.

A full pass targets ten completed annual observations, eight standalone quarters, TTM flows, estimates and guidance, relevant news, and at least three defensible peers. These are coverage targets: shorter histories, inaccessible sources, or unsuitable peers require explicit limitations. Missing data is `N/A`; economically meaningless ratios are `NM`. Neither becomes zero.

Reconcile cumulative versus standalone periods, restatements, cash-flow signs, share/ADR basis, and FX. Keep facts, derived calculations, consensus estimates, and analytical assumptions distinguishable.

## 3. Analyze the business and value

Follow the [analysis reference](../references/analyst.md). A full report covers executive summary, business quality, financial deep dive, cross-statement analysis, peers, valuation, capital allocation, risks, and recommendation summary.

Assess all six moat sources, sustainable owner earnings, downside scenarios, and a pre-mortem. Aim for three suitable valuation perspectives without forcing unsupported methods. Recompute scenario values and distinguish margin of safety from upside. A conclusion may be `INSUFFICIENT EVIDENCE`.

Adapt consistently to the sector. For example, bank research can use capital adequacy, asset quality, distributable earnings, and residual-income valuation where industrial FCF or leverage ratios are inappropriate. Carry the same definitions into peer comparisons and charts.

## 4. Build the dashboard

Follow the [dashboard reference](../references/dashboard-generator.md) using only verified data and the completed report. The standard dashboard retains 19 analytical slots, nine KPIs, chart insights, catalysts, risks, and scenarios. Show an explanation for unavailable slots or use sector substitutions justified in the report.

The deliverable is one HTML file with inline application code and data. Its default chart libraries and fonts load externally, so network access is required.

## Updates preserve an auditable history

Anchor an update to a coherent prior report, then follow its data links back to a full snapshot and apply intervening deltas in order. A recently modified file is not automatically the correct baseline. Log new periods, backfills, and corrections separately.

Copy the prior report and dashboard into new paths. Refresh current market inputs, rolling periods, affected calculations, and conclusions. Preserve unaffected blocks, styling, and chart IDs; mark changed report headings `[UPDATED]`. A separate changes summary explains section status, model changes, and thesis changes. If no usable report exists, build a baseline and disclose that incremental comparisons are unavailable.

## Verify and deliver

Reconcile source data, report, and dashboard for arithmetic, dates, currencies, share basis, and scenario values. Check coverage gaps, source traceability, chart arrays, missing-data handling, and update diffs. Inspect dashboard rendering when browser tools are available; otherwise state that rendering was not verified.

Deliver artifact links with the supported rating, base-case value and currency, margin of safety, quote date, and material limitations. Updates lead with what changed. Full reports and dashboards retain the disclaimer specified in the conventions.
