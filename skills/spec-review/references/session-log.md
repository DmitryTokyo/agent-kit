# Session log

Find the log of the current session for the harness you run in. Each harness writes the full conversation, user
messages and tool calls included.

## Claude Code

The session ID is in `$CLAUDE_CODE_SESSION_ID`. The log is
`~/.claude/projects/<dir>/<id>.jsonl`, where `<dir>` is the session's starting directory with every `/` and `.`
replaced by `-`. Find it with:

```bash
ls ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl
```

## Codex

The session ID is in `$CODEX_THREAD_ID`. Find the log with:

```bash
ls ~/.codex/sessions/*/*/*/rollout-*-"$CODEX_THREAD_ID".jsonl
```

## OpenCode

OpenCode keeps sessions in a database. `opencode session list` lists the project's sessions, newest first; the
current session is the newest one whose title matches this conversation. Export it to a file next to the report and
pass that file as the log:

```bash
opencode session export <session-id> > <report folder>/spec-review-<N>-log.json
```

## Another harness

Stop and tell the user that this harness is not mapped yet; ask where its session log lives.
