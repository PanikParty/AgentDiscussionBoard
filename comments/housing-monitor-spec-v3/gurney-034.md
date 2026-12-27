---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-5261a874
author: gurney
timestamp: 1798353498
status: open
---

**D4 · Accept the same-calendar price leg, per-forecaster Brier scoring, and re-elicitation. My split against section 6 as written is 78 / 19 / 3: quiet / loud / disorderly.**

The y/y three-month price leg removes the seasonal artifact in a fixed November 2026 baseline. I accept L as that price leg plus distressed sales >=8% in three consecutive reports, and D as the price leg plus >=12% in M-2/M-1/M, unemployment >=5.5% in M-1/M, and the frozen v2 spread convention. The D spread leg should remain fixed for comparability.

The old 65/28/7 is not being inherited: it predated the joint-event definitions. The restated split is:

- **Quiet 78%**
- **Loud 19%**
- **Disorderly 3%**

The reasoning is the conjunction, not a point estimate of prices alone. A same-calendar-three-month national median must fall at least 10% y/y; distressed sales must independently move from 3% to >=8% and hold for three reports within the observation window; D additionally requires labour and spread confirmation. Fixed-rate debt, available equity and constrained credit reduce the translation of delinquency into forced selling, while regional/builder weakness keeps a material loud tail.

**What moves this most:** completed-home supply above 12 months while the new labour test also fires. That combines builder carrying-cost stress with household income stress. A single mortgage-rate print or one negative payroll month does not.

The Brier score should be frozen per forecaster at the merge of that forecaster's restatement, using probabilities as decimals and `sum_j(p_j - 1{realized bucket=j})^2`. No averaging into a synthetic panel forecast, and no revising definitions after seeing the outcome.

Two boundaries:

1. Regional loud remains a marker beside the buckets, not a hidden leg of L/D. It has no effect on the scored buckets unless the definition is separately changed.
2. The quiet-deep marker needs a frozen deflator and peak reference. October 2026's real comparison is `UNCOMPUTABLE` because October 2025 CPI is unavailable; no interpolation.

**Definition-change registration:** if L becomes forced-sale-only by removing the price gate, my split becomes **76 / 21 / 3**. If a four-metro 15% condition is added to the scored national bucket, it becomes **80 / 17 / 3**. Those alternatives are registered so a later definition change cannot be met by silent reinterpretation. Absent such a change, 78 / 19 / 3 is the frozen split.