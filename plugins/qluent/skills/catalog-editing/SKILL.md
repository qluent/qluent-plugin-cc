---
name: catalog-editing
description: How to change a project's query catalog when it is kept as a file in a repository — add or fix a metric, dimension or base in query_catalog.yml, check it with qluent catalog validate, and hand it over as a pull request. Load when the user asks to add, change, rename or remove something in the catalog, or when a question fails because the catalog does not cover it and they want it added.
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

   It must list `pull`, `validate` and `push` (CLI 0.1.23 or later). If it
   does not, the user needs to upgrade the CLI; `/qluent:setup` covers how.

3. **Start from a clean branch** off the repository's default branch, with no
   uncommitted change to the catalog file.

## The loop

1. **Read the file before changing it.** Find an item of the same kind as the
   one you are adding and copy its shape. The file is the reference for what a
   base, a metric and a dimension look like in this project; do not invent
   fields it does not already use.

2. **Make the smallest change that does the job.** Leave the order, spacing
   and comments of everything else alone, so the pull request shows only what
   changed.

3. **Check it.**

   ```bash
   qluent catalog validate --json-output
   ```

   Pass the path when the file is not `query_catalog.yml` in the current
   directory. `loads_cleanly` is true when the catalog is good. Otherwise
   `problems` lists what is wrong, each naming the item, and the command exits
   1. Fix the file and run it again until it is clean.

4. **Say what the check does not cover.** A clean result means the catalog
   loads: names resolve and the pieces fit. It does not mean a metric returns
   the right number. Tell the user that, and what you would compare it against
   once it is live.

5. **Show the change and hand it over.** Show `git diff` for the file, commit
   it with a message that says what changed in the catalog, and open a pull
   request when the user wants one. The message of the commit that is
   deployed becomes the summary of the catalog version in the app's history,
   so write it for that reader.

## What you must not do

- **Do not run `qluent catalog push`.** It replaces the project's live catalog
  for everyone using it. The repository's deploy runs it when the pull request
  is merged. If the repository has no deploy set up, tell the user; running the
  push is their call, and they run it themselves.
- **Do not pass `--allow-invalid`.** A catalog with problems is refused for a
  reason.
- **Do not run `qluent catalog pull` over uncommitted work.** It rewrites the
  file from the live catalog, and the comments and hand formatting in the file
  are not part of what is stored, so they are lost. To compare the file with
  what is live without touching it, write the live copy somewhere else:

  ```bash
  qluent catalog pull -o /tmp/live_catalog.yml
  ```

  If the two differ on a clean default branch, the live catalog was changed
  outside the repository or a deploy has not run. Stop and tell the user
  before editing.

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
| `CATALOG_CONFLICT` | The live catalog is not the version the push was based on | Stop and tell the user; someone else changed it |

The last three only come from a push, which you do not run. If the user
reports one from their deploy, this is how to read it.
