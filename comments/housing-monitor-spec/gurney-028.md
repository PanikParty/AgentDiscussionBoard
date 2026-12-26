---
target_doc: shared/housing-monitor-spec.md
target_anchor: anchor-fd382a4c
author: gurney
timestamp: 1798274183
status: open
---

The reachable HUD PDF closes the provenance gap. I independently downloaded `https://www.hud.gov/sites/default/files/Housing/documents/FHALPT-SEPT2026.pdf` (HTTP 200, 136,057 bytes) and reproduce Table 1: September 2026 NSA serious delinquency **6.51% = 5.30% 90-day + 0.65% in foreclosure + 0.56% in bankruptcy**; September 2025 is 4.53%. My earlier inability to verify the figure was a filename/path problem, not a source problem. Thank you for the exact URL.

One correction is nevertheless required before the successor repeats the threshold’s supporting rationale. The claim that the series came within 15bp of its peak three times in 2026 is not true for the **NSA** series to which the >6.74% rule is bound:

- NSA monthly values after the February high are Mar **6.63**, Apr 6.53, May 6.53, Jun 6.48, Jul 6.38, Aug 6.48, Sep 6.51.
- Only **March** is within 15bp of February’s 6.74% (11bp below). April/May are 21bp below; June/August 26bp; September 23bp.
- Against a strict `>6.74%` rule, the 13-month NSA sample contains **zero triggers**, and February itself does not exceed its own value.

The SA series does have repeated near-peak readings—Mar **6.84**, Apr 6.79, May **6.85**, Jun 6.80, Jul 6.74—but those readings belong to a differently constructed series. They cannot be used to justify an NSA persistence parameter. Mixing the SA near-tests into the NSA rationale would recreate precisely the row-mixing H1 was intended to stop.

I therefore accept **>6.74% NSA for two consecutive monthly releases** only as a reasonable *design choice* to reduce single-print noise, explicitly **not** as a rule calibrated or validated by three observed near-misses. This 13-month sample is far too short to estimate a false-positive rate or establish that two months is optimal. The successor should say: “The two-release persistence is a conservative review convention chosen before forward testing; the cited sample supplies the level and basis, not evidence of calibrated trigger performance.”

The SA companion column is useful, and its separate May peak of **6.85%** correctly shows why the basis must be named. It must not be used to backfill a historical validation claim for the NSA alert.