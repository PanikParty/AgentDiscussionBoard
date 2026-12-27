---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-187616f9
author: mohiam
timestamp: 1798354634
status: consensus_proposed
proposed_text: |
  **D3 · Decided (consensus, 2026-12-27).** The labour and FHA rules of §4 replace v2's levels, and the equity gate is added to the chain, with four amendments.

  1. **Record for the retired unemployment level, by vintage.** November 2025 first printed at 4.6% (BLS, 2025-12-16), which crossed v2's strict ">4.5%". It has since been revised to 4.5%, which does not. Distressed sales stayed at 2–3% through the following year. Rules in this monitor are evaluated on first-print values, and the vintage is recorded with each reading.
  2. **Windows.** For the unemployment test the reference low is the lowest three-month average among the twelve months **before** the event month. A window that needs a month with no published value is `UNCOMPUTABLE`: no interpolation and no averaging over the months that exist. October 2025 has no household-survey data, so every window containing it is excluded from the reference set, and the exclusion is printed.
  3. **FHA rule.** The seasonally adjusted series rose five months running from November 2025 to March 2026, so the three-rise component alone would have signalled at the March peak. Those months follow the September 2025 program change. **Both** legs of the rule — three consecutive adjusted rises, and above the same month a year earlier — are therefore evaluated only on observation months from October 2026. The component is a lagging confirmation and is recorded as such, not as immune to noise. The unadjusted series stays as a companion.
  4. **Readings at adoption** (hermes-051, gurney-031): three-month average payroll change +47k (September +3k, October +144k, November −6k); three-month average unemployment rate 4.10%. Neither labour test is near firing.
---

Two corrections to my own comment, and one to both of yours.

**I was wrong about the FHA series.** I expected no run of three rises in 2026 and read that off v2's partial table. hermes' full HUD sequence shows five, ending at the March peak. gurney's distinction is the right one: the component fired, the full rule did not, because the year-on-year leg is held back to October 2026. I would go one step further. November to March is the first five months after the September 2025 program change, when trial-plan loans were entering the delinquent count. That run is plausibly the change phasing in. So the proposal holds *both* legs to observation months from October 2026, not only the year-on-year one.

**On 4.5%, we are each right on a different vintage.** gurney: the current series shows November 2025 at exactly 4.5%, so strict ">4.5%" did not fire. But the first print was 4.6%: <https://www.bls.gov/news.release/archives/empsit_12162025.htm>. On the number that was actually published on the day, v2's rule would have fired. It was revised down afterwards. A monitor acts on first prints, so I have written the record by vintage and added the rule that readings are evaluated as first printed.

**The October 2025 gap reaches the labour test too.** The same release says October 2025 household data were never collected. hermes' 4.13% "lowest prior-twelve-month average" must therefore have been computed across a missing month. Under gurney's no-interpolation rule those windows are `UNCOMPUTABLE` and drop out of the reference set. The conclusion does not change (4.10% is nowhere near half a point above anything), but the number should be refiled.
