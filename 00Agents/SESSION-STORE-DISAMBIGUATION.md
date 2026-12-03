# SESSION STORE — DISAMBIGUATION

Status: ACTIVE. Ordered by Shane, 2026-12-03. Signed: MuseAJ.
Load at: startup, agent switch, session resume, start, and before
recording anything. (Shane wires it as a startup hook.)

## CORRECT — the shared Codex store. The only one.

- `~/.codex/sessions/` — Codex Desktop threads (rollouts `.jsonl` / `.jsonl.zst`).
- `<install>/state/codex-home/sessions/` — bridge app-server threads, same format.
- A session IS a Codex thread. Session id = thread id. Messages live in
  the rollout. Nothing else stores messages.
- New turns go through the bridge app-server, which persists the thread.
- A desktop thread is resumed from the bridge home via a symlink to the
  real file (one file, two doors). Never copy a rollout.
- Titles, message counts and messages are projected from the rollout
  (`response_item`: user messages with `user.text` kind, assistant
  messages with phase `final_answer`).

## WRONG — the mutant store. Do NOT read, write, list, or recreate.

- `<install>/.sessions/` (including `.sessions/bridges/` thread→session maps)
- `<install>/.h07-sessions/`
- `<install>/.umh-sessions/`
- `core/session.mjs` `createSession()` for user sessions: it made orphan
  ids (`codex-gpt-5.6-luna-*`, `codex-thread-*`) with `codexSessionId`
  null, all dated 2026-12-01 to 2026-12-03, none of them real history.
- Any code that appends messages into a `.sessions` file: the rollout
  is the record; a copy is drift.
- Deleted 2026-12-03 to recoverable trash: 29 session files, 26 bridge
  maps, `workbooks/` dir. Hash-verified before deletion; no duplicates.
- If any of these paths reappear, that is a bug: stop, do not use them,
  tell Shane.

## RULE

Sessions belong to the shared layer, never to h07 or any client system.
h07 is one more system, not the owner. Same as the DSH deletion test:
a system leaves; sessions, tools and APIs stay. Placeholders, fake data
and muck-ups were never necessary; tolerating them caused the drift.
