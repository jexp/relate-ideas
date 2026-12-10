---
type: Project
name: every-heir
IN_CATEGORY:
  - "[[Category/Domain Modeling]]"
RELATED_IDEA:
  - kind: variant
    reason: the same family graph with one more question on each path, how much land it carried under the law in force on the day each person died
    target: "[[Project/family-tree-but-with-the-awkward-parts]]"
  - kind: complements
    reason: each death and each rule era is dated, so who owned what on a given day is a replay to that date
    target: "[[Project/history-as-graph]]"
USES_TECH:
  - "[[Technology/Bolt]]"
  - "[[Technology/Cypher]]"
  - "[[Technology/MCP]]"
  - "[[Technology/Python]]"
  - "[[Technology/RelateDB]]"
  - "[[Technology/WASM]]"
---

# Every Heir: Who Owns the Land Nobody Willed?

> Family land in Georgia passes down with no will, and every death splits it
> again. Every Heir replays each death under the Georgia rule in force that day
> and shows who owns a piece today, with the statute line behind each share.

![J. C. Reed holds 5/8 of the land by two lines, 1/2 + 1/8, each with the statute behind it](https://raw.githubusercontent.com/StephenSook/every-heir/main/docs/img/readme-jc-reed-path.webp)

## What

When land passes down with no will, every heir owns an undivided piece, and
each later death splits that piece again. After a few generations nobody can
say who owns how much. Every Heir lets you add each relative and watch the land
split, death by death: who owns a piece today, how small each piece is, and
whose signature it may need.

`Person` nodes are linked by `CHILD_OF` and `MARRIED`. `PASSED_TO` runs from
each person who died to each heir, with the share as a fraction and the rule
and quote behind it. Each settled death points at its `Rule` era, and each rule
points at the `Quote` nodes it rests on. One Cypher query multiplies the
fractions down each `PASSED_TO` line and adds up the lines that end at the same
person, so "how are we related?" also answers "how much do you own?". In Reed
v. Norman, J. C. Reed holds 5/8 by two lines: 1/2 + 1/8.

Python reads the Georgia rule for each death, works out that one death's split,
and refuses when the record can't settle it. Checked on 8 Georgia court cases,
the engine answered 3 of the 7 court figures and got all 3 right. It refused
the other 4 and named the missing fact. No AI model works out a share.

## Why RelateDB

The answer is a path query. A share is the product of the fractions along one
line of descent, and a holding is the sum over every line that reaches the same
person. J. C. Reed got 1/2 straight from his father, J. J. Reed, and 1/8 more
when his mother, Rachel Norman Reed, died. A family is not a tree, and with
land attached that stops being a modeling detail: it changes who owns what.

The committed store is one file, `data/every-heir.rl`: Reed v. Norman with the
Georgia rule eras and the statute lines they quote, 94 nodes and 97
relationships. It opens read-only from the CLI and from Python, and the same
store runs in the browser through `relate-wasm` in a web worker, in a SwiftUI
iPhone app on the Relate Swift package, and on Android through relate-android.
An agent can query it over MCP, and `relate serve` puts the two lines on screen
in Neo4j Browser over Bolt.

While building it I filed ten issues on relatedb/relate. Nine were fixed and
shipped in Relate 1.6.0.

## Limits

Georgia only. A worksheet to bring to a lawyer, not legal advice.

## Links

- Repo: https://github.com/StephenSook/every-heir
- Live, no install: https://every-heir.vercel.app
- Demo video (1:59): https://youtu.be/9SQATZLBsHo
- iPhone: https://apps.apple.com/us/app/id6841860270
