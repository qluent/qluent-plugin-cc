# Qluent plugin for Claude Code

Business querying and deterministic KPI analysis inside Claude Code. Start
with the connected catalog; add metric trees when you need governed RCA.

## Getting Started

Install the CLI and log in:

```bash
npm install -g @qluent/cli --allow-scripts=@qluent/cli
qluent login
```

Requires **qluent CLI 0.1.18 or newer** — that release added `qluent plan`
and `qluent catalog`, which the plugin's deterministic composed-plan path is
built on. On an older CLI every question falls back to the slower
natural-language workflow; `/qluent:setup` reports the installed version and
says so.

The plugin also registers qluent's MCP server (`qluent mcp serve`), so
deterministic composed queries run as typed tools rather than shell commands
— no permission prompt per step, and no temp files. It needs the same CLI
version as above; when the server is unavailable the plugin falls back to
driving the CLI.

Then add the plugin in Claude Code:

```
/plugin marketplace add qluent/qluent-plugin-cc
/reload-plugins
```

You're ready to ask questions.

### Installed before December 2026?

The marketplace this plugin is installed from was called `qluent-metric-trees`
and is now `qluent`. Claude Code keeps a marketplace under the name it had
when you added it, so your install is still `qluent@qluent-metric-trees`. It
keeps working and keeps getting updates; `qluent login` updates it under that
name. Nothing needs doing.

To move to the new name anyway:

```
/plugin marketplace remove qluent-metric-trees
/plugin marketplace add qluent/qluent-plugin-cc
/plugin install qluent@qluent
```

## Usage

Just ask a question — the built-in agent handles the rest:

```
Why did revenue drop last week?
What's driving the ROAS change this month?
How is conversion trending?
```

Or use slash commands directly:

| Command | What it does |
|---|---|
| `/qluent:query` | Default workflow for business and data questions; deterministic composed plan when catalog-covered, NL-to-SQL fallback otherwise |
| `/qluent:deep-dive` | Cross-tree executive narrative across all configured metric trees |
| `/qluent:investigate` | Advanced deterministic analysis: validation, trend, evaluation, and RCA |
| `/qluent:visualize` | Shape the latest analysis into an `RcaReportSpec` (or local HTML fallback) |
| `/qluent:setup` | Check installation and configuration |

Start with `/qluent:query` for general business and data questions. Use
`/qluent:investigate` when you explicitly need governed KPI decomposition,
attribution, trend, or lever evidence from a configured tree. Use
`/qluent:deep-dive` when you need one executive read across the whole business.
`/qluent:investigate` already bundles trend, RCA, and segment data; the qluent
agents run any deeper follow-ups directly against the qluent CLI when the
bundled response calls for them.

```bash
/qluent:deep-dive last week
/qluent:deep-dive --period "this month" --yes
/qluent:deep-dive 2026-04-01:2026-04-28
/qluent:investigate why did revenue drop last week?
```

## Cross-tree deep dives

`/qluent:deep-dive [period]` runs investigations across every configured tree
in parallel and returns one bundled narrative. It confirms cost before
running unless you pass `--yes`:

```bash
/qluent:deep-dive "last week" --yes
```

Requires a qluent CLI release that includes `qluent trees deep-dive` from
`qluent-cli#40`. See `/qluent:deep-dive` for the full workflow contract,
including the synthesis shape and per-tree caveat handling.

## Query-first workflow

`/qluent:query <question>` is the default entry point. It first uses the
project catalog to compose a deterministic QueryPlan when coverage is
complete, then falls back to the backend's natural-language-to-SQL workflow.
The fallback can take a few minutes and may ask a clarifying question.
Metric trees remain available as the advanced workflow for governed movement
analysis and RCA. Follow-ups on NL queries continue via the returned thread:

```bash
/qluent:query which restaurants had the most failed deliveries last week?
/qluent:query and how many of those were repeat customers? --thread <thread_id>
```

Requires a qluent CLI release that includes `qluent query` from
`qluent-cli#92`.

## Changing the catalog

A project owner can ask for a change to the query catalog in plain words:

```
Add a metric for delivered orders to the catalog
```

The `catalog-editing` skill works on the catalog as a file, `query_catalog.yml`.
It pulls the live catalog into the folder you are in, makes the change, and
checks it with `qluent catalog validate`. Then it shows you what changed and
asks before it makes the change live with `qluent catalog push`. The push is
refused if someone saved the catalog in the app in the meantime, and an owner
can restore the version before it from the catalog's history in the app.
Running `qluent catalog pull` or `qluent catalog push` from a session always
asks you first.

It can also review the catalog and work changes out with the catalog assistant
that the app uses:

```text
What is our catalog missing?
```

It lists the gaps (`qluent catalog gaps`) and you choose which to close. For
each, Claude asks the assistant for a proposal (`qluent catalog propose`) and
pushes back where it falls short. The assistant only proposes: it changes
neither the file nor the live catalog. Claude writes the agreed change into
`query_catalog.yml` and checks it. This needs CLI 0.1.26 or later.

Changing the catalog this way requires qluent CLI 0.1.27 or later.

### When the catalog is kept in a repository

An owner can instead keep `query_catalog.yml` in a repository and deploy it
from there. In that repository the skill never makes a catalog live: it
commits the change on a branch and proposes it as a pull request, and your
repository's deploy pushes it on merge. This requires qluent CLI 0.1.23 or
later, and a project whose owner has handed the catalog over to a repository.
See `docs/catalog-in-git.md` in
[qluent-cli](https://github.com/qluent/qluent-cli) for that setup.

## License

MIT

## Contributing

### How users get your changes

Merging to `main` ships. Neither `plugin.json` nor the marketplace plugin entry
declares a `version`, so Claude Code tracks this plugin by the resolved commit
SHA and clients pick up new commits on their next session refresh, or on
`/plugin marketplace update qluent`.

This is deliberate. A declared `version` **pins** the plugin: push commits
without bumping it and every user keeps the cached copy indefinitely. That is
what happened between 0.4.3 and 0.5.0, where ten merged commits reached nobody
for two months. `scripts/bump-version.mjs --check`, which CI runs on every PR,
now fails if such a version reappears.

If a change needs a newer `qluent` CLI, raise `QLUENT_MIN_CLI_VERSION` in the
same PR and release the CLI first — `scripts/check-cli-floor.sh` enforces the
ordering. Under merge-ships this is the only gate between a change and every
user, so it matters more, not less.

### Cutting a release

Releases are for the changelog and a pinnable reference; they do not gate
updates. `metadata.version` in `.claude-plugin/marketplace.json` is an
informational label recording what was last released — its worst failure is
being stale.

```bash
make bump VERSION=0.6.0     # writes the label
git commit -am "Release plugin 0.6.0"
# PR, merge, pull main, then:
make release VERSION=0.6.0  # verifies, tests, tags, cuts the GitHub release
```

See [RELEASING.md](RELEASING.md) for the full flow.
