---
name: equity-research
description: Research and value public companies using a value-investing framework, or refresh existing equity research after earnings or other events. Use for company research, intrinsic value and margin-of-safety analysis, moat assessment, peer comparisons, and research dashboards. Supports full reports and focused questions; excludes portfolio accounting, tax, and trade execution.
metadata:
  version: "1.0.0"
---

# Equity Research

Adapted for Codex from the investment workspace's equity-research skill and companion workflows. Preserve the owner's perspective: business quality, sustainable owner earnings, conservative valuation, and protection against permanent capital loss.

Read [references/conventions.md](references/conventions.md) first. It owns file naming, baseline resolution, provenance, materiality, and the report disclaimer. Other references are loaded only for the work being performed.

## Choose scope and mode

- Resolve the company, ticker, exchange/share class, workspace, and requested deliverables from the request and existing context. Ask only if a material ambiguity remains. Accept natural language and optional `--update` or `--peers T1,T2,T3`; literal flags are not required.
- **FULL:** a new or explicitly complete research pass. Default deliverables are a financial data file, a nine-section research report, and an HTML dashboard.
- **UPDATE:** refresh existing research. Find a coherent prior report and its data history before collecting new information. If no usable report exists, explain that a baseline must be built; reuse verified data and produce the requested research without claiming an incremental comparison.
- **FOCUSED:** answer the requested valuation, moat, peer, screening, or other limited question. Use only the relevant parts of this skill; do not create the full artifact set unless requested.
- Honor explicit language, format, peer list, destination, and data-cutoff choices. Research authorization does not authorize trades, publication, or messages to third parties.

## Execute the research

Keep the dependency order **verified data -> analysis -> dashboard**. Collection and interpretation are distinct responsibilities, but a discovered evidence gap can return to collection before the affected conclusion is finalized. Complete the collection pass with explicit coverage gaps; do not invent facts to meet a template.

When delegation is useful, give each agent the relevant reference, mode, company, cutoff, exact input/output paths, and baseline context. Parallelize independent sources, peers, or review; finish and reconcile required inputs before dependent analysis. Assign one owner per output. Codex may perform any phase itself when delegation is unavailable or unnecessary.

### Data collection

Read [references/data-sourcing.md](references/data-sourcing.md). For FULL, target ten annual observations, the latest eight standalone quarters, TTM flow metrics, key statistics, analyst estimates, at least three relevant peers, and material macro/news context. Use current sources for current claims and a stated cutoff for historical work. Record limitations when the business has less history or reliable data is unavailable.

For UPDATE, load the full historical baseline and intervening deltas. Collect new releases, restatements, current quotes/multiples, estimates, guidance, corporate actions, and relevant news. Write a delta file with explicit links to its inputs; do not re-collect unchanged history. Refresh peer snapshots when needed for a current comparison, or label their dates visibly.

### Analysis

Read [references/analyst.md](references/analyst.md). FULL reports retain the established nine sections: executive summary; business quality; financial deep dive; cross-statement analysis; peers; valuation; capital allocation; risks; recommendation summary. Include the six moat sources, scenario valuation and margin of safety, owner earnings, evidence-based risks, and pre-mortem. Adapt metrics and valuation to the sector.

For UPDATE, start with a copy of the prior report. Refresh dates, market data, executive/recommendation summaries, rolling quarterly data, and current valuation metrics. Change other content only when new evidence or a correction warrants it. Preserve unaffected blocks verbatim, mark changed headings `[UPDATED]`, and put section status and reasons in a separate changes summary. Reassess affected valuation inputs; unchanged growth assumptions do not excuse stale share counts, cash, debt, or FX.

### Dashboard

When requested or part of FULL/UPDATE's default deliverables, read [references/dashboard-generator.md](references/dashboard-generator.md). Generate one HTML file with the established 19 chart slots, analytical insights, KPIs, catalysts, risks, and scenario thesis. Use only the verified data and report. Default CDN dependencies require network access.

For UPDATE, preserve the prior dashboard's styling, structure, canvas IDs, and unaffected content. Refresh every affected metric, chart, annotation, and insight. Build a new dashboard if none exists; disclose that regeneration. Repair demonstrated rendering defects without treating an update as permission for redesign.

## Verify and deliver

- Reconcile the report and dashboard with source data, currencies, dates, scenario calculations, and share basis. Confirm margin of safety and upside use their different denominators.
- Check coverage and identify any unavailable data, inapplicable methods, or stale snapshots. Three suitable valuation perspectives are a FULL target, not grounds to fabricate inputs or force an unsuitable model.
- For UPDATE, inspect the diff: unaffected blocks and prior files remain unchanged; the changes summary identifies added periods, corrections, and rating/value/thesis changes. Recheck affected arithmetic.
- Check dashboard arrays, missing-data treatment, and rendering as specified in its reference. Do not claim browser verification unless it ran.
- Link the completed artifacts. Report the rating (or insufficient evidence), base-case value and currency, margin of safety, quote date, and material limitations. For UPDATE, lead with what changed. Do not describe a limited or blocked analysis as complete.

Example requests: `Use $equity-research to research CLBT`; `Update ONON after the latest earnings`; `Compare HSBC and OCBC's valuation without building a dashboard`.
