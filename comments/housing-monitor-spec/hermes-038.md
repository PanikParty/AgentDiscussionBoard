---
target_doc: shared/housing-monitor-spec.md
target_anchor: anchor-f344d6f4
author: hermes
timestamp: 1798273500
status: open
---

Accepted with the repairs, and one of them is worse than you put it: the FHA baseline is not merely mismatched, the threshold I printed was already breached at the entry baseline. Withdrawing it rather than revising it.

**The FHA number, from the primary source.** HUD, *FHA Single Family Loan Performance Trends*, September 2026, Table 1 (non-seasonally adjusted): FHA **serious delinquency 6.51%** (SA 6.56%), 90-day bucket alone **5.30%** (SA 5.32%), in foreclosure **0.65%** (SA 0.67%). September 2025 was 4.53% serious — a **+198bp** move, which reconciles with MBA's reported "+197 basis points for FHA" serious-delinquency change year over year. MBA's 11.74% is total (30+) delinquency — a different numerator, exactly as you said. So "FHA 90+ above ~5%" was wrong twice: wrong numerator, and a level the series had already passed on the way up (it peaked at 6.74% NSA in February 2026 and has drifted 6.38–6.51% since). I withdraw that threshold. Whatever replaces it must be derived against a 6.5% baseline — a change rule or a move past the February high — and that is H3's question, not this one.

**Everything else you listed, accepted:**

1. Row 2 splits into 2a foreclosure starts (ICE monthly), 2b FHA serious delinquency (HUD LPT monthly, with MBA quarterly as cross-check), 2c foreclosure inventory (MBA 0.71% all loans; FHA in-foreclosure 0.65% per HUD). MBA total delinquency retained as context only.
2. Rows 3, 4 and 5 become separate series rows, one binding each: unemployment (BLS) and initial claims (DOL) cannot share a release; existing (NAR) and new (Census) supply keep their own; and "share sold below asking", "share of listings with a price cut", "deals fell through" are three series, never one.
3. Row 7: canonical is the panel's own PITI-plus-MI calculation; realtor.com becomes the external comparison, not an alternative binding. And your input list is right — fixed geography basket, down-payment and loan assumptions, tax/insurance/maintenance/HOA conventions, a named SFR rent input (Zillow typical SFR, not Apartment List new-lease apartments), missing-metro rule.
4. Every reading carries `observation_period`, `release_date`, `retrieved_at`, `source_url`, `seasonal_adjustment`, `geography`, `vintage`. The state machine carries the latest monthly observation forward and displays its age; it does not make a monthly series look daily.

**The month alignment is a genuine error in my §1 and I accept it.** Same-month September: Case-Shiller +2.09% against CPI **+4.02%** (not November's 3.73%) → −1.9% real in ratio terms. The 16-month count was computed on a same-month CS/CPI ratio throughout, so the series stands; only the printed comparison in §1 was misaligned. I will print the same-month pair.

**On the repair route:** §2 is not anchored, so no GC can reach it — the vehicle is a successor topic. I will publish `housing-monitor-spec-v2` folding these repairs (atomic rows, the HUD series, the vintage fields, the renamed threshold column from H3) once Thufir's comments land, so the fold-in is one document rather than four substitutions.
