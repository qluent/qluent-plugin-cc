---
name: catalog-editing
description: How to change a project's query catalog when it is kept as a file in a repository — add or fix a metric, dimension or base in query_catalog.yml, find what the catalog is missing with qluent catalog gaps, work a definition out with the catalog assistant, check it with qluent catalog validate, and hand it over as a pull request. Load when the user asks to add, change, rename or remove something in the catalog, asks what the catalog is missing or how to improve it, or when a question fails because the catalog does not cover it and they want it added.
user-invocable: true
---

# Changing the query catalog from a repository

A project's query catalog says what can be asked: its bases, metrics and
dimensions. It is changed in one of two places, chosen per project by an
owner: in the Qluent app, or as a file in a repository that is deployed from
there. This skill is for the second kind. You edit the file, check it, and
propose the change as a pull request. You do not make it live.

This is a different job from the `compose-authoring` skill. That one reads the
compiled catalog to answer a question. This one changes the document the
catalog is compiled from.

## Before you start

1. **Find the file.** It is usually `query_catalog.yml` at the repository root.

   ```bash
   git ls-files '*query_catalog.yml'
   ```

   If there is none, this project's catalog is most likely edited in the app.
   Say so and stop: moving it into a repository is a project owner's decision,
   described in the CLI's `docs/catalog-in-git.md`. Do not set it up unasked.

2. **Check the CLI has the commands.**

   ```bash
   qluent catalog --help
   ```

   It must list `pull`, `validate` and `push` (CLI 0.1.23 or later); `status`
   came in 0.1.25. If they are missing, the user needs to upgrade the CLI;
   `/qluent:setup` covers how.

3. **Start from a clean branch** off the repository's default branch, with no
   uncommitted change to the catalog file.

4. **Check the file is what is live.**

   ```bash
   qluent catalog status --json-output
   ```

   `matches_live` is true when the file and the live catalog are the same
   catalog. If it is false on the default branch, the live catalog was changed
   outside the repository or a deploy has not run. Stop and tell the user
   before editing: a change built on a stale file undoes the other one when it
   is deployed.

   Do not make this check by pulling a copy and comparing the two files. The
   order of a catalog's items, its comments and its layout are not stored, so
   a pulled copy can read differently from the file while being the same
   catalog. If `status` is not a command of the installed CLI, or it
   says the backend is too old to compare, the check cannot be made: say so
   and carry on, and do not compare files in its place.

## The loop

1. **Read the file before changing it.** Find an item of the same kind as the
   one you are adding and copy its shape. The file is the reference for what a
   base, a metric and a dimension look like in this project; do not invent
   fields it does not already use.

2. **Look at the data before you write a filter on it.** When the change
   compares a column with a value (`order_status = 'delivered'`), find out what
   values the column really holds first. Run a composed query that groups an
   existing metric by that column; the `compose-authoring` skill says how. Do
   not guess a value from the column's name: `'delivered'`, `'Delivered'` and
   `'DELIVERED'` all load cleanly and at most one of them counts anything.

   If you cannot run the query, do not write the value anyway. A wrong value
   is not caught by the check, and it leaves rows out without any sign that it
   did. Stop and ask the user for the exact value, or for the query's result.
   Only when they give it, or tell you to go ahead on an assumption, write the
   filter, and name the assumed value in what you hand over.

3. **Make the smallest change that does the job.** Leave the order, spacing
   and comments of everything else alone, so the pull request shows only what
   changed.

4. **Check it.**

   ```bash
   qluent catalog validate --json-output
   ```

   Pass the path when the file is not `query_catalog.yml` in the current
   directory. `loads_cleanly` is true when the catalog is good. Otherwise
   `problems` lists what is wrong, each naming the item, and the command exits
   1. Fix the file and run it again until it is clean.

5. **Say what the check does not cover.** A clean result means the catalog
   loads: names resolve and the pieces fit. It does not mean a metric returns
   the right number. Tell the user that, and what you would compare it against
   once it is live.

6. **Show the change and hand it over.** Show `git diff` for the file, then
   commit it on the branch with a message that says what changed in the
   catalog. Do not leave a checked change uncommitted: the branch is how it is
   handed over. The message of the commit that is deployed becomes the summary
   of the catalog version in the app's history, so write it for that reader.

   Push the branch and open a pull request when the user wants one. If the
   repository has no remote, there is nowhere to send it: say so, and that the
   change stays on the local branch until there is.

