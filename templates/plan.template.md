# <Workstream Name>

**Status:** phase-0-research-active
**Last updated:** YYYY-MM-DD

## Goal

What done looks like, in one or two sentences, written so someone with no context
can read it cold.

## Why

The reason this work exists. What breaks or stays broken if it is not done.

## File Territory

| Path | Role | Disposition |
|---|---|---|
| `src/example.ts` | The thing being changed | Modify |
| `src/new-thing.ts` | The thing being added | Create |
| `docs/spec.md` | Background only | Read-only |

## Status Board

- [ ] One concrete action, one edit or one command
- [ ] The next concrete action
- [ ] A check that proves the previous two worked

## Verification Criteria

- [ ] Done = `<artifact>` exists at `<path>` and `<command>` returns `<output>`

## Locked Decisions

Append only. Never delete one. To reverse, append a new entry naming the
replacement.

### YYYY-MM-DD — <Short Title>

**Decision:** The choice, in one sentence.
**Context:** Why now. What surfaced the question.
**Alternatives:** What was considered.
**Rationale:** Why this option won.
**Rejected:** What was rejected and why.
**Consequences:** What this commits the project to.

## Open Questions

- Question still open
- Question that was answered `RESOLVED YYYY-MM-DD: the answer`

## Resume Here

One to three sentences ending in a concrete next action. Example: "Open
`src/example.ts`, add the retry branch at line 42, then run `npm test`."
