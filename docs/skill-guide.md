# Understanding the Equity Research skill

The skill turns a research request into an organized chain of evidence, interpretation, and presentation. [SKILL.md](../SKILL.md) selects the scope and routes Codex to the relevant references. The reference files contain the detailed rules; this guide explains what those rules produce and how to read the result.

## Start with the question

| Your question | Suitable mode | What changes in the work |
| --- | --- | --- |
| “Do a complete research pass on this company.” | FULL | Collect a broad dataset, write all nine report sections, and build a dashboard |
| “What changed after earnings?” | UPDATE | Reconstruct the previous research, collect new evidence, and explain the differences |
| “Is the moat defensible?” | FOCUSED | Examine the business and contrary evidence without creating unrelated artifacts |
| “What assumptions support this valuation?” | FOCUSED | Check the relevant cash-flow claim, assumptions, share basis, and sensitivity |
| “How does it compare with these peers?” | FOCUSED | Normalize the selected comparison and explain comparability limits |

Scope is flexible. You can request a memo-only update, specify peers, choose an output language or folder, or set a historical cutoff. A company name can be ambiguous, so the security, exchange, and share class matter before any price comparison.

## How the parts work together

The [conventions](../references/conventions.md) apply throughout: they define output naming, timestamps, evidence attribution, currencies, missing data, and how previous runs are preserved. The [data-sourcing guide](../references/data-sourcing.md) determines what to collect. The [analysis guide](../references/analyst.md) turns the dataset into a report. The [dashboard guide](../references/dashboard-generator.md) turns that report into a visual summary.

| Artifact | What belongs in it | How it connects to the next step |
| --- | --- | --- |
| Data file | Financial observations, source attribution, dates, definitions, calculations, estimates, and gaps | The analyst can trace each material input to evidence |
| Research report | Interpretation, valuation assumptions, competing explanations, risks, and a supported conclusion | The dashboard inherits its figures, rating, scenarios, and conclusions |
| HTML dashboard | Charts, KPIs, insights, catalysts, and risks drawn from the completed inputs | Readers can inspect the argument visually and follow links back to the report/data |
| Changes summary, for UPDATE | Before/after values, changed sections, reasons, and thesis status | Readers can understand the new conclusion without guessing which inputs moved |

The dashboard does not introduce a new valuation or fetch facts that never entered the research. If a chart exposes a missing input, the work returns to sourcing or analysis. Independent peer/source collection can run in parallel, but dependent outputs wait until the inputs are reconciled.

## Reading the nine-section report

| Section | The question it should answer |
| --- | --- |
| 1. Executive summary | What is the conclusion, at what quote and cutoff, and what would the market need to be mispricing? |
| 2. Business quality | How does the business earn money, and what protects those earnings? |
| 3. Financial deep dive | What do growth, margins, the balance sheet, cash generation, and returns on capital show? |
| 4. Cross-statement analysis | Do the statements tell a coherent story, including working capital, reinvestment, and dilution? |
| 5. Peers | How does the company compare on a consistent period, accounting basis, and business mix? |
| 6. Valuation | Which assumptions drive bear/base/bull values, and how sensitive are those values? |
| 7. Capital allocation | Has management deployed retained earnings, debt, acquisitions, dividends, and repurchases well? |
| 8. Risks | What could break the thesis, and what evidence would reveal the problem? |
| 9. Recommendation summary | What is the supported conclusion, its limits, and the thesis worth monitoring? |

Business quality covers six possible moat sources: brand, switching costs, network effects, cost advantages, intangible assets, and efficient scale. Their presence is argued from evidence and counterevidence. A recognizable brand alone does not establish pricing power or durability.

Valuation aims for three suitable perspectives, such as scenario DCF, normalized earnings power, and comparable multiples. These are targets, not permission to force an unsuitable model. Banks, insurers, REITs, and other specialized businesses need metrics and valuation approaches suited to their economics.

Two percentage measures deserve a deliberate check. For price `P` and positive value `V`, margin of safety is `(V - P) / V`; upside is `(V - P) / P`. A value of 40 against a price of 30 gives a 25% margin of safety and 33.33% upside. The [small worked example](../examples/worked-example.md) walks through those calculations and a dilution update.

## Reading the dashboard

The dashboard places the quote, rating, value, and dates near the top, followed by nine KPIs and 19 analytical chart slots. The groups cover income, balance sheet, cash generation and returns, valuation, peers, and analyst expectations. Insights beneath the charts explain the implication and limitation of the figure rather than merely repeating its title.

Slots are part of a consistent reading structure. An unavailable observation is not zero: a chart uses gaps or a visible explanation. An inappropriate industrial metric can be replaced with a sector measure already justified in the report. Analyst targets remain separate from the researcher's intrinsic-value scenarios.

Open the [sample reading guide](../examples/DEMO/README.md) to inspect the [report](../examples/DEMO/DEMO_research_20261205.md), [dataset](../examples/DEMO/DEMO_data_20261205.md), and [HTML dashboard](../examples/DEMO/DEMO_dashboard_20261205.html) together. Example Manufacturing (DEMO), its ten annual observations and eight quarters, and its modeled values are fictional. The sample shows output shape and internal consistency; it is not evidence of a real investment opportunity.

## What an update preserves

An UPDATE finds a coherent prior report and follows its data chain back to the full baseline. The newest data file may be only one quarter, so treating it as a complete history would distort TTM metrics and comparisons. New evidence is saved as a delta, and the report/dashboard are copied into new output paths.

Current quote, share count, relevant cash/debt/FX inputs, and affected calculations are refreshed. Unaffected discussion remains verbatim; changed report headings receive `[UPDATED]`. The changes summary distinguishes new results, corrections, changed assumptions, and market-price movement. If there is no usable report, the skill builds the missing baseline and explains why an incremental comparison is unavailable.

## Where judgment remains

Coverage goals—ten annual observations, eight standalone quarters, and at least three peers—depend on reliable evidence. A shorter listing history, inaccessible filing, or weak peer match should produce a visible limitation. Financial facts, derived calculations, consensus estimates, and analyst assumptions must remain distinguishable.

A model can be arithmetically correct and economically wrong. Sustainable owner earnings, maintenance investment, moat durability, discount rates, terminal assumptions, and the severity of risks still require judgment. Ratings and scorecards are conclusions to examine, not mechanical outputs guaranteed by a formula. `INSUFFICIENT EVIDENCE` is a valid outcome.

To inspect a real run, follow one important claim back to its data source, check periods/currency/share basis, change a dominant valuation assumption, and read the pre-mortem. The skill organizes that review; it does not replace it. Research authorization also does not authorize trades or publication of the resulting company research.