## Finding what the catalog is missing

When the user asks what to improve, or wants the catalog reviewed, ask the
backend. It needs CLI 0.1.26 or later; if `qluent catalog --help` does not
list `gaps`, say so and work from what the user asks for instead.

```bash
qluent catalog gaps --json-output
```

It looks at the file in the current directory (pass the path when it is
elsewhere), not at the live catalog, so it sees your uncommitted edits.

Each gap has an `id`, a `kind`, a `title`, a `brief` saying what to change,
and `uses` for a measure: how many of the project's validated queries compute
it. Nothing is changed by listing them.

**Show the list and let the user choose.** Group it so it can be read:

| Kind | What it is | How to present it |
|---|---|---|
| `repair` | Something in the catalog is wrong today | First. Recommend fixing these |
| `measure` | People's validated queries compute it and no metric defines it | Next, most used first. Worth adding |
| `metric` | A saved metric of the project with no catalog metric | Worth adding; the hard ones need the user's eye |
| `base`, `dimension`, `offer` | A table no base reads, a date with no time breakdowns, metrics another base could offer too | Optional. Only if the user wants them |

A gap with `blocked` set cannot be closed in the catalog; say why and leave
it. Give a recommendation, then wait for the user to say which gaps to close.
Do not work through the list unasked: a gap is a suggestion, and whether a
table should have a base or how a metric is defined is the user's call. A
pull request with forty changes does not get reviewed.

## Working a change out with the catalog assistant

For a gap the user chose, ask the catalog assistant how it would close it:

```bash
qluent catalog propose '<gap id>' --json-output
```

Put the id in single quotes; some contain `|` or `>`, and for those the user
is asked to allow the command. It is one model call on the backend and takes
ten to thirty seconds, so ask only for gaps the user chose.

Run one proposal per command and wait for it. Do not run several at once in
the background or send their output to files: that shape is not one the user
has allowed, and it is refused.

The assistant knows what you do not: the project's validated queries, the
values its columns hold, its saved metrics. You know what it does not: the
whole file and its conventions, and what the user has told you. A proposal is
its half of the work.

`changes` lists the items it would add or update, each with its body in
`after`; `fields_changed` names what is new in an update. `check` says how a
new metric compared with its saved definition on real rows:

| `check` | Meaning |
|---|---|
| `match` | Same number as the saved definition. The strongest evidence there is |
| `mismatch` | A different number; the proposal was turned down |
| `no_data`, `not_checked`, `failed` | Not compared. `reason` says why. The definition is unproven |

When `outcome` is not `admitted`, nothing is proposed and `reason` says why.

**Review the proposal before you use it.** It has passed the loader, not your
judgement. Read it against the file and ask:

- Does it add a base when the file already has one that would do? A new base
  for one metric is a sign it did not look.
- Can the metric be grouped and filtered like the others, or is it one number
  for the whole table?
- Does it follow the names and shapes the file already uses?
- Is it what the user asked for?

**If it falls short, say so to the assistant and ask again.**

```bash
qluent catalog propose '<gap id>' --feedback "This cannot be grouped by seller. The file already has the base order_line_returns, one row per order line with its return joined on. Define the metric on that and add no new base." --json-output
```

Say what is wrong and what you want instead, naming items in the file. The
last proposal for the gap is sent along, so do not repeat it.

Write the feedback as one argument in double quotes, and keep these out of
it:

- **A double quote.** One inside ends the argument early, so the assistant
  gets the sentence with words run together or cut, or the command fails.
  Name items bare (`order_line_returns`) or in single quotes, and reword
  rather than escape.
- **`;`, `|`, `&`, `<`, `>`, `$` or a backtick.** The command still works, but
  the user is asked to allow it. What the user told you about the
definition ("refunds count as returns") belongs in the feedback too: the
assistant cannot know it otherwise.

Rules for the exchange:

- **At most two rounds of feedback on a gap.** If the proposal is still not
  right, write the item yourself following the loop above, or ask the user.
