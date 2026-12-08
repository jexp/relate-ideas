---
type: Project
name: shakefix-relate
IN_CATEGORY:
  - "[[Category/Agent Tooling & Memory]]"
  - "[[Category/Tooling & Developer UX]]"
MENTIONS_ORG:
  - "[[Company/Neo4j]]"
RELATED_IDEA:
  - kind: complements
    reason: one throwaway in-process graph per bug report, the same scratch-store pattern
    target: "[[Project/ephemeral-agent-sandboxes]]"
  - kind: same-data
    reason: the scope gate is a code graph (screens, components, files, functions, tests) queried for reachability
    target: "[[Project/code-graph]]"
  - kind: complements
    reason: many small graphs, one per case, created and deleted on demand
    target: "[[Project/a-million-tiny-graphs]]"
USES_TECH:
  - "[[Technology/Cypher]]"
  - "[[Technology/MCP]]"
  - "[[Technology/OpenTelemetry]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/Vector Search]]"
  - "[[Technology/WASM]]"
---

# ShakeFix + Relate: One Shake, the Graph Decides

> A user shakes their phone at a wrong price. A coding agent proposes the fix;
> a throwaway RelateDB graph decides what that fix may touch, then finds every
> other user who saw the same bug and never reported it.

**Built** — [github.com/spacenos-cto/shakefix-relate](https://github.com/spacenos-cto/shakefix-relate)
· [live in the browser](https://spacenos-cto.github.io/shakefix-relate/web/) (RelateDB WASM)

![1,450 silent victims found from one shake](https://raw.githubusercontent.com/spacenos-cto/shakefix-relate/main/docs/silent-victims.jpg)

## What

Every bug report ("shake") gets its own small graph: the screen the user saw →
the component they pointed at → files → functions → tests, built by static
analysis of the app. Two questions become Cypher:

- **Scope gate.** An agent's diff is mapped to the functions it touches; one
  statement returns ALLOW (on the render path, drawn only on this screen),
  HOLD (on the path but shared with other screens — a person approves, with the
  screens named) or BLOCK (off the path, or edits a guard test — with the
  nearest path shown).
- **Silent victims.** One statement joins the code layer (which function the bad
  build changed, which screens draw it) to the runtime layer (each session's
  build and screens) and returns everyone else who saw the bug.

Tested on the OpenTelemetry Astronomy Shop with one injected one-token bug and
4,000 sessions simulated from the shop's own load generator: 1,450 silent
victims found, 0 missed against a ground truth that replays every session; the
gate matched 12/12 hand labels on candidate patches; and on 10 real human fixes
from the shop's git history it allowed 3, held 1 and blocked 6 (published as a
miss). A vector index plus traversal in one statement finds the real past
commit that wrote the broken line.

## Why RelateDB

A server database can't be created and thrown away for every bug report, run
inside a coding agent's process, and ship in a browser tab. Measured: a whole
per-shake graph (open, load the code layer, scope, gate, export, delete) takes
~80 ms, gating a patch ~2 ms, with zero servers; the same Cypher gives 26/26
identical verdicts on the native CLI with a single-file `.rl` store. The agent
reaches the graph over MCP, and the core is one portable module (JSON in,
verdict and victim list out) on `@relate/relate-wasm`.
