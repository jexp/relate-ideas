---
type: Project
name: bugtrail
IN_CATEGORY:
  - "[[Category/Tooling & Developer UX]]"
RELATED_IDEA:
  - kind: implements
    reason: a next_hop MCP tool that lists only the edges the store has, with why each may matter; the agent picks one and calls it again
    target: "[[Project/the-graph-walking-agent-cursor]]"
  - kind: implements
    reason: stable JSON schema, describe, exit codes and --budget-tokens on the triage CLI
    target: "[[Project/agent-cli-ergonomics]]"
  - kind: complements
    reason: the same code graph (functions, calls, tests, git history), queried from the bug report instead of from a function
    target: "[[Project/code-graph]]"
USES_TECH:
  - "[[Technology/Cypher]]"
  - "[[Technology/MCP]]"
  - "[[Technology/Python]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/WASM]]"
---

# BugTrail: Report-Time Bug Triage

> Before anyone can reproduce a bug, BugTrail tells you where to look, and shows you why.

**Built:** [github.com/zz75da/bugtrail](https://github.com/zz75da/bugtrail)
· [live in the browser](https://zz75da.github.io/bugtrail/) (RelateDB WASM)
· [2-minute video]([https://www.youtube.com/watch?v=r5ObL7MrFic])

## What

Paste a GitHub issue, or its URL. BugTrail returns the functions most likely to need the
fix, each with the graph path that explains why, the tests to run, the files that usually
change with them, and similar past fixes from the repo's own history. Crash-time tools
need a failing run; this starts from the report.

Code, tests and git history are one graph: `(:Function)`, `CALLS`, `TESTS`, `(:Commit)`,
`MODIFIED`, `CO_CHANGED`. One Cypher statement fuses a FULLTEXT and a VECTOR search with
RRF, then looks up what the issue names. Past fixes come from full-text and vector indexes
over commit messages. No LLM, no API key.

It runs four ways on the same store: a CLI, a GitHub Action that comments on new issues,
an MCP server for coding agents (with Relate's own read-only MCP server next to it), and a
zero-install browser demo where the whole triage runs in RelateDB WASM.

Measured on 150 real SWE-bench issues, pre-registered, one frozen run: at least one fixed
file in the top 5 for 90% [85, 95], all fixed files for 75% [67, 81]. The nulls are
published too: graph edges explain results but didn't improve ranking, and past fixes
were a hint, not a result (Holm p = 0.58), so they're shown as evidence and never re-rank.

## Why RelateDB

Each repo snapshot is one `.rl` file: the CLI, the MCP servers and the Action open it
in-process, with nothing to deploy, and judges can query the committed store with the
Relate CLI. Hybrid search is plain Cypher (`CALL () { SEARCH … UNION ALL SEARCH … }`), so
the ranking can be read and replayed in the browser, where a parity test checks that the
WASM engine ranks like Python. `relate serve --mcp stdio --read-only --safe` gives agents
raw read access beside BugTrail's own tools, on the same store.
