---
type: Project
name: relate-ves
IN_CATEGORY:
  - "[[Category/Science & Graph Analytics]]"
RELATED_IDEA:
  - kind: complements
    reason: the same provenance question, does this claim match its source, asked of a printed data table instead of an article
    target: "[[Project/the-fact-check-engine]]"
  - kind: variant
    reason: a chain of copies checked link by link, field readings to model file to printed table instead of narrator to narrator
    target: "[[Project/isnad-engine]]"
USES_TECH:
  - "[[Technology/Cypher]]"
  - "[[Technology/MCP]]"
  - "[[Technology/Python]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/WASM]]"
---

# relate-ves: Does the Printed Table Fit the Field Data?

> A published groundwater survey ships its field readings, the authors' model
> files, and a printed table of layer models. relate-ves links each printed
> model to the file it came from and to the readings, and checks every link.
> At 7 of 30 stations the printed model differs from the file; at 4 of them it
> does not fit the field readings.

![VES 20: the paper prints 364.4 ohm-m where the authors' file has 36.44; misfit 70.55% against 6.22%](https://raw.githubusercontent.com/dannwaneri/relate-ves/main/docs/img/hero.png)

## What

Vertical electrical sounding (VES) is the common way to look for groundwater in
Nigeria: current goes into the ground, resistivity is read at growing electrode
spacings, and a layered model is fitted. Data papers publish the readings, the
model files and a printed table. Most readers use the table.

relate-ves takes one such paper (Aizebeokhai et al. 2018, Data in Brief, 30
soundings at Basiri, Ado-Ekiti) and builds the chain as a graph: `Station`
`-[:MEASURED]->` `Reading`, `Station` `-[:HAS_MODEL]->` `Model` `-[:LAYER]->`
`Layer`, and `PRINTED_FROM` from each printed model to its file. A Python
forward model turns each layer model into a predicted curve; Relate computes
the misfit in Cypher by walking from each station to its readings and to each
model's curve. At VES 20 a decimal point moved (36.44 became 364.4) and the
misfit goes from 6.22% to 70.55%. At VES 3 and 29 the table prints 4 layers of
a 5-layer model. Where the data cannot decide (VES 4, 5, 6) it says so.

A second page takes any Schlumberger sounding you paste in and runs the same
three Cypher checks on a small in-memory graph.

## Why RelateDB

The question is a provenance pattern: which file was this row printed from, and
does it fit the readings? With the printed table alone you can only check that
the depths add up, which finds 1 of the 4 bad models. Following the
`PRINTED_FROM` and `MEASURED` links finds 4 of 4.

- **Single file**: `graph/basiri.rl` is committed, so the CLI and the MCP
  server query the same store read-only.
- **WASM**: the live page loads 1006 Cypher statements into
  `@relate/relate-wasm` and runs the repo's own query files; nothing to install.
- **MCP**: an AI helper reads the graph through
  `relate serve --mcp stdio --read-only`. On 10 questions fixed before the
  run it scored 2/10 with only the printed paper and 10/10 with the graph (a
  small test; the README gives the caveats).

## Links

- Repo: https://github.com/dannwaneri/relate-ves
- Live, no install: https://dannwaneri.github.io/relate-ves/
- Check your own sounding: https://dannwaneri.github.io/relate-ves/check.html
- Demo video (1:57): https://youtu.be/-p2-tp-tCwI
