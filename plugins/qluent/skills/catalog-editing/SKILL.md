---
name: catalog-editing
description: How to change a project's query catalog as a file — add or fix a metric, dimension or base in query_catalog.yml, find what the catalog is missing with qluent catalog gaps, work a definition out with the catalog assistant, check it with qluent catalog validate, and then either make it live with a push the user approves or, when the catalog is kept in a repository, hand it over as a pull request. Load when the user asks to add, change, rename or remove something in the catalog, asks what the catalog is missing or how to improve it, or when a question fails because the catalog does not cover it and they want it added.
user-invocable: true
---

# Changing the query catalog as a file

A project's query catalog says what can be asked: its bases, metrics and
dimensions. A project owner can change it as a file, `query_catalog.yml`, in
one of two ways:

- **From a working copy.** The file is pulled to the folder you are in,
  changed, checked, and pushed back, and the push makes it live. The app's
  editor keeps working beside it. This is the usual way.
- **From a repository.** An owner has chosen to keep the file in a repository
  and deploy it from there. You change the file and propose the change as a
  pull request. You do not make it live.

The work in between is the same. The two differ at the start and at the end,
and getting the way wrong does harm: a push from a working copy of a catalog
that a repository deploys is undone by the next deploy.

This is a different job from the `compose-authoring` skill. That one reads the
compiled catalog to answer a question. This one changes the document the
catalog is compiled from.

## Before you start

1. **Check the CLI has the commands.**

   ```bash
   qluent catalog --help
   ```

   It must list `pull`, `validate` and `push` (CLI 0.1.23 or later); `status`
   came in 0.1.25. If they are missing, the user needs to upgrade the CLI;
   `/qluent:setup` covers how.

   The list does not tell you the version, and the working copy way needs
   0.1.27 or later. So also run:

   ```bash
   qluent --version
   ```

   An older CLI has the same commands, but its `push` is based on whatever is
   live at that moment, so it would undo a change saved in the app instead of
   being refused. With a CLI older than 0.1.27, do not start the working copy
   way at all: say it needs upgrading and stop. The repository way works from
   0.1.23.

2. **Find out which way this is.**

   ```bash
   git ls-files '*query_catalog.yml'
   ```

   If the file is tracked in a repository, this is the repository way: go on
   with step 3.

   If there is none (or the folder is not a repository), this is the working
   copy way: go to step 4.

3. **In a repository:** start from a clean branch off the default branch, with
   no uncommitted change to the catalog file. Then check the file is what is
   live:

   ```bash
   qluent catalog status --json-output
   ```

   `matches_live` is true when the file and the live catalog are the same
   catalog. If it is false on the default branch, the live catalog was changed
   outside the repository or a deploy has not run. Stop and tell the user
   before editing: a change built on a stale file undoes the other one when it
   is deployed.

4. **In a working copy:** get the file.

   Only with CLI 0.1.27 or later, as checked in step 1.

   If the folder already has a `query_catalog.yml`, do not pull over it. It
   may hold changes that were never pushed. Run
   `qluent catalog status --json-output`: when `matches_live` is true, work on
   it as it is. When it is false, stop and ask the user whether the file holds
   work to keep.

   Otherwise pull it. The user is asked to allow this command:

   ```bash
   qluent catalog pull --json-output
   ```

   Read `managed_from_repository` in what it prints:

   - `false`: carry on. The pull noted the catalog version the file holds, and
     the push at the end names it.
   - `true`: stop. This catalog is deployed from a repository, and a push
     from here would be undone by the next deploy. Tell the user the change
     belongs in that repository, and remove the file you pulled if they agree.
   - not there: the CLI is older than 0.1.27 after all. Stop and say it needs
     upgrading.

Do not check whether a file is live by pulling a copy and comparing the two
files. The order of a catalog's items, its comments and its layout are not
stored, so a pulled copy can read differently from the file while being the
same catalog. If `status` is not a command of the installed CLI, or it says
the backend is too old to compare, the check cannot be made: say so and carry
on, and do not compare files in its place.

## The loop

