# Worklog and Save Progress

Standing instructions for keeping project state across sessions. The design goal:
the worklog never grows without bound, and saving one workstream never overwrites
another.

## Where state lives

| State | Home |
|---|---|
| Untriaged inbound items | `WORKLOG.md` > `## From Inbox` |
| Open tasks | `WORKLOG.md` > `## Active To-Dos` |
| Everything about a real workstream | `plans/<slug>.md` |
| Completed tasks and old narrative | `WORKLOG-ARCHIVE.md` |

`WORKLOG.md` has exactly two live sections. Session narrative never goes in it.
That is the entire reason it stays small.

## When the user says "save progress", "save", or "#"

**1. Route to the workstream.**
Identify which workstream the session touched. One workstream and high confidence:
proceed silently. Ambiguous, or two or more touched: ask which, do not guess.

**2. Update the plan file** at `plans/<slug>.md`:

- Flip `## Status Board` checkboxes for work actually completed.
- Rewrite `## Resume Here` in place. One to three sentences, ending in a concrete
  next action: a file path plus a verb.
- Append to `## Locked Decisions` anything decided this session.
- Append new `## Open Questions`; suffix answered ones with
  `RESOLVED YYYY-MM-DD: <answer>` rather than deleting them.

If the work is too small to deserve a plan file, add a `- [ ]` line to
`WORKLOG.md` > `## Active To-Dos` instead and stop there.

**3. Sweep the worklog.**
Change finished items to `- [x] <item> (done YYYY-MM-DD)` and move every `- [x]`
line out to `WORKLOG-ARCHIVE.md`, newest on top. The live list shows only open work.
Never delete an item. If the user drops an open one, archive it with
`(removed: <reason>)`.

**4. Print the handoff.**
A pointer, not a summary:

```
Resume <workstream>: read plans/<slug>.md.
Next action: <one line copied verbatim from Resume Here>.
```

If `Resume Here` is stale, fix it in step 2 before quoting it. A stale pointer sends
the next session to the wrong place, which is worse than no pointer at all.

## Edit discipline

| Section | Rule |
|---|---|
| Status, Status Board, Resume Here | Edit in place |
| Locked Decisions, Rejected Approaches | Append only, never delete |
| Open Questions | Append; suffix-tag answered ones |
| Architecture, Why, References | Rarely touch |
| Session narrative | Does not belong in any of these files |

To reverse a Locked Decision, append a new entry noting
`REVERSED YYYY-MM-DD: superseded by <the replacement>`. Never edit the original.

## Plan file requirements

A fresh session with no conversation history must be able to open one plan file and
execute from it. That contract implies:

- **No placeholders.** Not `TBD`, not `TODO`, not "handle edge cases", not
  "similar to step 3". If a step needs a command, write the command out.
- **Bite-sized steps.** One checkbox is one concrete action, one edit, one check.
  "Implement the X subsystem" is not a step, it is a phase.
- **A falsifiable gate.** At least one check of the form: "Done = `<artifact>`
  exists at `<path>` and `<command>` returns `<output>`." Without it, "done" is
  self-reported.
- **Declared file territory.** For any plan that writes files, list what is
  Created / Modified / Read-only before the Status Board. This is also the check
  that tells you whether two workstreams can safely run in parallel.
- **Self-contained language.** No "as we discussed earlier", no undefined acronyms,
  no links to a closed conversation.

## Decisions are written when made, not at save time

The moment a decision is made, it goes into the plan file, in the same working beat,
before moving on. Save-time capture is the safety net, never the primary.

The test: if the session ended right now, would a cold pickup have to re-derive or
re-argue this? If yes, it goes in the plan file now. Compaction, `/clear`, crashes,
and closed tabs all destroy chat. The plan file is the only durable surface.

## Locked Decision format

Six fields, all of them:

```
### YYYY-MM-DD — <Short Title>

**Decision:** The choice, in one sentence.
**Context:** Why now. What surfaced the question.
**Alternatives:** What was considered.
**Rationale:** Why this option won.
**Rejected:** What was rejected and why. This is the anti-relitigation lock.
**Consequences:** What this commits the project to.
```

`Rejected` is the field that earns the format. Without it, the next session
re-argues a settled question, because the artifact shows what was built but never
what was ruled out.

## What this is not

- **Not a session log.** Git history covers chronology. Never write "today I did X".
- **Not a substitute for project instructions.** Conventions belong in `CLAUDE.md`
  or `AGENTS.md`, not in a plan file.
- **Not a place to duplicate a task list that lives elsewhere.** Point at it:
  "Next: Phase 3 in `OPTIMIZATION-PLAN.md`."
