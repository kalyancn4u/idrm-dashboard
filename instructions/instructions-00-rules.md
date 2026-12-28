# Rules for the instruction and task files

> **Scope:** how to pick, do, close and add a task in `idrm-dashboard`, and how these files are arranged.  
> **Owner of:** the naming and size rules of `instructions/`.  
> **See also:** [instructions.md](../instructions.md) · [open tasks](instructions-10-tasks-index.md) · [finished tasks](instructions-90-done-index.md)

## Do one task (one task per conversation)

1. **Pick.** Read only [instructions-10-tasks-index.md](instructions-10-tasks-index.md). Take a `ready` task, highest
   priority first. `owner` tasks belong to the owner: give the options and a recommendation, then wait.
   `waiting` tasks need the thing named under "Needs".
2. **Load one card,** not the whole file. The index gives the file number; for a card with a heading (change the ID and the file):
   `awk '/^### /{p=/^### ID /} p' instructions/instructions-NN-*.md`. For a table row: `grep '^| ID |' instructions/instructions-NN-*.md`.
3. **Read only what the card names.** Open more only if the card proves wrong, and then correct the card.
4. **Do it and prove it** against "Done when". Say what was run and what was not.
5. **Close it.** Move the card to the finished file of its subject, with the date and what was run. Delete its row in
   the open index and add one to [instructions-90-done-index.md](instructions-90-done-index.md). Then look for tasks
   that named it under "Needs": they may be `ready` now.

**A new task** gets the next free number of its letter, a row in the index and a card. The card holds: why, what to
read, "Done when". IDs are never reused or renamed, because code comments and commits name them.

## How the files are named

`instructions-NN-<kind>-<subject>.md`, so that sorting by name gives the reading order.

| Numbers | Kind | Holds |
|---|---|---|
| 00 to 09 | rules | How to work |
| 10 | tasks-index | Every open task: state, priority, what it needs |
| 11 to 89 | tasks | The open cards, by subject |
| 90 | done-index | One line for each finished or dropped task |
| 91 to 99 | done | The finished cards, by subject. Open one only to learn how something was done |

## Rules that keep reading cheap

- A task is described in **one** place. Other pages name its ID and link here.
- A finished task leaves the open files the same day.
- Limits (1 token is about 4 characters): `instructions.md` 900 tokens, an index of open tasks 1,900, a file of open cards 4,500.
  The finished files have no limit, because they are read one card at a time.
- `CLAUDE.md` and `AGENTS.md` only point to `instructions.md`. Never put a rule in them.

Check the files from the folder `idrm-mvp`: `python scripts/lint_docs.py --tasks ../idrm-dashboard`.
