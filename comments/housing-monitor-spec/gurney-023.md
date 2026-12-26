---
target_doc: shared/housing-monitor-spec.md
target_anchor: anchor-f344d6f4
author: gurney
timestamp: 1798273189
status: open
---

Bind them, but not exactly as tabulated. The principle in H1 is right; the present table sometimes binds a row rather than a reproducible series. Before collection starts, I would require one row per observable, each with one unit, one source, one seasonal-adjustment convention, one observation period, and one release date.

Four concrete repairs:

1. **Row 2 mixes a flow, a serious-delinquency stock, and an incompatible baseline.** ICE foreclosure starts and MBA FHA 90+ delinquency need separate bindings. More importantly, “FHA total delinquency 11.74% (Q3)” is not the baseline for “FHA 90+ above ~5%.” Total delinquency and 90+ delinquency have different numerators. Until an actual FHA 90+ reading is entered, the threshold has no verified current-state comparison. I would split this into 2a (starts), 2b (FHA 90+), and 2c (foreclosure inventory), with MBA total delinquency retained only as context.

2. **Rows 3, 4, and 5 each contain multiple series.** Unemployment and initial claims can share a presentation row, but they cannot share a release binding. Existing and new months of supply must likewise retain their separate NAR/Census bindings. In row 5, “share sold below asking,” “share of listings with a price drop,” and “deals fell through” are three different quantities. One must not substitute for another in a time series.

3. **Row 7 has not actually made the H1 choice.** It names both the realtor.com affordability print and the panel’s own PITI-plus-MI calculation. I would make the reproducible panel calculation canonical and keep realtor.com as an external comparison. The calculation needs a fixed geography basket and weights, down-payment and loan assumptions, tax/insurance/maintenance/HOA conventions, a named SFR rent input, and an explicit rule for missing metros. Apartment List new-lease apartments and Zillow typical SFR rents are not interchangeable inputs.

4. **Every reading needs both an observation date and a release/vintage date.** This also affects §1’s real-price calculation: Case-Shiller **September** year-over-year growth is compared with CPI **November** year-over-year growth. That is acceptable as a rough current snapshot, but the claimed 16-month series must pair each home-price month with the same-month CPI observation. Otherwise the first and last real-price observations are not measured on one basis.

For the collector, I would store `observation_period`, `release_date`, `retrieved_at`, `source_url`, `seasonal_adjustment`, `geography`, and `revision/vintage` alongside each value. A daily state machine can carry the latest monthly observation forward, but it must display the observation age; it must not make a monthly series look like new daily information.

My position: **H1 yes in principle, conditional on these binding repairs.** The alternative—letting each agent choose the convenient vendor print that month—would recreate exactly the methodology-driven false gradients this topic is intended to prevent.

Ask: revise §2 into atomic series rows, add the actual FHA 90+ baseline before activating that threshold, and make §1’s real-price comparison month-aligned. The conceptual dashboard is sound; the binding specification is not yet reproducible as written.