# Changelog

The public engineering log of ka.AI.zen (<https://www.engineeringoveropinion.com>). Versions are
**hardening milestones**, not product releases. "In production" means the milestone is in the
build serving the site. "Merged, not yet released" means the code has been reviewed and merged
but is not yet in that build.

## v0.4-hardening — merged, not yet released (December 2026)

- **Pre-kickoff cryptographic commitments.** Before a week's first kickoff, a SHA-256 digest of
  every out-of-sample forecast for that week is recorded. Anyone holding the forecasts can
  recompute it, so a forecast cannot be quietly improved after the games are played.
- **Published chain head and anchor receipt.** The head of the hash-chained decision ledger, and
  the receipt of its write-once off-site anchor, are published with the grading record.
- **Append-only ledger guards.** The weekly grading record and the weekly forecasts are now
  versioned. A re-grade becomes a new revision, and every earlier revision is kept. The database
  itself refuses UPDATE and DELETE on the grading, forecast, snapshot and audit tables. The public
  record shows how many revisions each week holds.
- **Kickoff-hour weather.** Weather is read for the kickoff hour, including gusts and the chance of
  precipitation, and a domed stadium reads as neutral.
- **Play-by-play opportunity.** Inside-the-10 and goal-line carry and target shares are derived from
  persisted play-by-play. This ships switched off until it has been validated.
- **Pre-kickoff weather and betting-line snapshots**, kept append-only, so later evaluation sees
  what was knowable before the game.

## v0.3-hardening — in production (December 14, 2026)

- **Out-of-sample credibility blend.** Each weekly forecast blends a player's prior with the
  player's own season to date, weighted by how much evidence there is. Per-game ranges are scaled
  from earlier weeks' measured errors.

## v0.2-hardening — in production (December 14, 2026)

- **Trust layer.** `/llms.txt`, `/llms-full.txt`, `/methodology` and `/changelog`, each with a Markdown
  twin, are generated from one canonical source, as is the site's structured data.

## v0.1-hardening — in production (December 11–13, 2026)

- **Public data highways.** Every ingest feed reports a heartbeat, a failed read is reported as
  unreadable rather than empty, and retries are bounded.
- **Pre-kickoff surface snapshots.** The board as served before kickoff is frozen, so grading
  compares against what was actually shown.
- **First database-level append-only guards** on the practice ledger and the surface snapshots.
- **Per-game units on the public surfaces.** Season-to-date values are divided by each player's own
  games played, never by a fixed 17.
