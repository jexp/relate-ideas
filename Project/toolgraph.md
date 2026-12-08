---
type: Project
name: toolgraph
IN_CATEGORY:
  - "[[Category/Agent Tooling & Memory]]"
  - "[[Category/Tooling & Developer UX]]"
MENTIONS_ORG:
  - "[[Company/Neo4j]]"
RELATED_IDEA:
  - kind: implements
    reason: an MCP toolset stored as a graph with dependency edges, walked in Cypher to pick and order the tools a task needs
    target: "[[Project/tools-as-graphs]]"
  - kind: complements
    reason: runs are kept as (:Run)-[:STEP]->(:Tool); a LEARNED dependency edge is promoted once two runs support it, or one sandbox replay confirms it
    target: "[[Project/agent-trace-warehouse]]"
  - kind: complements
    reason: each guard decision is stored as an edge, with the reason, next to what the session changed
    target: "[[Project/the-judgment-ledger]]"
  - kind: complements
    reason: skills distilled from recorded runs are kept as a graph, (:Skill)-[:USES {i}]->(:Tool) with an (:AntiPattern) GROUNDED_IN the failed call, and exported as SKILL.md after review
    target: "[[Project/skills-as-graphs]]"
USES_TECH:
  - "[[Technology/Cypher]]"
  - "[[Technology/MCP]]"
  - "[[Technology/Python]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/WASM]]"
---

# Toolgraph: Tools as Graphs, Acting at the Call

> The tool graph doesn't only suggest what to call. A small MCP proxy acts on
> it at every call, and keeps what it decided in Relate.

**Built:** [github.com/yigitcankzl/toolgraph](https://github.com/yigitcankzl/toolgraph)
· [live in the browser](https://yigitcankzl.github.io/toolgraph/) (RelateDB WASM)

![With search alone the agent makes up a table and says it added the mug; with Toolgraph it writes into the real one](https://raw.githubusercontent.com/yigitcankzl/toolgraph/main/docs/demo.gif)

## What

Every MCP tool is a node, and a `DEPENDS_ON` edge says which tool has to run
first and why. Most edges come from an open model reading the tool
descriptions; some are facts measured on real servers, like a tool that
fails on this database and the one to use instead. Ask for a task and
`find_tools` finds the main tool, walks back over what it needs with quantified
path patterns, and returns the steps in order. `SHORTEST` answers "why does A
need B?".

The two edge kinds from the idea are both there. About half of the
`DEPENDS_ON` edges are data dependencies (one tool's result is the next one's
argument), and `CALLED_AFTER {n, ok}` edges are mined from call logs. A few
contract queries compare the two: a sequence the agents use a lot with no edge,
or an edge the agents never follow.

Then the proxy uses the same graph when the agent actually calls something. It
runs the read-only step the agent skipped. It refuses an INSERT into a table
that the listing never returned (once, because the table might exist anyway).
And it reads a write back when the graph knows which read would show it. Each
of these ends up in Relate as `(:Session)-[:REFUSED {why}]->(:Tool)` or
`-[:CHANGED {verified}]->`, so you can ask afterwards what the agent did, not
what it said it did.

Runs are kept as `(:Run)-[:STEP]->(:Tool)`. When an agent fails and then
recovers, the steps that worked become a skill, stored as a graph
(`(:Skill)-[:USES {i}]->(:Tool)`, with an `(:AntiPattern)` pointing at the
failed call). A person accepts it before it goes out as a SKILL.md.

On 8 tasks with real MCP servers (126 tools, two open models, 3 runs each, rule
written before the run) it finished 46 of 48 tasks, against 33 of 48 for the
same code with the edges deleted. On 8 newer tasks it was 44 vs 43; both sides
finished almost everything. The misses are in the repo too.

## Why RelateDB

The graph has to live inside the proxy on the user's machine, with no server to
run, and the same file has to open in a browser tab. Relate does both. It also
gave the graph something to learn: on `relate serve`, Neo4j's own
`get_neo4j_schema` fails because there is no APOC, and `write_neo4j_cypher`
won't run `CREATE INDEX`. Both were measured and written onto the edges, so
`find_tools` points the agent at the tool that works.
