---
type: Project
name: segue
IN_CATEGORY:
  - "[[Category/Reference & Research Data]]"
RELATED_IDEA:
  - kind: implements
    reason: "is there a path from Bach to techno?" answered as SHORTEST k over a quantified path pattern, with hop-type, cited-only, line-of-descent and era rules inside the pattern, in a browser path explorer over the WASM build with visible, editable Cypher and a set-list export
    target: "[[Project/music-genealogy]]"
  - kind: complements
    reason: a Wikidata slice carved by SPARQL into a single .rl file, keeping each statement's reference on the edge
    target: "[[Project/wikidata-wedge-for-research]]"
USES_TECH:
  - "[[Technology/Cypher]]"
  - "[[Technology/D3]]"
  - "[[Technology/MCP]]"
  - "[[Technology/Python]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/SPARQL]]"
  - "[[Technology/WASM]]"
  - "[[Technology/Wikidata]]"
---

# Segue: the documented path between any two musicians

> Bach to Daft Punk in three documented steps, and the query proves it.

**Built:** [github.com/Arpit-Khandelwal/segue](https://github.com/Arpit-Khandelwal/segue)
· [live in the browser](https://segue.arpitkhandelwal.com) (RelateDB WASM)

![Bach to Daft Punk in three documented steps, with the Cypher Relate ran beside them](https://raw.githubusercontent.com/Arpit-Khandelwal/segue/main/docs/thread.png)

## What

Pick two musicians. Segue shows the shortest chains of documented relationships
between them (influence, teacher and student, band membership, samples), and every
step carries its source: the published work Wikidata cites, or a plain "no reference
given". Bach influenced the Beatles (source: *Paul McCartney: Many Years from Now*),
the Beatles influenced ELO, and Daft Punk's "Face to Face" samples ELO's "Evil Woman".

The rules apply to each step, inside the pattern: which relationship types count,
cited sources only, skip hub artists, line of descent only (every step forward in
time), and only artists born or formed before a given year. Mozart to Björk as a line
of descent runs through Chopin, Mathias, Dukas, Messiaen and Stockhausen. When no
documented thread exists, it says so.

## Why RelateDB

- One `segue.rl` file (10,625 artists, about 15,400 documented relationships, a
  vector index on genre embeddings) that the browser, a Python CLI and an MCP server
  all query.
- The thread is one `SHORTEST k` statement with an inline `WHERE` on every hop, so
  the rules apply during the search. The app shows the exact Cypher and Relate's own
  timing, and opens it in a read-only console to edit.
- "Sounds like" is a vector `SEARCH` plus a `SHORTEST 1` check, in one statement:
  similar by genre, and documented as connected.
- Agents get the same thread over MCP, with Wikidata IDs and a source on every hop.
