---
name: qluent-orientation
description: How the qluent plugin is organised and when to reach for each part — capabilities, command routing, the specialist agents, and what the session-start hook already provides. Load when the user mentions metrics, KPIs, revenue, conversion, business performance, or seems unsure what to ask.
user-invocable: true
---

# Qluent orientation

Business querying and deterministic KPI analysis from the command line.
Querying is the default workflow; metric trees add advanced movement analysis.

## Be proactive

When the user mentions metrics, KPIs, business performance, or seems unsure
what to ask, offer to help.

The session-start hook (`scripts/session-start.sh`) is the canonical source for
per-session orientation. It introspects available trees, writes the session
tree catalog (see Session paths in the `qluent-tree-protocol` skill), and
injects:

- the list of available trees with root metrics, sub-metric breakdowns, and segment dimensions
- business-language routing hints (for example, revenue/GMV -> `revenue`, conversion/cart -> `conversion_funnel`)
- the unsupported-cut fallback rule
- the post-investigation visualization pointer

Use that injected context to tailor suggestions instead of restating the rules.
If the hook did not run (no qluent CLI, not authenticated, or hook timed out),
the only reliable next step is `/qluent:setup` before trying to analyze
anything.

**Capabilities to surface:**
- **Investigate** any metric movement — bundles validation, trend, evaluation, and RCA in one call
- **Root cause analysis** with Shapley attribution
- **Trend analysis** — multi-period tracking with anomaly detection
- **Tree comparison** — side-by-side mechanism validation
- **Cross-tree deep dive** — one consented executive narrative across all trees
- **Segment drill-down** — find which segments concentrate a movement
- **Sensitivity / lever impact** — elasticity coefficients and scenario estimates
- **Ad-hoc data questions** — composed QueryPlans (deterministic, catalog-checked) for aggregations and cuts the query catalog covers, falling back to natural-language-to-SQL for row-level, entity, or arbitrary questions neither trees nor the catalog cover

**Match suggestions to tree structure:** trees with children → RCA; trees with
dimensions → segment drill-down; multiple trees → comparison; any tree → trend
or weekly health check.

**Show, don't tell:** when in doubt, start from `qluent suggestions
--json-output` and run `/qluent:query` with a catalog-backed question.

## Commands

- `/qluent:query` — Default entry point for business and data questions; composed plan first, NL-to-SQL fallback.
- `/qluent:investigate` — Advanced deterministic KPI movement analysis. Bundles validation, trend, evaluation, and RCA.
- `/qluent:deep-dive` — Opt-in cross-tree executive read. Confirms cost.
- `/qluent:visualize` — Render the latest analysis as an `RcaReportSpec` (primary) or styled HTML (fallback).
- `/qluent:setup` — Check installation and configuration.

**Start with `/qluent:query`. Use `/qluent:investigate` when the user
explicitly wants deterministic KPI movement, RCA, trend, mix, or lever
analysis, and `/qluent:deep-dive` only for an explicit cross-business view.**
The bundled `investigate` response already contains trend, RCA, and segment
findings — for deeper follow-ups, the `qluent-analyst`, `trend-interpreter`,
`rca-validator`, and `segment-explorer` agents run the underlying `qluent`
subcommands (`qluent trees trend`, `qluent rca analyze`, `qluent trees compare`)
directly against the CLI.

If an investigation returns `analysis_run_uuid`, treat that persisted
AnalysisRun id as the durable handle for summaries, reports, and follow-up
analysis. The detailed handle rules live in the `qluent-tree-protocol` skill.

## Changing the catalog

When the user wants something added to or fixed in the query catalog, follow
the `catalog-editing` skill: edit the catalog as a file, check it, and push it
once the user has seen the change and agreed. Do not restate its steps here.
The `qluent catalog` commands that read, check or push it need a project
owner.

## Protocol — see the qluent-interpretation skill

All metric values, deltas, decompositions, segment rankings, elasticity
estimates, and ranked recommendations must be grounded in deterministic qluent
JSON. The protocol comes in two modules. The `qluent-interpretation` skill is
the core every workflow loads: the tree-vs-ad-hoc-query routing rule,
provenance citation, grounding, and the session workspace. The
`qluent-tree-protocol` skill carries the metric-tree half — tree resolution,
window reuse, Shapley/confidence interpretation, elasticity guardrails, and
the segment-cut fallback rule — and is loaded only by the tree commands and
agents, so the query path never pays for it. Read them before driving the CLI;
do not restate or paraphrase their rules elsewhere.

## Visualization and deep-dives

Visualization precedence (`RcaReportSpec` first, HTML fallback) and
cross-tree deep-dive synthesis are owned by `/qluent:visualize`,
`/qluent:deep-dive`, and the `qluent-tree-protocol` skill. Follow them; do
not restate their workflows here.

Single-tree qluent analysis commands pipe stdout through `tee $QLUENT_DIR/viz-data.json`
so `/qluent:visualize` is immediately available. Deep-dive commands write clean stdout
JSON to `$QLUENT_DIR/deep-dive-bundle.json`; never redirect stderr into either JSON file.

## Agents

- **`qluent-analyst`** — Orchestrator. Handles KPI questions autonomously and
  proactive guidance for exploratory users.
- **`trend-interpreter`** (sonnet) — Multi-grain trend synthesis. Runs week+month trend in one pass and returns one verdict.
- **`rca-validator`** (opus) — RCA triangulation. Cross-references RCA findings against trend continuity and companion-tree compare.
- **`segment-explorer`** (sonnet) — Segment drill-down with automatic companion-tree pivot for unsupported cuts.

The specialized agents are launched in parallel by `investigate` or
`qluent-analyst` for complex, broad, or low-confidence cases. Each collapses
multiple deterministic queries into one grounded answer.

## Hooks

The PostToolUse hook reminds you about available skills after qluent commands
complete and surfaces compatible fallback trees when a requested cut is
unsupported. Follow its suggestions.

## When to use this plugin

Any question about metric movements, KPI changes, business performance, or
root cause analysis — including proactively when the user is exploratory.
