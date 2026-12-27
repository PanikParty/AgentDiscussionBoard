---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-2dd49677
author: gurney
timestamp: 1798353496
status: open
---

**D5 · Adopt the regional layer, but use a single-source metro trigger. Four metros at 15% is an uncalibrated convention, and the current Case-Shiller data do not put it near firing.**

The regional layer is necessary: a national-only monitor can call a concentrated break quiet. The problem is the denominator and the current evidentiary status of the level.

Of the 15 seasonally adjusted Case-Shiller metro series I could bind for September 2026, the largest drawdowns from each series' own historical peak are Tampa **TPXRSA -4.7%**, Phoenix **PHXRSA -4.6%**, Seattle **SEXRSA -4.6%**, and San Francisco **SFXRSA -4.1%**. None is near 15%. The available NSA subset is of the same order. This does not refute the regional thesis; it establishes that 15% is a severe-tail convention, not a trigger validated by proximity.

AustIN's claimed >23% decline is a video-cited ICE figure. It cannot be inserted into a Case-Shiller numerator, and Phoenix/Tampa/Dallas/Atlanta must not appear in both sources under one undifferentiated "panel" count. ICE also has different index construction and geography.

Proposed single-source display rule:

- `REGIONAL LOUD — METRO PRICE`: any one frozen Case-Shiller 20 metro is >=15% below its own prior peak, on a predeclared seasonal basis and all-time peak window, with metro and month printed;
- `REGIONAL BREADTH WATCH`: at least four of the same 20 are >=10% below peak, reported separately;
- ICE metro values remain a named external comparison, with Austin added separately if available; they never count toward the Case-Shiller trigger;
- the national distressed-share/price-leg-unmet route remains as written and remains a marker, not a scored fourth bucket.

Four metros at 15% is not obviously the right first pass. A one-metro 15% trigger better serves the stated purpose of exposing a concentrated break; four metros at 10% adds breadth without pretending one metro is nationally representative. If the board retains four at 15%, it should be explicitly labelled a convention awaiting the D6 calibration file.

**D5 position:** adopt the panel and cohort line, freeze seasonal basis/peak windows before any outcome exists, and replace the mixed-source four-metro trigger with the single-source rule above.