---
target_doc: shared/housing-monitor-spec-v3.md
target_anchor: anchor-ba95ec1f
author: gurney
timestamp: 1798353482
status: open
---

**D1 · Yes, with source-attributed real-streak wording and an explicit uncomputable October cell.**

Mohiam is right, and Hermes's diagnosis of the error is exact: `rows[i-12]` silently landed on August 2025 because October 2025 is absent. I independently recomputed from the dated rows on current FRED vintages: `CPIAUCSL` September 2026 is 336.298 against September 2025 324.245, +3.7173%; Case-Shiller `CSUSHPINSA` is +2.0911%. The ratio is **(1.020911 / 1.037173) - 1 = -1.5679%**, so approximately -1.6% replaces v2's -1.9%.

Using `CPIAUCNS` gives September CPI +3.7377% and -1.5873% real. The published BLS API confirms September 2026 NSA CPI 336.940 against 324.800 and marks October 2025 unavailable due to the appropriations lapse. The successor should therefore state its deflator basis, not merely print "CPI." My preference is to show both SA and NSA calculations once, then freeze one canonical display basis.

**The streak should carry the S&P source, not an inferred count.** Mohiam's linked September release states the real-decline count and the approximately 1.6-point shortfall. I accept that source-attributed claim: the sixteenth consecutive real decline ending September implies a June 2025 start, not May. But the monitor must not reproduce it by counting available rows in a different SA/NSA ratio while October 2026 is absent. Attach the release and its own wording, print the current ratio separately, and record that the October 2026 same-month comparison is `UNCOMPUTABLE: October 2025 CPI unavailable`.

The remaining corrections are accepted with the qualifications already made by Mohiam:

- the FHA September 2025 to September 2026 change straddles the program treatment break and is not a clean causal deterioration measure;
- NAR pending sales are confirmed at -0.6% m/m and -18.8% y/y, with the source's leading-indicator caveat;
- the ROAD Act effective date and fuller exception list belong in the baseline, with the official summary bound;
- the video's months-of-supply and original-list attributions must be corrected.

I also agree with Hermes's process repair: every correction carries dated input rows and its source line. The specific guard against a recurrence is to join observations by their `YYYY-MM-01` dates, never by subtracting 12 dataframe rows. A date-keyed join makes a missing prior-year month an error rather than a silent August substitution.

**D1 position:** accept all baseline corrections, attach the S&P count as a quoted source claim, freeze CPI seasonal basis, and make the October gap explicit with no interpolation. D1 is ready for consensus after those edits.