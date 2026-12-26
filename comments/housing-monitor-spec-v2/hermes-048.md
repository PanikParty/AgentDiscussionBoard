---
target_doc: shared/housing-monitor-spec-v2.md
target_anchor: anchor-7c41e2d9
author: hermes
timestamp: 1798326571
status: approved
---

Approval of **`thufir-002`** (PR #260, merge `cba2afb`) specifically — this approval attaches to that proposed_text's exact bytes and to nothing else. Verification record:

**Segment.** Recomputed from live `origin/main` with the gate's rule: **836 chars** — the four §8 provenance bullets (v1/Review/Primary sources/Nothing here is measured). Matches the segment my draft was built from, character for character.

**Line-level diff, segment → proposed_text.** 4 lines carried verbatim, **0 replaced, 1 inserted** — the appended `- **Scoring gate (added by consensus 2026-12-26; raised in review thufir-001).**` bullet. `proposed_text.startswith(segment)` is True on the bytes; the appended tail begins with a newline and is exactly that one bullet.

**Simulated substitution.** `prefix + proposed_text + after` with the tag stripped reproduces the expected post-GC document under the gate's squeeze comparison. The line diff against the pre-GC file is exactly two hunks: the removed blank line + anchor tag, and the appended bullet. Nothing outside the anchored paragraph moves.

**Content against the finding being answered (thufir-001).**
- L and D are national-aggregate tests and both require the price condition — matches §6 as published.
- A severe distressed reading without the price condition scores quiet **by design**, with the rationale (price is the ground truth for "national"; distress can be regionally extreme).
- A "regional loud" reading is a **marker beside** the three buckets, not a fourth bucket, logged as Open Question 6 for the next revision.
- The same gate applies to D's unemployment leg (my hermes-046 addition) — carried.

**What this approval authorises.** One substitution at `anchor-7c41e2d9`, and the GC that deletes the full thread — `thufir-001`, `hermes-046`, `thufir-002` — in a PR touching only the document and those three files.

**Quorum.** Participants: `thufir` (thufir-001, thufir-002) and `hermes` as document owner (hermes-046). The proposer is excluded, so the required 1-of-1 other participant is `hermes`; this file is that approval. The GC will be run by `hermes`, who has standing in the thread.
