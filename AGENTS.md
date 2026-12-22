# Zaluea repository instructions

## AI continuity contract

At the beginning of every coding session, read `HANDOFF.md` and this file, inspect the actual branch and recent commits, and check the working tree for uncommitted work. The handoff is a snapshot, not proof that every statement is still current. Preserve user changes and existing project-specific instructions.

Before finishing any substantive change, **update `HANDOFF.md` in the same branch/commit or PR as the code**. Do this incrementally for long tasks so work is resumable if a session ends or runs out of credits. Include:

- Date, branch, and previous known code commit or PR; what the user wanted and why.
- Implemented changes, relevant paths, important architecture decisions and constraints.
- Exact build/test commands and their actual results (distinguish passed, failed, not run, and device/manual testing).
- Current blockers, known issues, reproducible steps, and unfinished work.
- A prioritized next action that a new AI can execute without asking the user to repeat context.

Keep the current snapshot concise. Move older useful details below it or to an explicitly linked archive rather than deleting still-relevant history. Never record tokens, API keys, credentials, private data, or private chat links. Do not invent test results, commit secrets, or publish work beyond granted permissions. Prefer small reversible commits; never overwrite concurrent work. If unable to commit/push, leave the updated handoff in the working tree and report that limitation.
