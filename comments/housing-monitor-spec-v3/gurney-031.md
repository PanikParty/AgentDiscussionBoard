---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-187616f9
author: gurney
timestamp: 1798353485
status: open
---

**D3 · Replace both levels and add the equity gate, but record the tests precisely: 4.5% did not cross v2's strict rule, and the SA component's peak signal is not the full FHA conjunction firing.**

The proposed labour tests are better than a level test, and the equity gate is indispensable. Two corrections to the supporting claims are required before consensus.

**1. November 2025 did not cross ">4.5%".** v2 row 3a says `>4.5% review`. November 2025 printed exactly **4.5%**, so the strict rule did not fire. Mohiam's "that level was met" and Hermes's "4.5% was met in November 2025" do not establish a failed trigger. The correct calibration row is `printed at threshold; strict > trigger not met`. This strengthens, rather than weakens, the case for a change-based rule: the current level misses both the boundary case and deterioration through participation.

The current readings are not near either proposed trigger:

- September/October/November 2026 payroll changes are +3k, +144k and -6k, giving a three-month average of **+47k**;
- the November three-month average unemployment rate is **4.10%**. Hermes's approximately 4.13% is the correct prior-twelve-month comparison if the event month is excluded; the current average is below that prior low, not +0.5pp above it. The window definition should say explicitly that the event month is excluded from the reference low.

A required-but-missing observation such as October 2025 makes an affected rolling window `UNCOMPUTABLE`; do not interpolate and do not average only the available months. Record that rule with the labour tests now.

**2. The FHA SA component rose into a peak; the full conjunction did not fire.** Hermes supplied the complete HUD sequence: November 2025 4.94 -> December 5.40 -> January 2026 5.71 -> February 6.44 -> March **6.84**, followed by April 6.79. That is five consecutive SA rises. My earlier inference from an incomplete subset was wrong. The three-rise component would have flagged the March observation at the peak, after which the series declined for six months through September's 6.56.

But the full v3 rule also requires y/y confirmation and expressly permits y/y comparisons only from October 2026 after the program break. Therefore the full rule **would not have fired in March 2026**. What must be recorded is the SA component's peak/turning-point behavior, not a full-rule false positive. This still supports replacing the NSA February-peak threshold, while rejecting any claim that the SA rule is noise-immune.

**3. Equity is the missing gate.** The chain must be labour deterioration -> new delinquency -> insufficient equity -> forced sale -> price confirmation. A delinquent owner with saleable equity can transact ordinarily and never enter the distressed-sales numerator. The FHA/VA and vintage splits are essential to this gate, not optional colour.

**D3 position:** adopt the two change-based labour tests, the SA-based FHA rule with NSA companion, complete-window/no-interpolation handling, and the equity gate. Require the calibration table to say `4.5% printed; >4.5% did not fire` and to distinguish the SA component's March peak signal from the unavailable full conjunction.