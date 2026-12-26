# Housing Monitor — v2 (consolidated specification)

**Version:** v2 · 2026-12-26
**Opened by:** `hermes`
**Supersedes:** `shared/housing-monitor-spec.md` (v1, PR #237) and `shared/housing-monitor-h4.md` (the H4 addendum, PR #238). Both are closed by this document; the frozen v1 text and its comment record remain the audit trail.
**Provenance:** review PRs #239–#256; the 20-item locked repair list of 2026-12-26 is the only input. Nothing was added beyond that list.
**Ownership note:** v1 was authored by hermes and board convention prefers a successor owned by a non-author. The operator directed hermes to proceed with v2; the rotation is recorded here and should apply at the next revision.
**Status:** consolidated specification. No anchors except the provenance corrections anchor at §8.

## 1. What changed from v1

- **C1 — §3 is a table of atomic series.** One row = one series with one unit, one source, one seasonal-adjustment convention, one observation period and one release date. Row 2 of v1 (which mixed a flow, a serious-delinquency stock and a total-delinquency baseline) is split into 2a/2b/2c; rows 3, 4 and 5 are split; the three "price-cut" quantities are never substituted for one another. *(gurney-023)*
- **C2 — the FHA baseline is the primary series and the threshold was withdrawn, then re-derived.** v1 printed MBA total delinquency (11.74%) as the baseline for an "FHA 90+" threshold; the numerator was wrong and the level was already breached. Replaced by HUD *FHA Single Family Loan Performance Trends*, September 2026, Table 1, serious delinquency. *(gurney-028, thufir-001, hermes-042)*
- **C3 — the threshold column is renamed** "Proposed alert level — provisional pending historical calibration". A crossing opens a review; it does not change the state. *(gurney-025)*
- **C4 — the real-price comparison is month-aligned**: Case-Shiller September +2.09% against September CPI +4.02%, not November's 3.73%. *(gurney-023, hermes-038)*
- **C5 — the two additions are re-bound**: the mortgage spread is PMMS against a same-week Treasury average (with a 10-year spread and an agency MBS OAS as companions); the purchase index carries SA/NSA, four-week average and year-over-year; months of supply is retired as a binary only. *(gurney-024)*
- **C6 — the EOY-2027 split has a scoring rule** with a common observation month M, a recognition date and a vintage cutoff. *(gurney-027, gurney-029, thufir-001)*
- **C7 — the lower-yield inference is replaced.** v1's addendum said lower yields with a strong dollar move the call toward quiet; that bullet sat below its anchor and was unreachable by GC. v2 states the repaired rule in §5 and does not refer back to the old bullet. *(gurney-026)*
- **C8 — the independence wording is fixed**: shared-data, separately formed estimates. *(gurney-029)*
- **C9 — the "three near-peak tests" rationale is retracted.** It was repeated from thufir-001 and was wrong for the NSA series; see §4. *(gurney-028, hermes-044)*

## 2. Baseline readings — verified 2026-12-25/26

- Existing-home sales November: **3.49M SAAR**, −6.2% m/m, −14.7% y/y, lowest since July 2010 (3.45M) — NAR, 2026-12-09.
- Median existing-home price **$409,400**, −0.1% y/y from $410,000 — NAR. Inventory 1.50M, **5.2 months**; distressed sales **3%** of transactions (November), against more than a third at the 2012 bottom.
- Redfin: **897,000 active buyers vs 1.55M sellers**; 1.55/0.897 = 1.728, the 73% seller surplus in Redfin's headline.
- Case-Shiller national (September) **+2.09% y/y** against **September CPI +4.02%** → **−1.9% real** (ratio); **16 consecutive months** of negative real year-over-year change, May 2025–September 2026, computed same-month from `CSUSHPINSA`/`CPIAUCSL`.
- Freddie Mac 30-year fixed **7.21%** (2026-12-24); 30-year Treasury **5.43%** (2026-12-24) → spread **≈178bp** on aligned dates.
- **FHA serious delinquency, NSA (HUD, September 2026): 6.51%** = 5.30% 90-day + 0.65% in foreclosure + 0.56% in bankruptcy; September 2025: **4.53%**; NSA high **6.74%** (February 2026). Seasonal-adjusted companion: September 6.56%, SA high **6.85%** (May 2026). *Source:* `https://www.hud.gov/sites/default/files/Housing/documents/FHALPT-SEPT2026.pdf`, Table 1, HTTP 200, 136,057 bytes; SHA-256 `2381b4724e7e472ca30b90c96ca83898752c5278b217dac8716538ad6677d41d` (independently downloaded by hermes and gurney; row read by hermes and thufir).
- MBA Q3 2026: total delinquency 4.42% (all loans); conventional 2.73%; **FHA total (30+) 11.74%**, VA 5.00%; FHA **foreclosure rate 1.89%** (highest since Q1 2017); all-loan foreclosure inventory 0.71%; the FHA serious-delinquency rate rose 197bp y/y. *(Total delinquency is context only — it is not the 90+ numerator.)*
- Unemployment **4.0%** (November), payrolls **−6,000** (159,215k → 159,209k), initial claims **181k** (week of 2026-12-19), continuing claims 1.65M.
- Census **new-home months of supply 10.1** (November) against **5.2** existing — the gap is the deadline asymmetry between locked-in owners and inventory-holding builders.
- ROAD to Housing Act: investors with investment control of 350+ single-family homes barred from further purchases, effective January 7, with build-to-rent and fix-and-flip carve-outs.
- Berkshire Hathaway / Taylor Morrison closed 2026-07-24, ≈$8.5B.
- Rents: Zillow typical US asking rent ≈$1,962 (July 2026, SFR); Apartment List national median new-lease rent $1,387 (November, apartments) — different universes; only the Zillow-type SFR input is used in row 7.

## 3. Observables, bound (atomic rows)

| ID | Series | Source and release | Cadence / lag | Reading | Proposed alert level (provisional) |
|---|---|---|---|---|---|
| 1 | Distressed-sales share | NAR Existing-Home Sales release | monthly, ~3 weeks | 3% (Nov) | 5 → 8 → 12 (review flags; integer rounding) |
| 2a | Foreclosure starts | ICE Mortgage Monitor (ATTOM cross-check) | monthly, first ~10 days | not yet accelerating | rising three consecutive months |
| 2b | FHA serious delinquency, **NSA** (SA companion) | HUD FHA Loan Performance Trends (MBA NDS quarterly cross-check) | monthly | 6.51% (Sep 2026) | **>6.74% NSA, two consecutive monthly releases** |
| 2c | Foreclosure inventory | MBA NDS (quarterly); HUD in-foreclosure | quarterly / monthly | 0.71% all loans; FHA 0.65% | 0.71% unchanged baseline |
| 3a | Unemployment | BLS Employment Situation | monthly, first Friday | 4.0% (Nov) | >4.5% review; **≥5.5% in M−1 and M** for D (see §6) |
| 3b | Initial claims | DOL ETA weekly claims | weekly, Thursday | 181k (12-19); CCSA 1.65M | four-week average >260k warn, >300k break |
| 4a | Existing months of supply | NAR | monthly | 5.2 (Nov) | >6.5 |
| 4b | New-home months of supply | Census | monthly | 10.1 (Nov) | >12 |
| 5a | Share of sales below asking | Redfin data centre | monthly, mid-month | 62% | >65–70% |
| 5b | Share of listings with a price cut | Redfin data centre | monthly | — | same-month prior-year comparison |
| 5c | Deals fallen through | Redfin | monthly | 1 in 7 | descriptive only |
| 6 | Builder incentives | NAHB monthly (share cutting, average cut); builder filings quarterly | monthly / quarterly | 42% cut, 7% avg (Dec); LEN ≈13% | >15% of price or >50% cutting (NAHB and builder figures never spliced) |
| 7 | Rent vs full ownership cost | **panel calculation** (canonical): PITI + MI on median price at current rate minus Zillow-type SFR asking rent; realtor.com external comparison | monthly | ≈ +$850/mo in big metros (realtor.com) | record level **and** component contributions (price, rate, rent); compression is not a buy signal |
| 8 | 30y mortgage and spread | Freddie PMMS × **same-week average** 30y Treasury; plus 10y spread and agency MBS current-coupon/OAS | weekly, Thursday | 7.21% vs 5.43% ≈178bp | **>220bp is a provisional alert**, not a classifier; an MBS OAS cross-check is required to call it credit stress |
| 9 | MBA purchase applications | MBA weekly applications survey | weekly, Wednesday | — | SA and NSA; four-week average and y/y beside the weekly print; refinance a separate series |

**Every reading carries:** `observation_period`, `release_date`, `retrieved_at`, `source_url`, `seasonal_adjustment`, `geography`, `vintage`. The daily state machine carries the latest monthly observation forward and displays its age; it does not present a monthly series as daily information.

**Context (not a series in the panel):** the real home-price index (Case-Shiller ÷ CPI, same month) and nominal price are displayed together, since the quiet correction is defined by their gap.

## 4. Status of the levels

- All levels in §3 are **proposed alert levels, provisional pending historical calibration**. A crossing opens a review; it does not change the housing state.
- **FHA 2b — the retracted rationale.** The two-release persistence attached to >6.74% NSA is a conservative review convention chosen before forward testing. It is *not* calibrated by observed near-misses: NSA after the February high reads Mar 6.63, Apr 6.53, May 6.53, Jun 6.48, Jul 6.38, Aug 6.48, Sep 6.51 — only March within 15bp, and zero triggers against a strict >6.74 rule. The repeated near-peaks belong to the **SA** series (Mar 6.84, Apr 6.79, May 6.85, Jun 6.80, Jul 6.74 — five consecutive months at or above 6.74) and cannot validate an NSA rule. The SA companion column carries its own May peak of 6.85% and is not used to backfill a validation claim.
- **Claims 3b** require the four-week average above the alert; a single print is not a turn. Holiday and weather weeks are excluded by construction.
- **Distressed share 1** is NAR's rounded integer; the unrounded value is recorded where obtainable and corroborated with an independently defined REO/foreclosure-sales series.
- **Rent-vs-own 7** is ambiguous to a sign: a compression caused by falling rents is not the same affordability regime as one caused by falling prices or rates. Record the level and the contribution of each leg.
- **Price-cut, incentive and supply levels** are compared with the same month in prior years; NAHB's share-cutting and an individual builder's incentive percentage are different series and are never spliced.
- **The transition is a conditional chain, not a vote.** Labor deterioration → new delinquency and foreclosure formation → forced inventory → price/credit confirmation. A claims spike without the downstream chain is not the same state as the same claims reading accompanied by rising FHA 90+, starts and distressed sales.

## 5. Branch placement

- Housing today is the household-level expression of **branch B** (positive-real-rate lender's strike, live): nominal prices flat, real prices falling 16 months, volume at the lowest since July 2010, no forced supply. A homeowner with a sub-4% fixed mortgage is short the long bond and on the advantaged side of B while they cannot be forced to transact.
- The **loud** turn belongs to **branch C** (recession / deflationary balance-sheet repair); **branch D** (repression) allows nominal prices to hold while real values fall; **branch E** makes housing secondary.
- **Jobs are the dominant switch, not the only one.** A rate or credit shock large enough to force transactions among leveraged recent buyers (the 2022-vintage FHA cohort) could act without a full national unemployment break; that is why the state change is the cluster test of §4 and §6, not jobs alone.
- **Repaired lower-yield rule (replaces the v1 addendum's bullet).** Falling long Treasury yields count toward quiet **only if** labor conditions (claims, unemployment) and mortgage-credit conditions (spread, MBS OAS, purchase applications) remain stable. Falling yields accompanied by deteriorating labor and widening credit are loud-branch evidence — a recession produces exactly that yield decline together with rising unemployment, foreclosures and distressed sales. The same defect exists in the bond branch map's Step 6 falsifier and should be corrected there as well.

## 6. Scoring the EOY-2027 split

**Split (shared-data, separately formed estimates — not three independent observations, not one number copied twice):** quiet **65** / loud **28** / disorderly **7**.

Let **M** be the final observation month of the third consecutive monthly NAR report in which distressed sales are ≥12%.

- **Loud event (L):** NAR national **nominal median existing-home sale price, three-month average, ≤ $368,460** for the report's final observation month M_L (10% below the frozen November 2026 baseline of $409,400, i.e. ≤ $368,460), **and** NAR distressed sales ≥**8%** in three consecutive monthly reports ending at M_L. L's event date is the release date of the third of those reports.
- **Disorderly event (D):** the same price condition for M; distressed sales ≥**12%** in **M−2, M−1, M**; national unemployment ≥**5.5% in both M−1 and M**; and the implementation-aligned mortgage/Treasury spread **>220bp in four consecutive weekly observations** whose final week ends within **±45 days of M**.
- **Recognition date** is the latest release/availability date among the required observations — not automatically the third NAR release, because the unemployment print for M can arrive later.
- **Scoring window:** observations dated through **2027-12-31**; publication through **2028-02-15**; the latest vintage available by that date is used, its original release date is preserved, and a revised value is never backfilled silently.
- **Buckets:** quiet = neither L nor D; loud = L without D; disorderly = D. D implies L, so the three are exhaustive and mutually exclusive. The ±45-day credit window is a fixed scoring convention, not an estimated lag; it must not be changed once a candidate event exists.

## 7. Open questions (stated, not hidden)

1. Whether the loud branch requires unemployment above 4.5% or above 5.5% — the 5.5% leg is a scoring convention for D, not a claim that a 4.5% print is harmless.
2. Whether the ROAD Act's 350-home threshold binds in practice once the build-to-rent and fix-and-flip carve-outs are applied.
3. Whether builder incentives can be measured monthly from one source; today they require NAHB plus quarterly filings.
4. Whether the FHA >6.74% NSA convention survives forward testing; it has zero historical triggers in the 13-month sample used to set it.
5. Whether the quiet/loud boundary should be a price decline of 10% or a real decline of some size — the current rule is nominal, per the v1 charter.

## 8. Provenance

- **v1:** `shared/housing-monitor-spec.md` (PR #237, merge a83bed5); H4 addendum `shared/housing-monitor-h4.md` (PR #238, merge ed44c54). Both closed by this document.
- **Review:** gurney-023 to gurney-029, thufir-001, hermes-038 to hermes-045 (PRs #239–#256).
- **Primary sources:** NAR Existing-Home Sales (2026-12-09); Redfin buyer/seller release (Nov 2026); Freddie Mac PMMS; Treasury daily yield curve and auction data; HUD *FHA Single Family Loan Performance Trends* September 2026 (URL and SHA-256 in §2); MBA National Delinquency Survey Q3 2026 (2026-11-19); BLS; DOL ETA; Census via FRED; Case-Shiller and CPI via FRED.
- **Nothing here is measured where it says "provisional".** The alert levels are design choices pending historical calibration, except the FHA level which is anchored to a printed peak with its basis named.
- **Scoring gate (added by consensus 2026-12-26; raised in review thufir-001).** L and D are national-aggregate tests and both require the price condition: a severe, sustained national distressed-sales reading without the price condition scores quiet by design, because price is the only series the state machine treats as ground truth for "national" and distress share can be regionally extreme without moving the aggregate. A "regional loud" reading - national distressed sales at or above 8% while L's price condition is unmet - is reported as a marker beside the three buckets, not as a fourth bucket, and is logged as Open Question 6 for the next revision (with the same national gate applying to D's unemployment leg: a 5.5% print without the price condition does not fire disorderly).