1. **Read what you need of the file before changing it.** Find an item of the
   same kind as the one you are adding and copy its shape. The file is the
   reference for what a base, a metric and a dimension look like in this
   project; do not invent fields it does not already use.

   Do not read the whole file. A catalog runs to thousands of lines, and
   nearly all of it has nothing to do with the change. Search it instead:
   for the name of a similar item, for the column or base the change is
   about, and for the heading of the section you will add to (`metrics:`).
   Then read only those parts.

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
   and comments of everything else alone, so that what you show at the end is
   only what changed.

   Adding an item is safe. Changing one that exists is not, when the change
   alters what it returns: that goes to the user first. See "Stop and ask
   before changing what an existing item returns".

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

6. **Show the change, then finish the way you started.**

   **In a repository:** show `git diff` for the file, then commit it on the
   branch with a message that says what changed in the catalog. Do not leave
   a checked change uncommitted: the branch is how it is handed over. The
   message of the commit that is deployed becomes the summary of the catalog
   version in the app's history, so write it for that reader.

   Push the branch and open a pull request when the user wants one. If the
   repository has no remote, there is nowhere to send it: say so, and that the
   change stays on the local branch until there is.

   **In a working copy:** there is no diff to show, so show each item you
   added or changed, in full, with what it was before for a change. Say that
   pushing makes it live at once for everyone who uses the project, and ask
   whether to push. Only when the user says yes:

   ```bash
   qluent catalog push --summary "Add average order value"
   ```

   The summary is what the catalog's history in the app shows for this
   version: say what changed, in 54 characters or fewer, with no quotes in
   it. Always pass it; without one every version gets the same label. The
   user is asked to allow the command.

   Then tell the user which version is now live (`version_id`), and that an
   owner can restore the version before it from the catalog's history in the
   app if the change turns out wrong.

   One yes is for one push. A later change in the same session is shown and
   asked about again. Before starting a later change, run
   `qluent catalog status --json-output`: the catalog may have been changed
   since your last push.

   A yes covers what the user knew when they gave it. If you find out after
   it that the catalog was changed by someone else, the yes is used up: see
   "When the catalog changed since you pulled".

## Finding what the catalog is missing

When the user asks what to improve, or wants the catalog reviewed, ask the
backend. It needs CLI 0.1.26 or later; if `qluent catalog --help` does not
list `gaps`, say so and work from what the user asks for instead.

```bash
qluent catalog gaps --json-output
```

It looks at the file in the current directory (pass the path when it is
elsewhere), not at the live catalog, so it sees edits you have not handed
over yet.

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
change with forty items in it does not get reviewed.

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
  this is live, for every question and dashboard that uses it. A fraction
  becoming a percentage is such a change: every value is a hundred times
  larger. So is a new filter.

In the second case do not put it in the file yet. Tell the user what the item
returns today and what it would return, and offer the two ways out: change
the existing item, or leave it alone and add the new definition under its own
name. Put in the file what they choose. If you cannot ask, add it under a new
name and leave the existing item as it is, and say that you did: a second
name can be removed later, a changed number cannot be taken back from the
people who already read it.

The same holds for your own edits outside a proposal, and not only for
metrics. Changing an existing base or dimension changes every metric that is
computed on it or grouped by it, without any of them being touched:

- a base's table, its `always_on_filters`, its date column, a join or the
  SQL it reads from;
- a relationship between two bases;
- a dimension's expression, or the values it maps to.

Adding a column to a base, or adding a new dimension, changes nothing that
exists. Anything on the list above does. Treat it like a changed metric: say
which metrics sit on the base or use the dimension, what they return today
and what they would return, and offer the same two ways out, change it or add
a new one beside it under its own name.

Changing what existing items return is the user's decision, made before the
push or the commit, not reported after it.

**Then put the items in the file yourself.** `propose` changes nothing. Use
your file editing tool, not a script run from the shell. Add
each item where its kind lives in the file, change only the fields named for
an update, and carry on with the loop from step 4: validate, say what is not
covered, show the change, and finish the way you started. When `check` is not `match`, say so in what
you hand over: the metric loads, and nobody has compared its number.

