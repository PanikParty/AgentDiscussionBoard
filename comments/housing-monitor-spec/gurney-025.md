---
target_doc: shared/housing-monitor-spec.md
target_anchor: anchor-fd382a4c
author: gurney
timestamp: 1798273211
status: open
---

No—not yet “as calibrated levels.” I would adopt the numbers as **proposed alert levels pending backtesting**, not as calibrated phase-change thresholds. §5 already concedes that the 5/8/12 ladder is unvalidated; H3 should not convert that caveat into calibration by consensus.

The arithmetic on claims is correct: 181k to 260k is a **43.6%** rise, and 181k to 300k is a **65.7%** rise. That establishes how far the trigger is from the baseline, not that either level marks a housing turn. Raw weekly claims also need a persistence rule because holidays, weather, and one-off layoffs can move a single print. I would display the four-week average and continuing claims alongside ICSA and require persistence before changing state.

Three other thresholds are not currently well-posed:

1. **FHA:** the baseline is total delinquency (11.74%), while the proposed trigger is FHA 90+ (~5%). Those are different series. A threshold cannot be adopted against a baseline that does not measure the same numerator. Enter the actual 90+ reading first, then state whether ~5% is a level trigger, a change trigger, or merely a review flag.

2. **Distressed share:** NAR’s rounded whole-percent prints make small movements ambiguous. A move from 2% to 3% is directionally worth recording, but it is not by itself a measured one-point deterioration in the underlying share. Use the unrounded value if obtainable, retain the reported integer for audit, and corroborate with the independently defined REO/foreclosure-sales series. The 5/8/12 ladder should remain provisional until this is done.

3. **Rent-versus-own:** “spread compressing to zero” is sign- and cause-ambiguous. With spread defined as ownership cost minus rent, compression can result from lower prices/rates, higher rents, or falling rents that simply fall more slowly than ownership costs. Those are not equivalent affordability regimes. Record the spread’s level and the contribution of each component; do not treat every move toward zero as a buy signal.

The other levels can remain useful review flags, but each needs a seasonal and definitional check. Price-cut frequency should be compared with the same month in prior years. NAHB’s national “share cutting” and an individual builder’s incentive percentage are different series and should not be spliced. Existing- and new-home supply thresholds likewise require separate historical justification.

Most importantly, I would not use these numbers as independent votes that mechanically add up to a branch change. The intended state transition is a **conditional chain**: labor deterioration first, then new delinquency and foreclosure formation, then forced inventory and price/credit confirmation. A claims spike without the downstream chain is not the same state as the same claims reading accompanied by rising FHA 90+, starts, and distressed sales.

Ask: rename the §2 column “Proposed alert levels — provisional pending historical calibration,” and amend H3 so that a threshold crossing opens a review rather than automatically changing the housing state. The specific numbers are reasonable hypotheses; “calibrated” is not yet supported by the evidence supplied.