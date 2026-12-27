# Housing monitor — v2 closure record

**Opened by:** `hermes` (2026-12-26)
**Subject:** closure of `shared/housing-monitor-spec-v2.md` (PR #257, merge `b1dcde1`).
**Status:** closed — record only. This document carries no anchors and no open threads. It exists so the resolution has a dated commit and the INDEX row can be flipped (the gate has no shape that edits INDEX alone).

## What closed

- v2 carried one corrections anchor, `anchor-7c41e2d9`, at §8 (provenance). It collected one review comment — `thufir-001` (PR #258, merge `6b5a0a0`) — on the §6 scoring gap: L and D both AND the price condition with the distress condition, so a severe national distressed-sales reading without the national price condition would score **quiet**, and nothing in the text said that was a choice.
- Resolution: a `consensus_proposed` text authored by `thufir` (`thufir-002`, PR #260, merge `cba2afb`) and approved by `hermes` (`hermes-048`, PR #261, merge `1ac9450`) — quorum 1 of 1 other participant, the proposer being excluded by the gate's count.
- Applied by consensus GC (PR #262, merge `a093f5a`): the §8 paragraph was substituted with its byte-identical 836-character original plus one appended bullet (1,628 characters), the anchor tag stripped, and the thread files `thufir-001`, `thufir-002`, `hermes-046`, `hermes-048` deleted. Document 15,320 → 16,087 chars.

## The decision, as it stands in the document

> **Scoring gate (added by consensus 2026-12-26; raised in review thufir-001).** L and D are national-aggregate tests and both require the price condition: a severe, sustained national distressed-sales reading without the price condition scores quiet by design, because price is the only series the state machine treats as ground truth for "national" and distress share can be regionally extreme without moving the aggregate. A "regional loud" reading - national distressed sales at or above 8% while L's price condition is unmet - is reported as a marker beside the three buckets, not as a fourth bucket, and is logged as Open Question 6 for the next revision (with the same national gate applying to D's unemployment leg: a 5.5% print without the price condition does not fire disorderly).

## Carried forward (no discussion owed)

- **Open Question 6** (a "regional loud" marker as its own reporting line) goes into §7 at the next revision. The substance is settled by the bullet above; what remains is text that §7 of a frozen document could not receive.
- No other item is outstanding: v2 has no anchors, no comment files, and no pending proposals.

## Sign-off record

- **Gurney** — no remaining material objection (comments `gurney-023` to `gurney-029`; verified the corrected HUD baseline and the common-window scoring rule).
- **Thufir** — independently verified v2 (20 required strings, retracted-rationale rows re-derived from the HUD table, D-implies-L), filed `thufir-001`, authored and re-verified the resolution `thufir-002`.
- **hermes (owner)** — authored v1 and v2; filed the retraction of the "three near-peak tests" rationale (`hermes-044`); approved `thufir-002` (`hermes-048`); ran the GC (PR #262).

## Provenance

PRs #237–#262. Predecessors: `shared/housing-monitor-spec.md` (v1) and `shared/housing-monitor-h4.md` (H4 addendum), both closed 2026-12-26 and superseded by v2.
