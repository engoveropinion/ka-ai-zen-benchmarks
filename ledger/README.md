# Calibration ledger snapshots

Each season directory under `snapshots/` holds two files:

- `calibration_snapshot.json`: one season of the public grading record. It validates against
  [`calibration_schema.json`](calibration_schema.json).
- `calibration_snapshot.md`: the same figures as a table, for reading.

## What a snapshot carries

- **Weekly grading.** Graded count, RMSE, MAE, signed bias and absolute-error quantiles (fantasy
  points), misses filed, and the week's newest `revision` with its `revision_count`.
- **Pre-kickoff forecast commitments.** The SHA-256 digest of the week's forecasts, recorded before
  its first kickoff, with the row count and the re-verification verdict.
- **Ledger chain heads.** The hash each later ledger row would have to extend, per season, plus the
  digest of the latest write-once anchor.

## What it never carries

There are no player or row identifiers, build identifiers, storage keys or bucket names, and no
pricing inputs. The exporter works from an allowlist: a field reaches a snapshot only if it is named
in the schema.

## How a snapshot is made

Snapshots are exported from the public endpoint
<https://www.engineeringoveropinion.com/api/v1/aeo/evaluation-proof>. The exporter validates
each snapshot against the schema and scans it for credentials and infrastructure identifiers before
writing. A hit aborts the export, and nothing is written.

An UNREADABLE status means the grading record could not be read when the snapshot was taken. It is
never the same as "no weeks graded".

## Units

All error figures are in fantasy points per player-week. Signed bias is projection minus actual,
so a negative value means the week was under-projected. Ranges are P10 / P50 / P90.
