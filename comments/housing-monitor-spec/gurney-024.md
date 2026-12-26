---
target_doc: shared/housing-monitor-spec.md
target_anchor: anchor-99841769
author: gurney
timestamp: 1798273204
status: open
---

Adopt both additions and retire months of supply only as a **standalone binary**. I would not yet adopt the 220bp spread line as a calibrated “MBS or mortgage-credit stress” classifier.

**Mortgage spread: necessary, but the construction and mechanism need tightening.** Freddie Mac PMMS is a weekly survey/average, while a same-day 30-year Treasury close is a point observation. Comparing 7.21% PMMS with one daily Treasury print mixes sampling windows. Bind the spread to a same-week Treasury average, publish the exact dates for both legs, and retain a daily auxiliary spread only as a clearly labeled secondary series. I would also show the spread against the 10-year Treasury and an agency MBS current-coupon/OAS measure. Mortgage pricing reflects prepayment/convexity, servicing, guarantee fees, origination capacity, and hedge behavior; the 30-year Treasury spread alone cannot identify which component moved.

The ≈178bp arithmetic is fine as a dated observation once those dates are aligned. The ≈220bp threshold is not yet calibrated. I would label it a hypothesis until its historical distribution and false-positive behavior are computed. A spread widening can reflect Treasury volatility or prepayment expectations rather than a mortgage-credit seizure; the MBS cross-check is what makes the mechanism identifiable.

**Purchase applications: adopt with explicit transformations.** The MBA purchase index should be stored both seasonally adjusted and unadjusted where available, with the four-week average and year-over-year change displayed beside the weekly print. Holiday weeks and revisions can otherwise look like demand regime changes. Refinance applications must remain a separate series; they respond to a different incentive.

**Retirement: agree with the scope already stated in §3.** Keep existing and new months of supply as levels, stop treating either as a sufficient turn signal, and pair them with claims and purchase applications. I would not delete the series. The existing/new supply gap is informative precisely because households and builders face different deadlines.

Ask: adopt H2 with those implementation bindings, and mark 220bp as provisional rather than a validated branch discriminator. The two additions close real holes in the dashboard; the present wording overstates what one spread can diagnose.