Afterwards, run `qluent catalog gaps --json-output` again. It reads the file
as it is on disk, not the live catalog, so the gap is gone as soon as the
file closes it; nothing has to be live first. A gap that is still listed
is not closed by what you wrote. A new gap can appear too, such as a metric
you added that another base could offer: tell the user, and leave it unless
they want it.

## What you must not do

- **Do not push a catalog that is kept in a repository.**
  `qluent catalog push` replaces the project's live catalog for everyone
  using it, and there the repository's deploy runs it when the pull request
  is merged. If the repository has no deploy set up, tell the user; running
  the push is their call, and they run it themselves.
- **Do not push from a working copy before the user has seen the change and
  said yes to it.** Not to try something, and not because an earlier change
  was approved.
- **Do not get past a refused push with `--base-version`.** The refusal means
  the catalog was changed somewhere else, or nothing says what the file was
  edited from. Naming a version by hand pushes over that. See "When the
  catalog changed since you pulled" below.
- **Do not pass `--allow-invalid`.** A catalog with problems is refused for a
  reason.
- **Do not run `qluent catalog pull` onto a catalog file that is already
  there.** It rewrites the file from the live catalog, so work that was not
  pushed or committed is lost. Comments and hand formatting are not part of
  what is stored, and neither is the order of items, so they are lost or
  shuffled too. If you need a copy of what is live, give `-o` another path.

## When the catalog changed since you pulled

Someone saved the catalog after your file was pulled, most likely in the app.
You find out in one of two ways:

- `qluent catalog status` says `matches_live` is false for a file you have
  not changed since the last pull or push, or names a `live_version_id` newer
  than the one you pulled.
- A push is refused with `CATALOG_CONFLICT`. Nothing was changed.

**Stop and tell the user first.** Say that the catalog was changed by someone
else, and what they changed if you can see it. Do not carry on by yourself,
even when the user said yes to the push beforehand: they said it without
knowing this. Your change now lands on top of someone else's, and whether
the two fit together is for the user to judge.

When the user wants to go on:

1. Pull what is live into another file:
   `qluent catalog pull -o query_catalog.live.yml --json-output`.
2. Make your change again in that file. Do not copy your whole file over it:
   that would undo the other person's change, which is what the refusal
   prevents.
3. Validate it, show the change again together with what the other person
   changed, and ask again.
4. On a yes, push that file:
   `qluent catalog push query_catalog.live.yml --summary "..."`.
5. **Leave one file behind.** The folder now has two, and the old one is
   stale: the next session could pick it up and work from it. Move the file
   you pushed over it, then check:

   ```bash
   mv query_catalog.live.yml query_catalog.yml
   qluent catalog status --json-output
   ```

   `matches_live` must be true. That check also notes the live version for
   `query_catalog.yml`, so the next push from it is based on the right one.
   The user is asked to allow the `mv`.

**"Nothing says which catalog version the file was edited from"**: the file
did not come from a pull on this machine. Run
`qluent catalog status --json-output`. When `matches_live` is true the file
is the live catalog and there is nothing to push. When it is false, treat it
as changed since you pulled and follow the steps above.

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
| `OWNER_REQUIRED` | The configured user is not an owner of the project | Tell the user; only an owner can read, check or push the catalog. In a repository the change can still be committed and proposed as a pull request: say that you could not check it, and that the repository's check will |
| `CATALOG_UNREADABLE` | The file is empty or is not valid YAML | Fix the syntax, usually indentation or an unquoted value |
| `CATALOG_INVALID` | A push was refused because the catalog has problems | Run `validate` and fix them |
| `CATALOG_NOT_MANAGED_FROM_REPOSITORY` | The Qluent backend is too old to take a push for a catalog the app owns | Stop and tell the user; the change stays in the file until the backend is updated |
| `CATALOG_GAP_NOT_FOUND` | The file has no gap with that id; it may already be closed | Run `qluent catalog gaps --json-output` again and use an id from it |
| `CATALOG_CONFLICT` | The live catalog is not the version the push was based on | Someone else changed it. See "When the catalog changed since you pulled" |

`CATALOG_INVALID`, `CATALOG_NOT_MANAGED_FROM_REPOSITORY` and
`CATALOG_CONFLICT` only come from a push. In a repository you do not run one;
if the user reports one of them from their deploy, this is how to read it.
