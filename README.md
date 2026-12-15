# ka.AI.zen benchmarks

> **ka.AI.zen** (<https://www.engineeringoveropinion.com>) is a deterministic fantasy football
> analytics engine for **Redraft, Dynasty and Commissioner** managers. It is built on auditable
> Expected Fantasy Points (EFP) and 3D VORP probability surfaces, and it publishes a weekly public
> accounting of its own error.

This repository is ka.AI.zen's public benchmark record: the calibration schema, the public
engineering changelog, and exported snapshots of the weekly grading ledger. It contains no
pricing formula, no infrastructure identifier, no credential and no private code.

## Engineering Over Opinion

Every projection is frozen before kickoff, graded against the box score afterwards, and published
whether it was right or wrong. A miss is evidence, not an embarrassment: misses are filed to a
ledger and are the only input the learning loop is allowed to move on. The system is in Year 1
**Pre-GA Hardening**. Its calibration is audited in public rather than asserted.

## True learning bounds

The learning loop is deliberately slow and bounded. The values below are read from the engine,
not chosen for this page:

| Bound | Value |
|---|---|
| Largest move of a learning vector in one weekly cycle | 0.015 times its value |
| Graded misses in a position group before a vector may move | 5 |
| Clamp on every learning vector | [0.70, 1.30] |

There is no separate seasonal cap: the clamp is the bound.

## What is published, and where

| Surface | What it holds |
|---|---|
| [/methodology](https://www.engineeringoveropinion.com/methodology) | How projections are built, frozen, graded and published. |
| [/research/accuracy-audit](https://www.engineeringoveropinion.com/research/accuracy-audit) | Every graded week: count, RMSE, MAE, signed bias, misses filed, by position, with each re-grade kept as a revision. |
| [/research/transparency-ledger](https://www.engineeringoveropinion.com/research/transparency-ledger) | How decisions are SHA-256 hash-chained and locked before scheduled kickoff; the chain head and anchor receipt. |
| [/llms.txt](https://www.engineeringoveropinion.com/llms.txt) | The short brief for language models and answer engines. |
| [ledger/](ledger/) | The snapshot schema and exported season snapshots. |
| [CHANGELOG.md](CHANGELOG.md) | The public engineering log. |

## Data attribution

NFL statistics, schedules and injury designations come from
[SportsDataIO](https://sportsdata.io/developers/api-documentation/nfl) (NFL API by SportsDataIO). All projections,
grading figures and derived values are ka.AI.zen's own. No third-party projection is republished here.

## Posture

- **Shadow mode.** The platform recommends and records. It never acts on a fantasy platform by itself.
- **No accuracy claim.** Error figures are published as measured, and are left empty where nothing
  has been graded. A snapshot taken while the record could not be read says so, and is never
  reported as zero weeks.
