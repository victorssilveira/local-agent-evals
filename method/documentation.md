# Documentation

How the lab notebook behind this repository was organized, and why.
It is a method page because the same discipline that protects a measurement protects the notes about it: a number is only as good as the document that says where it came from, and a living document that quietly went stale is a pitfall like any other.

> **Status: draft.**

## One folder per kind of document

The folder says what the document **is**, and that decides whether its name carries a date.

| Kind | What it holds | Changes? | Date in the name? |
|---|---|---|---|
| **State** | How things are today | Updated in place | No |
| **Guides** | How to do something | Updated in place | No |
| **Plans** | What is intended; phases get ticked off | Updated in place | No |
| **Records** | What happened on a given day: a diagnosis, a benchmark, a handoff | **Never** | Yes, as a prefix |
| **Decisions** | One structural choice per file, numbered in order | Never rewritten; superseded by a new one | Number, not date |
| **Old** | Superseded, kept for traceability | No | Keeps its original name |

The rule behind the table: a living document is **updated in place**, so a date in its name becomes a lie; a record **never changes**, so its date is part of what it is.

Living documents open with a short header: status (`canonical`, `current`, `proposed`, `active`, `done`, `parked`) and the date of the last update.
Editing one means updating that date.

## Decisions are written once

A choice that is structural — the kind someone will undo by accident if they do not know why — becomes a decision record.
The analysis stays where it lives; the record is the auditable summary, and the original gets a pointer back.
An accepted decision is **not rewritten** to match a changed world: write another one and mark the old as superseded.
The value is being able to read the reasoning of someone who decided with the information of the time.

Results of a benchmark, procedures and execution plans are not decisions.

## Do not rewrite history

Much of a lab notebook is deliberate record: findings, diagnoses, plans already executed, method traps that cost a lot.
An old document is not wrong because it is old.
If something changed, update the living document that covers it, or add a new record — and leave the previous one alone.
When a recommendation is later dropped, a new record says so and links to the old one, which gets a banner pointing forward.

## Relative links only

Links between documents are relative.
The repository once lived on two machines with different roots, and an absolute path breaks on the move.
(Historical logs may still show the path that appeared on screen, since that is what the record is.)

## The checker: drift detection

Documentation rots without a visible failure.
A small read-only script checks the conventions after every change:

1. Every internal link resolves.
2. Every living document has a valid header.
3. A date appears in the name only where it belongs.
4. No absolute machine path outside the places where it is deliberate.
5. Line endings are right for scripts that run elsewhere.
6. Every document appears in the index.

It exits non-zero on a failure and prints warnings that do not block.
It is to the conventions what an environment health check is to the infrastructure: it catches the kind of error that breaks nothing on the day and rots slowly.

A second checker guards the sanitized extract that became this repository.
It fails on anything that identifies a home, a person or a private repository (addresses, machine paths, e-mails, tokens, names), on product mentions without the agreed link, and on any image whose hash is not on an approved list.
Trusting memory to remove identifiers while rewriting private notes is not a barrier; a script is.
The same lesson came from infrastructure: a backup route in the agent's configuration pointed at the wrong host for ten days and nobody noticed, because nothing ever exercised it until a test did.

## One line per sentence

Prose is written one sentence per line.
A hard wrap at 80 columns makes a diff show the whole paragraph when one word changes, and breaks searching for a phrase when the wrap falls inside it.
Rendered Markdown treats a single line break as a space, so reading is unchanged.
The one exception is a commit message body, which keeps the traditional wrap because commits are never re-edited.
