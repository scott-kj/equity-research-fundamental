# Equity Research

**Version 1.0.0** · A Codex skill for researching public companies from a value investor's perspective.

Start with the business, work from verified financial evidence, and assess what an owner can reasonably earn. The skill connects business quality, sustainable owner earnings, conservative valuation, and protection against permanent capital loss.

It supports a new research report, an earnings-driven update, or a focused question. This repository contains the instructions and reference guides; Codex performs the research using the tools and data available in your session.

## See sample outputs

Explore a complete, linked example for **Example Manufacturing (DEMO)**. The company, financial history, peers, quote, and assumptions are fictional. Ten annual observations and eight quarters illustrate the output format; they are not verified company research.

| Sample | What to look for |
| --- | --- |
| [Research report](examples/DEMO/DEMO_research_20261205.md) | Nine sections connecting business quality, financial evidence, valuation, and risks |
| [HTML dashboard](examples/DEMO/DEMO_dashboard_20261205.html) | The report's figures and conclusions presented through KPIs and 19 chart slots |
| [Financial data](examples/DEMO/DEMO_data_20261205.md) | The inputs, periods, definitions, and assumptions behind the report |
| [Sample reading guide](examples/DEMO/README.md) | How to open the dashboard and follow the example |

GitHub displays HTML source without running the dashboard. [Download the main-branch ZIP](https://github.com/scott-kj/equity-research/archive/refs/heads/main.zip), extract it, and open `examples/DEMO/DEMO_dashboard_20261205.html` in a browser. Alternatively, clone the current examples:

```bash
git clone --branch main --depth 1 https://github.com/scott-kj/equity-research.git equity-research-examples
```

Keep the example files together so their relative links work. The dashboard needs network access for its chart libraries and fonts. These samples were added on `main` after the original `v1.0.0` release; that release tag remains unchanged.

## What the skill does

The skill gives Codex a repeatable research method and rules for handling evidence. It is an instruction package rather than a data service or an automatic stock screener. You supply the question and available sources; Codex resolves the company, retrieves or reads evidence, performs the analysis, and creates the requested files.

Its central questions are practical: What makes the business durable? Do accounting earnings become cash? How much reinvestment is necessary? What assumptions support the value estimate? What could cause permanent capital loss? Business quality and attractiveness at today's price are assessed separately.

Four references divide the work:

| Reference | Responsibility |
| --- | --- |
| [Conventions](references/conventions.md) | Preserve dates, sources, currencies, units, file history, and consistent definitions |
| [Data sourcing](references/data-sourcing.md) | Collect and reconcile statements, market inputs, peers, estimates, and events |
| [Analysis](references/analyst.md) | Interpret evidence, assess the business, model value, and explain contrary evidence |
| [Dashboard](references/dashboard-generator.md) | Present the completed analysis faithfully and check chart/data consistency |

See the [skill guide](docs/skill-guide.md) for what each report section means, how to inspect the outputs, and where judgment remains necessary.

## Quick start

Install the complete repository as a skill folder, then ask Codex:

```text
Use $equity-research to research CLBT. Confirm the exchange and share class,
use the latest available filings and market quote, and save the data,
nine-section research report, and HTML dashboard in my research workspace.
State the analysis cutoff and any missing evidence.
```

Choose the scope that fits the question:

| Mode | Use it for | Default result |
| --- | --- | --- |
| FULL | A new company or a complete research pass | Financial data file, nine-section report, HTML dashboard |
| UPDATE | New earnings, guidance, corporate events, or changed valuation inputs | Incremental data, refreshed report and dashboard, changes summary |
| FOCUSED | Valuation, moat, peers, screening, or another limited question | The requested answer or artifact |

Natural language is enough. Optional `--update` and `--peers T1,T2,T3` wording is accepted as a prompt convention; this repository does not provide a command-line application.

## Install

The repository root is the skill folder: keep `SKILL.md`, `references/`, and `agents/` together. For a new user-level installation, clone the versioned release into the local skills directory.

**macOS / Linux**

```bash
mkdir -p "$HOME/.agents/skills"
git clone --branch v1.0.0 --depth 1 https://github.com/scott-kj/equity-research.git "$HOME/.agents/skills/equity-research"
```

**Windows PowerShell**

```powershell
$skillParent = Join-Path $env:USERPROFILE '.agents\skills'
New-Item -ItemType Directory -Path $skillParent -Force | Out-Null
git clone --branch v1.0.0 --depth 1 https://github.com/scott-kj/equity-research.git (Join-Path $skillParent 'equity-research')
```

These commands expect the destination `equity-research` folder to be absent. For a project-only installation, place the complete skill folder under that project's `.agents/skills/`. You can also ask `$skill-installer` to install this GitHub repository at tag `v1.0.0`. If the skill does not appear, restart Codex. Local discovery and invocation follow the [official skills guide](https://learn.chatgpt.com/docs/build-skills).

## Workflow

```mermaid
flowchart LR
    A[Resolve company and scope] --> B[Collect and verify evidence]
    B --> C[Analyze business and value]
    C --> D[Build requested dashboard]
    C --> E[Reconcile and deliver]
    D --> E
```

The dependency order is **verified data → analysis → dashboard**. Gaps discovered during analysis return to collection before the affected conclusion is finalized. Independent source or peer research can run in parallel; each output has one owner.

A full pass targets ten annual observations, eight standalone quarters, TTM metrics, estimates, at least three suitable peers, and relevant news. Coverage depends on available evidence. Missing data remains visible rather than becoming invented history.

The report covers executive summary, business quality, financial deep dive, cross-statement analysis, peers, valuation, capital allocation, risks, and recommendation summary. It evaluates six moat sources, owner earnings, bear/base/bull valuation, margin of safety, and a pre-mortem. Metrics and valuation methods adapt to the sector.

An update reconstructs the prior report's full dataset and intervening deltas, records new evidence, preserves unaffected content, and saves a new run. Changed report headings receive `[UPDATED]`; a separate summary explains the changes.

See the [detailed workflow](docs/workflow.md), [example prompts](examples/prompts.md), and [worked fictional example](examples/worked-example.md).

## Outputs and requirements

FULL outputs normally use `{TICKER}/{TICKER}_{TYPE}_{YYYYMMDD}.{ext}`. UPDATE outputs add a dated subfolder. Data, research, and changes are Markdown; dashboards are HTML. Existing runs are preserved, including when two runs happen on the same day.

The dashboard has 19 analytical chart slots, KPIs, catalysts, risks, and valuation scenarios. Unsupported slots show an explanation or a justified sector substitute. Its single HTML file loads Chart.js, an annotation plugin, and fonts from external services, so it requires network access by default.

Current research needs access to filings, investor relations, market data, and other relevant sources. Valuation arithmetic needs a calculator or code execution. Browser access supports dashboard rendering checks. The skill includes no paid data subscription, API credentials, or executable research application. The included sample dataset and dashboard demonstrate the output; they do not supply real company data or replace a new research pass.

## Repository map

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill entry point and mode selection |
| [references/conventions.md](references/conventions.md) | Naming, baseline reconstruction, provenance, units, materiality, disclaimer |
| [references/data-sourcing.md](references/data-sourcing.md) | Full and incremental collection |
| [references/analyst.md](references/analyst.md) | Report structure, valuation discipline, sector treatment, updates |
| [references/dashboard-generator.md](references/dashboard-generator.md) | Dashboard specification and verification |
| [agents/openai.yaml](agents/openai.yaml) | Codex display metadata |
| [docs/skill-guide.md](docs/skill-guide.md) | How the skill works and how to read its outputs |
| [examples/DEMO/README.md](examples/DEMO/README.md) | Linked sample report, data, and dashboard |
| [CHANGELOG.md](CHANGELOG.md) | Release history |

## Scope

Research authorization does not authorize trades, publication of research, or messages to third parties. Portfolio accounting, tax, and trade execution are outside the skill's scope.

Outputs are for educational and research purposes. Valuations depend on assumptions and can be wrong; the full report disclaimer is defined in [conventions](references/conventions.md#disclaimer). The worked example uses fictional inputs and is not a company recommendation.
