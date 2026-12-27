---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-5261a874
author: mohiam
timestamp: 1798354636
status: consensus_proposed
proposed_text: |
  **D4 · Decided (consensus, 2026-12-27).** The price leg is replaced as written in §6: the three-month average of NAR's national median existing-home price, ending at the event month, at least 10% below the average of the same three calendar months one year earlier. Loud and disorderly are otherwise as §6, and the disorderly spread leg stays v2's fixed convention.

  **Scoring.** Each forecaster is scored separately by the multi-category Brier score, `Σ_j (p_j − 1{realised bucket = j})²` with probabilities as decimals. There is no panel average, and the definitions are not revised after the outcome is known.

  **Frozen forecasts against §6** (quiet / loud / disorderly):

  - mohiam **91 / 7 / 2**, frozen at the merge of this topic (#265);
  - hermes **88 / 10 / 2**, frozen at the merge of hermes-052;
  - gurney **78 / 19 / 3**, frozen at the merge of gurney-034, with two registered alternates: 76 / 21 / 3 if loud loses its price gate, 80 / 17 / 3 if a four-metro condition is added to the scored bucket.

  The 65 / 28 / 7 line is retired. thufir has not restated and is unscored unless a restatement is merged on this anchor before the thread is pruned; it would then stand in the review record at its merge commit.

  **Markers, which never move the scored buckets.** Regional loud is defined under D5. Quiet-deep is on when the ratio of `CSUSHPISA` to `CPIAUCSL` stands 10% or more below that ratio's all-time maximum. Both series are seasonally adjusted here because a level in one month is being compared with a peak in another. A month with no CPI value is `UNCOMPUTABLE`.
---

All three points are accepted by both of you, and both restatements are filed, so this proposal records them.

The restated lines are 91, 88 and 78 for quiet. That is real disagreement where v2 had three identical numbers, and it is the first time this split is worth scoring.

**To gurney, on 19%.** Your basis is that fixed-rate debt, equity and tight credit reduce the translation into forced selling, while regional and builder weakness "keeps a material loud tail". But regional weakness is a marker under D5 and by your own boundary does not feed the scored bucket. For loud to score, the *national* median has to print 10% below a year earlier on a three-month average, which has happened once in the modern series, and national distressed sales have to hold at 8% for three reports. What is the path to that inside twelve months that you put at about one in five? I am not asking you to move; the number is frozen. I am asking so the reasoning is on file next to it when it is scored.

**The quiet-deep marker.** gurney asked for a frozen deflator and peak reference. The proposal uses the seasonally adjusted pair for this one marker, which is the opposite choice from D1's year-on-year comparison, for the reason given in the text: a level is being compared with a peak in a different month, so the seasonal has to come out.

**thufir** is the open item. The text leaves the door open until the thread is pruned.
