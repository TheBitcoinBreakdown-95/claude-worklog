# claude-worklog

A two-word habit ("save progress") that keeps an AI coding assistant's project state
alive across sessions, without the worklog growing into a swamp or overwriting the
projects it is tracking.

Part of a set of standalone [Claude Code](https://docs.claude.com/en/docs/claude-code)
agent-OS tools published individually so you can pick and choose. Each repo installs
on its own.

## The problem

A fresh session knows nothing. The usual fixes both fail:

- **Append everything to one file.** It grows without bound, the useful line is
  buried on page nine, and eventually it eats the context window it was meant to save.
- **Overwrite one file each session.** It stays small, but the moment you have two
  or more workstreams in flight, saving one stomps the other.

The fix is to split state by how it decays. Short-lived state gets overwritten.
Long-lived state gets its own file and is edited in place.

## The two-file split

**`WORKLOG.md`** holds exactly two sections and nothing else:

- `## From Inbox` — untriaged items waiting to be promoted or dropped
- `## Active To-Dos` — open `- [ ]` items, each either a one-liner or a link to a plan file

That is the whole worklog. No session history, no narrative, no "what I did today".
Because narrative never lands here, it never grows.

**`plans/<workstream>.md`** holds one file per real workstream, and this is where the
detail lives. Each plan file carries:

- `## Status Board` — bite-sized `- [ ]` steps, flipped as they complete
- `## Resume Here` — one to three sentences ending in a concrete next action
- `## Locked Decisions` — append-only, never deleted
- `## Open Questions` — new ones appended, answered ones suffix-tagged, never removed

Because each workstream owns its own file, saving one cannot overwrite another.

## The contract

A fresh session, with zero conversation history, must be able to open one plan file
and continue the work. That single rule is what makes the rest of the design fall out:

- No placeholders. No `TBD`, no "handle edge cases", no "similar to step 3".
- `## Resume Here` ends in a file path plus a verb, and is edited in place every save.
- At least one falsifiable check per plan: "Done = `<artifact>` exists at `<path>`
  and `<command>` returns `<output>`."
- Decisions are written the moment they are made, not batched at the end of the
  session. A crash, a context compaction, or a closed tab all destroy chat. The plan
  file is the only thing that survives.

## What "save progress" does

Say **"save progress"** (or just `#`). The assistant then:

1. Works out which workstream the session touched. If it is ambiguous or more than
   one, it asks rather than guessing.
2. Updates that workstream's plan file: flips Status Board checkboxes, rewrites
   `Resume Here` in place, appends any Locked Decisions.
3. Updates `WORKLOG.md` Active To-Dos for anything too small to deserve a plan file,
   and moves completed `- [x]` items out to `WORKLOG-ARCHIVE.md`.
4. Prints a short handoff pointer for the next session: which file to open, and the
   next action copied verbatim from `Resume Here`.

Step 4 matters more than it looks. The handoff is a pointer, not a summary. The plan
file already holds the detail, so restating it in the handoff is how drift starts.

## Install

This is a **docs/rules-type** repo. There is no build step. Drop the rules file
wherever your setup loads standing instructions:

```bash
mkdir -p "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/rules"
cp rules/worklog.md "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/rules/worklog.md"
```

Then seed a project:

```bash
cp templates/WORKLOG.template.md /path/to/project/WORKLOG.md
mkdir -p /path/to/project/plans
cp templates/plan.template.md /path/to/project/plans/my-workstream.md
```

Or paste the contents of [`rules/worklog.md`](rules/worklog.md) into your project's
`CLAUDE.md` (or `AGENTS.md`) if you would rather keep it per-project.

## Start of the next session

Two ways back in:

- **`claude -c`** resumes the previous conversation with history intact. Best when
  you stopped mid-task and the break was short.
- **Fresh session + "read WORKLOG.md and continue"** gives a clean context window.
  Best after a few sessions have passed, or when the current context feels degraded.

If the plan files are honest, the fresh start is the better default. A curated
`Resume Here` is higher fidelity than a compaction summary of a long conversation.

## Files

| Path | What it is |
|---|---|
| [`rules/worklog.md`](rules/worklog.md) | The standing instructions. This is the actual tool. |
| [`templates/WORKLOG.template.md`](templates/WORKLOG.template.md) | Starter worklog, two sections. |
| [`templates/plan.template.md`](templates/plan.template.md) | Starter plan file with the required sections. |

## License

MIT
