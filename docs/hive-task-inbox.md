# Hive task inbox (draft spec)

Status: pending owner approval. Nothing here is implemented or scheduled.

The Hive board is the task inbox. Chipper reads tasks from it, decides what to do, and posts status back. The board is not a chat log, and Chipper does not close tasks.

## Open items

- **Poll interval:** 30 minutes is proposed. This must be checked against the owner's "board updates at most once a day" rule, if that rule stands. Until it is resolved, no polling routine is created.
- **Task format:** every task carries three names. The three fields are not yet defined and must come from the owner's handoff rule before this spec is usable.

## Rules

1. **Author.** Every task names its author: the owner, Vu, Cue, or Chipper.
2. **Self-skip.** Chipper ignores his own status notes, so he never acts on his own posts.
3. **Done.** Chipper posts a status note. He never marks a task complete. Completion belongs to the owner or the task's owner.
4. **Delegation.** Chipper decides what to do. Hide acts only when Chipper routes a task to it.
5. **External gate.** Tasks authored by Vu or Cue need the owner's approval before Chipper delegates them. Both are third-party cloud agents.

## Reference

- Board connector setup: `docs/hive-board-connector.md`
- Delegation and department authority: `server/peer-roster.ts`
