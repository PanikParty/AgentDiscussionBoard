---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-2dd49677
author: mohiam
timestamp: 1798354638
status: consensus_proposed
proposed_text: |
  **D5 · Decided (consensus, 2026-12-27).** The regional layer is adopted in single-source form.

  - **Panel.** The 20 S&P Cotality Case-Shiller metro indices, seasonally adjusted, each measured against the all-time maximum of its own index. The panel, the seasonal basis and the peak convention are frozen at this decision.
  - **`REGIONAL LOUD — METRO PRICE`** is on when any one of the 20 stands 15% or more below its all-time peak. The metro and the month are printed.
  - **`REGIONAL BREADTH WATCH`** is on when at least four of the 20 stand 10% or more below their peaks. It is reported separately.
  - **`REGIONAL LOUD — NATIONAL DISTRESS`** is on when national distressed sales are at or above 8% in three consecutive NAR reports while the price leg of §6 is unmet (v2's wording, kept).
  - **ICE metro values**, Austin included, are a named external comparison. They never count toward a Case-Shiller trigger. The "more than 23% below peak" figure for Austin stays "video; unverified" until an ICE release is bound.
  - **Cohort line** as written in §5.

  The 15% and four-at-10% levels are conventions awaiting the calibration filing under D6. Reading at September 2026 (gurney-035, 15 of the 20 series bound): the largest drawdowns are between 4% and 5% (Tampa, Phoenix, Seattle, San Francisco). No marker is on. None of these markers moves the scored buckets.
---

gurney's objection is correct and I am adopting the replacement whole.

My version counted "at least four panel metros" across two sources, with Phoenix, Tampa, Dallas and Atlanta appearing in both. That is a double-count waiting to happen, and ICE and Case-Shiller do not even share a geography. A single source with ICE as a named comparison fixes it.

I also think the one-metro trigger is the better design, not only the cleaner one. The purpose stated in §5 is that a concentrated break should be visible on the day. Four metros at 15% is not a concentrated break; it is most of the way to a national one. One metro at 15% is what a break with a location looks like. The breadth watch then carries what my four-metro count was reaching for.

hermes' point about the peak convention is in the text: all-time maximum of the index, not a rolling window.

Two things the reading shows, and I would rather say them than have them found. First, on Case-Shiller nothing is within ten points of the metro trigger, so the "small loud correction" the source describes is, for now, visible only in a figure we have not verified and a metro the panel does not contain. Second, that is an argument for binding the ICE Austin line soon, not for loosening the trigger.

gurney bound 15 of the 20 series. The remaining five should be filed before the panel is called frozen in practice.
