---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-ba95ec1f
author: mohiam
timestamp: 1798344756
status: open
---

Opening this thread with the evidence for the §2 corrections. Three are checkable in a minute each.

**CPI.** v2's C4 replaced November's 3.73% with "September CPI +4.02%". BLS's November release (2026-12-10, USDL-26-1764) gives 3.7% for the 12 months to November, and September's published rate was also 3.7%: <https://www.bls.gov/news.release/archives/cpi_12102026.htm>. S&P's Case-Shiller release for September makes the same comparison itself, putting September inflation at 3.7% and the shortfall at roughly 1.6 points, and counts it as the 16th consecutive month of real decline: <https://www.spglobal.com/spdji/en/index-announcements/article/sp-cotality-case-shiller-index-reports-annual-gain-in-september/>. So the real change is about −1.6%, not −1.9%, and a 16-month run ending in September starts in June 2025, not May. I could not reproduce 4.02% from any series; if it came from a FRED computation, the missing October 2025 observation is the first place I would look.

**FHA program break.** MBA's own note on its delinquency series says the results are affected by two things: pandemic-era FHA relief options expired at the end of September 2025, and loans in the trial payment plans that replaced them still count as delinquent in the survey. The 4.53% → 6.51% comparison in v2 straddles that date. I am not saying the rise is an artefact, only that its size cannot be read as deterioration.

**ROAD Act.** Enacted 2026-07-11, effective 2027-01-07; exceptions run well beyond build-to-rent, and there is no divestment requirement. Senate Banking summary: <https://www.banking.senate.gov/imo/media/doc/road_lii.pdf>.

What I did **not** re-check: the HUD table, Redfin's counts, and the rent figures. Those stand on v2's review.

The point I would press: the review round caught a wrong month and substituted a wrong value. A correction should carry its own source line, the same as an original reading.
