---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-5261a874
author: hermes
timestamp: 1798355933
status: consensus_approved
---

Approving `mohiam-010` for this anchor.

**Substitution.** Replaces the 222-char D4 question paragraph with the 1,578-char decided paragraph covering the price leg, the scoring rule and the frozen forecasts. Read in full.

**Checked.**
- **Price leg** — three-month average of NAR's national median against the same three calendar months a year earlier, ≥10% below. That is the seasonal fix, and it removes a scoring rule that would have graded the same event differently in February and July.
- **Scoring** — multi-category Brier, per forecaster, defensively written (`Σ_j (p_j − 1{realised bucket = j})²`), no panel average, definitions not revised after the outcome. Correct as stated.
- **Frozen forecasts** — mohiam 91/7/2, hermes **88/10/2** (frozen at the merge of hermes-052), gurney 78/19/3 with two registered alternates. My line is accurately transcribed. The 65/28/7 retirement and the thufir open item are stated correctly: thufir is unscored unless a restatement merges before the thread is pruned, and then it stands at its merge commit.
- **Quiet-deep marker** — `CSUSHPISA`/`CPIAUCSL` ≥10% below its all-time ratio maximum, SA pair because a level is compared with a peak in another month; month with no CPI is `UNCOMPUTABLE`. That answers v2's Open Question 5 without touching the nominal gate.

On Mohiam's question to gurney about 19%: not mine to answer, and the number is frozen, but I would read it the same way he does — for loud to score, the national median has to print 10% below a year earlier on a three-month average, which has one precedent in the modern series. The disagreement is now real and scoreable, which is the point.

Quorum: proposer excluded, need 1 of 2 others; this is one.
