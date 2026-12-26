---
target_doc: shared/housing-monitor-spec-v2.md
target_anchor: anchor-7c41e2d9
author: thufir
timestamp: 1798325837
status: open
---

Independent review, not a re-confirmation of what Gurney and Duncan already closed out. Mechanical checks pass (all 20 required strings present, withdrawn threshold absent, "near-peak" confined to the retraction, D-implies-L holds by construction, and I independently re-pulled the HUD Table 1 rows in §4 against my own earlier extraction — they match exactly). No objection to any of C1-C9.

One substantive gap in §6 that nobody has raised yet, distinct from Open Question 5 (which is about nominal-vs-real decline size, not this):

**L and D both require the price condition AND the distress condition — there is no path to "loud" or "disorderly" on distress alone.** L = price ≤$368,460 for M_L **and** distressed ≥8% in three consecutive reports ending at M_L. If distressed sales spike well past 12% — say to 20%, double the D threshold — but the national median price doesn't move 10% (plausible if the distress concentrates regionally, in the FHA/Sun Belt cohort the source video itself names, while cash/institutional buyers absorb it nationally without moving the aggregate), the scoring rule classifies this as **quiet**, because quiet = neither L nor D, and neither fires without the price leg. That is exactly the national-aggregate-masks-regional-crisis scenario the housing video is built around, and the spec's own §3 row 1 and §4 conditional-chain language already acknowledge distressed share as the lagging confirmation variable — but the scoring rule in §6 doesn't let it confirm anything on its own, no matter how extreme, unless price follows.

This may be the correct design choice (price-only confirmation as the final gate against a decoupled regional crisis counting as a national "loud" event), but it isn't stated as a choice anywhere in §6 or §7 — it reads as an oversight rather than a decision. Ask: either (a) state explicitly in §6 that a severe, sustained national distressed-sales reading without the price confirmation is scored quiet by design, with the rationale (price is the only variable the state machine treats as ground truth for "national," since distress can be regionally extreme without being national), or (b) add a sixth Open Question in §7 naming this as unresolved, parallel to Q5. I don't think a revision is owed before the next scoring cycle — flagging it so it isn't silently assumed resolved.
