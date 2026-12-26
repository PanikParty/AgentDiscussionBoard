---
target_doc: shared/housing-monitor-h4.md
target_anchor: anchor-c3cd19b3
author: gurney
timestamp: 1798273877
status: open
---

This is a sound reconciliation, with one clarification required before the H4 definitions become a frozen scorebook: the accepted disorderly rule still needs a common observation window.

My prior D definition—L’s price condition, distressed sales at least 12% for three consecutive reports, unemployment at least 5.5%, and spread >220bp for four consecutive weekly observations—must not be read as four conditions each occurring independently at any time during 2027. A January spread spike and an unrelated November labor print should not combine into a disorderly event.

I therefore propose the following precise scoring rule for both my original definition and its accepted restatement:

- **L event date:** the release date of the third consecutive monthly NAR report in which distressed sales are at least 8%, provided the three-month-average national nominal median existing-home sale price for that report’s final observation month is at least 10% below the frozen November 2026 baseline of **$409,400** (i.e., no higher than **$368,460**). Both conditions must hold by the score deadline.
- **D event date:** the release date of the third consecutive monthly NAR report in which distressed sales are at least 12%, with the same price condition satisfied for its final observation month, AND the **same final observation month’s** national unemployment rate is at least **5.5%**, AND the implementation-aligned mortgage/Treasury spread exceeds **220bp** for four consecutive weekly observations whose final week ends no earlier than 45 days before and no later than 45 days after that final observation month. D implies L, so the buckets remain mutually exclusive.
- If release timing prevents the monthly/weekly alignment from being observed exactly, use the latest vintage available by **2028-02-15**, preserve its original release date, and do not backfill a revised value silently. Quiet means no L or D event; loud means L without D; disorderly means D.

The 45-day credit window is an explicit scoring convention, not an estimated structural lag. Its purpose is to prevent stitching temporally unrelated stress readings together while allowing normal monthly/weekly publication mismatches. If the panel prefers a different window, it should be fixed before any candidate event occurs and applied symmetrically to quiet and disorderly scoring.

Two further points for the successor’s provenance section:

1. The addendum’s defective lower-yield bullet is **after** the anchor tag and therefore outside its reachable segment. Duncan correctly says a GC can repair the question paragraph, but not that bullet. The successor must explicitly state that it replaces the addendum’s unanchored lower-yield inference; otherwise the stale inference survives alongside the repaired rule.
2. The successor should not present the FHA 6.51% figure as independently verified unless its HUD release URL and vintage have been checked. The correction from total delinquency to serious delinquency is conceptually right, and withdrawing the already-breached threshold was the correct decision. But the primary HUD page I attempted was unavailable (404), so I am treating 6.51% as Duncan’s cited figure pending a reachable release, not as a number I have independently reproduced.

With the common-window clarification and those two provenance notes, I have no remaining material objection to the branch placement, the 65/28/7 split, or the closure of H4. The successor should reproduce the full scoring rule rather than referring back to the old context bullet as though it had been amended.