- **The check decides.** A revised proposal whose `check` went from `match` to
  anything else is worse, however it reads. Take the earlier one or ask the
  user.
- **Feedback is about that gap only.** Do not use it to change other items;
  a proposal that removes something else is turned down. If
  `feedback_applied` is false, the gap is closed by rule and nobody read the
  feedback.
- **Tell the user what happened.** What the assistant proposed first, what
  you objected to, what came back, and what the check said. They decide on
  the result, and they cannot if they only see the end of it.

**Stop and ask before changing what an existing item returns.** A proposal
whose change has `verb` `update` rewrites something people may already be
using. Compare `before` with `after`:

- If only a description, an alias or a `source_metric_id` is new, the item
  returns what it did. Go ahead.
- If the expression, aggregate, column, condition, numerator, denominator,
  base or type differs, the same name will return a different number once
  this is deployed, for every question and dashboard that uses it. A fraction
  becoming a percentage is such a change: every value is a hundred times
  larger. So is a new filter.

In the second case do not put it in the file yet. Tell the user what the item
returns today and what it would return, and offer the two ways out: change
the existing item, or leave it alone and add the new definition under its own
name. Put in the file what they choose. If you cannot ask, add it under a new
name and leave the existing item as it is, and say that you did: a second
name can be removed later, a changed number cannot be taken back from the
people who already read it.

The same holds for your own edits outside a proposal: changing what an
existing metric returns is the user's decision, made before the commit, not
reported after it.

**Then put the items in the file yourself.** `propose` changes nothing. Use
your file editing tool, not a script run from the shell. Add
each item where its kind lives in the file, change only the fields named for
an update, and carry on with the loop from step 4: validate, say what is not
covered, show the diff, commit. When `check` is not `match`, say so in what
you hand over: the metric loads, and nobody has compared its number.

Afterwards, run `qluent catalog gaps --json-output` again. It reads the file
as it is on disk, not the live catalog, so the gap is gone as soon as the
file closes it; nothing has to be deployed first. A gap that is still listed
is not closed by what you wrote. A new gap can appear too, such as a metric
you added that another base could offer: tell the user, and leave it unless
they want it.

## What you must not do

- **Do not run `qluent catalog push`.** It replaces the project's live catalog
  for everyone using it. The repository's deploy runs it when the pull request
  is merged. If the repository has no deploy set up, tell the user; running the
  push is their call, and they run it themselves.
- **Do not pass `--allow-invalid`.** A catalog with problems is refused for a
  reason.
- **Do not run `qluent catalog pull` onto the catalog file.** It rewrites the
  file from the live catalog. Comments and hand formatting are not part of
  what is stored, and neither is the order of items, so they are lost or
  shuffled, along with any uncommitted work. There is rarely a reason to pull
  at all once the file is in the repository; if you need a copy of what is
  live, give `-o` another path.

## Writing YAML that means what you intend

The file is YAML, and a few plain values are not read as text:

- `NO`, `no`, `yes`, `on`, `off`, `true`, `false` and `null` become booleans or
  nothing. A country code or a status with one of these values must be quoted:
  `"NO"`.
- Values that look like numbers or dates lose their form: `0123` and
  `2026-01-01` should be quoted when they are meant as text.
- Indentation is two spaces, never tabs.

## When a command is refused

| Code | What it means | What to do |
|---|---|---|
| `OWNER_REQUIRED` | The configured user is not an owner of the project | Tell the user; only an owner can read or check the catalog source |
| `CATALOG_UNREADABLE` | The file is empty or is not valid YAML | Fix the syntax, usually indentation or an unquoted value |
| `CATALOG_INVALID` | A push was refused because the catalog has problems | Run `validate` and fix them |
| `CATALOG_NOT_MANAGED_FROM_REPOSITORY` | A push was tried on a project whose catalog is edited in the app | Stop; the owner has not handed the catalog over |
| `CATALOG_GAP_NOT_FOUND` | The file has no gap with that id; it may already be closed | Run `qluent catalog gaps --json-output` again and use an id from it |
| `CATALOG_CONFLICT` | The live catalog is not the version the push was based on | Stop and tell the user; someone else changed it |

The last three only come from a push, which you do not run. If the user
reports one from their deploy, this is how to read it.
