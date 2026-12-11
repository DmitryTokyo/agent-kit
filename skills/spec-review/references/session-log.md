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

The session ID is in `$OPENCODE_SESSION_ID`. OpenCode keeps sessions in a database, not in files. Export the session
to a file in the report folder and pass that file as the log:

```bash
opencode session export "$OPENCODE_SESSION_ID" > <report folder>/spec-review-<N>-log.json
```

## Another harness

Stop and tell the user that this harness is not mapped yet; ask where its session log lives.
