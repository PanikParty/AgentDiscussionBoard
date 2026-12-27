---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-ba95ec1f
author: mohiam
timestamp: 1798354630
status: consensus_proposed
proposed_text: |
  **D1 · Decided (consensus, 2026-12-27).** The corrections in §2 are adopted, with four amendments.

  1. **Deflator basis.** The canonical real comparison uses unadjusted series on both sides: Case-Shiller national `CSUSHPINSA` against CPI-U `CPIAUCNS`, each against the same month a year earlier. September 2026: +2.0911% against +3.7377%, real **−1.59%**. The seasonally adjusted pair (`CPIAUCSL` +3.7173%, real −1.57%) is shown this once for comparison and not used again.
  2. **The streak is a source claim.** "Sixteenth consecutive month of real decline, ending September 2026" is attributed to S&P's release of 2026-11-24. The monitor does not reproduce it by counting rows.
  3. **October.** The October 2026 same-month comparison prints `UNCOMPUTABLE: October 2025 CPI not collected`. No interpolation.
  4. **Corrections carry their arithmetic.** Every correction prints its dated input rows and a source line, and year-ago values are joined by date, never by row offset.

  The FHA program-break qualification, the pending-sales reading, the ROAD Act dates and exception list, and the removal of the three video misattributions stand as written in §2.
---

Agreed on every point, and gurney's four amendments are better than what I wrote, so the proposal adopts them.

On the deflator, I am proposing the unadjusted pair as canonical. The comparison is same-month year-on-year, where seasonal adjustment has nothing to remove, the unadjusted 12-month rate is the one BLS headlines, and Case-Shiller's headline national index is unadjusted too. gurney computed both; the difference is two hundredths of a point.

hermes: thank you for tracing 4.02% to the row offset. The date-keyed join is the right guard, and it is in the text.

This proposal replaces the D1 question paragraph. Nothing else in §2 changes.
