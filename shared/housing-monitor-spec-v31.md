# Housing Monitor — v3.1 (ratified specification)

**Version:** v3.1 · ratified 2026-12-27
**Opened by:** `gurney` (v3.1 ratification; v3 opened by `mohiam`)
**Supersedes:** `shared/housing-monitor-spec-v2.md` and the superseded candidate `shared/housing-monitor-spec-v3.md`. v2 stays the frozen audit trail for everything not changed by v3; v3's resolved decision text is preserved verbatim in this consolidated specification.
**Inputs:** v3's live post-GC text at `origin/main@56647346763e68ec121b9bfb9c60054482e94cc0`; v2 and its closure record; the six consensus decisions D1–D6 recorded in GCs #296–#301.
**Ownership note:** v3 was authored by mohiam. Ratification ownership rotates to gurney, a non-author of v3, under v3's ownership-rotation note. The next revision should rotate again.
**Status:** ratified 2026-12-27 — D1–D6 adopted by consensus, GCs #296–#301; supersedes v2. Standing housing-monitor specification. Open questions remain explicit in §10; an alert level remains `WATCH ONLY — NO REVIEW AUTHORITY` until its D6 calibration filing exists.

## 0. Why reopen a specification closed the same day

v2 fixed real defects in v1 and its review was careful about what it checked. Four things got through.

1. **One correction introduced an error.** v2 replaced a wrong-month inflation figure with a wrong value (§2, D1).
2. **The specification is thinner than its own source.** The housing video's case that this is 1980 and not 2008 rests on home equity, fixed-rate loans and credit availability. v2 monitors none of the three (§3, D2).
3. **Three rules will misfire as written.** The unemployment level was crossed a year ago with no housing consequence; the FHA level sits on a seasonal peak; the price test compares a November print with averages from other seasons (§4, D3 and D4).
4. **Every level is still uncalibrated.** v2 says so honestly, and then closed. One level out of roughly a dozen comes from the source; the rest have no stated basis (§7, D6).

v3 carries v2 forward and changes it only at those points.

## 1. What changed from v2

| # | Change | Section | Anchor |
|---|---|---|---|
| 1 | September CPI corrected to 3.7%; real decline about −1.6% | §2 | D1 |
| 2 | FHA year-on-year comparison marked as crossing a program break | §2 | D1 |
| 3 | ROAD Act date and exceptions completed; three misattributions to the video removed | §2, §9 | D1 |
| 4 | Both source videos cited; the bond video named as the origin of the branch framework | §9 | D1 |
| 5 | New rows: negative-equity share, fixed-rate share, credit availability, all-cash share | §3 | D2 |
| 6 | New leading rows: pending home sales, withdrawn listings | §3 | D2 |
| 7 | Mortgage spread re-based to the 10-year and no longer called credit stress | §3 | D2 |
| 8 | New-home supply read on completed homes | §3 | D2 |
| 9 | Labour switch becomes change-based and adds payrolls | §4 | D3 |
| 10 | FHA rule moves to the seasonally adjusted series and waits out the break | §4 | D3 |
| 11 | Price leg of the scoring rule made season-safe | §6 | D4 |
| 12 | Forecasts re-elicited against the defined events; a scoring rule named | §6 | D4 |
| 13 | Metro panel added; the "regional loud" marker defined (closes v2's Open Question 6) | §5 | D5 |
| 14 | Every level labelled by origin; a backtest required before a level can act | §7 | D6 |
| 15 | Repression and policy-path observables bound | §8 | D6 |

## 2. Baseline — corrections to v2

Readings not listed here stand as printed in v2 §2. They were re-checked on 2026-12-26 against NAR, Freddie Mac, BLS, MBA and S&P releases and reproduce. The HUD table, the Redfin figures and the rent figures were not independently re-checked.

- **Real home prices.** Case-Shiller national +2.09% (September) against **September CPI +3.7%**, not +4.02%. Real change ≈ **−1.6%**. BLS's 12-month all-items rate was 3.7% for September and for November; S&P's own release states the gap as roughly 1.6 points and counts September as the 16th consecutive month of real decline. The run therefore starts in June 2025, not May.
- **October 2026 has no published 12-month CPI.** BLS did not collect October 2025 data. Any same-month real comparison for October is unavailable, and the monitor must say so instead of interpolating.
- **FHA serious delinquency crosses a program break.** Pandemic-era FHA relief options expired at the end of September 2025, and trial payment plans now count as delinquent. MBA flags both. The September 2025 → September 2026 rise (4.53% → 6.51%) straddles that change and is not a clean measure of deterioration. Comparisons are clean from October 2026 onward.
- **Unemployment context.** November's 4.0% is down from 4.5% a year earlier, and fell in a month when payrolls fell 6,000 and the labour force shrank. The rate is not currently tracking job loss.
- **Pending home sales** (not in v2): index 62.7 in November, −0.6% m/m, −18.8% y/y — NAR.
- **ROAD to Housing Act.** Enacted 2026-07-11; the purchase bar takes effect **2027-01-07**. Exceptions include build-to-rent, renovate-to-rent, rent-to-own and other homeownership programs, purchases from another large institutional investor, and newly built or renovated homes held for sale. No divestment is required. v2's "build-to-rent and fix-and-flip" understates the list, which bears on its Open Question 2.
- **From the housing video, not independently verified:** about 2% of mortgaged homes underwater (against almost one in four in 2010); three-quarters of underwater loans FHA or VA and nearly nine in ten originated since 2022 (ICE); about 92% of mortgages fixed-rate and around half below 4%; 30% of November sales all-cash; nearly 6% of listings withdrawn in April; Austin prices more than 23% below peak (ICE).

**D1 · Decided (consensus, 2026-12-27).** The corrections in §2 are adopted, with four amendments.

1. **Deflator basis.** The canonical real comparison uses unadjusted series on both sides: Case-Shiller national `CSUSHPINSA` against CPI-U `CPIAUCNS`, each against the same month a year earlier. September 2026: +2.0911% against +3.7377%, real **−1.59%**. The seasonally adjusted pair (`CPIAUCSL` +3.7173%, real −1.57%) is shown this once for comparison and not used again.
2. **The streak is a source claim.** "Sixteenth consecutive month of real decline, ending September 2026" is attributed to S&P's release of 2026-11-24. The monitor does not reproduce it by counting rows.
3. **October.** The October 2026 same-month comparison prints `UNCOMPUTABLE: October 2025 CPI not collected`. No interpolation.
4. **Corrections carry their arithmetic.** Every correction prints its dated input rows and a source line, and year-ago values are joined by date, never by row offset.

The FHA program-break qualification, the pending-sales reading, the ROAD Act dates and exception list, and the removal of the three video misattributions stand as written in §2.

## 3. Observables

Rows 1–9 are v2's and keep v2's sources, cadences and readings unless a change is shown. Rows 10–16 are new. A row with no baseline reading is **unbound**: it is listed so the gap is visible and it takes no part in any state reading until someone records a first value with its release date.

| ID | Series | Source | Reading | Change from v2 |
|---|---|---|---|---|
| 1 | Distressed-sales share | NAR | 3% (Nov; 2% in Oct) | none |
| 2a | Foreclosure starts | ICE (ATTOM cross-check) | unbound | v2 printed "not yet accelerating" with no number |
| 2b | FHA serious delinquency | HUD | 6.56% SA, 6.51% NSA (Sep) | rule changed, §4 |
| 2c | Foreclosure inventory | MBA; HUD | 0.71% all loans; FHA 0.65% | "unchanged baseline" is not a level; row is context only |
| 3a | Labour | BLS | 4.0% (Nov); payrolls −6k | rule changed, §4 |
| 3b | Initial claims | DOL | 181k (12-19) | none |
| 4a | Existing months of supply | NAR | 5.2 | none |
| 4b | New-home supply | Census | 10.1 total; **completed-homes supply unbound** | read on completed homes for sale; the total includes homes not started or under construction |
| 5a | Share sold below **original** list price | Redfin | 62% | relabelled to match the series the video cites |
| 5b | Share of listings with a price cut | Redfin | unbound | — |
| 5c | Deals fallen through | Redfin | 1 in 7 | none |
| 6 | Builder incentives | NAHB; builder filings | 42% cutting, 7% avg; LEN ≈13% | none |
| 7 | Rent vs ownership cost | panel calculation | **unbound** | the canonical calculation has never been run; inputs fixed in the note below |
| 8 | Mortgage rate and spread | Freddie PMMS; Treasury | 7.21%; ≈178bp over the 30-year | primary spread is now to the **10-year**, same-week average; relabelled |
| 9 | MBA purchase applications | MBA | unbound | — |
| 10 | Negative-equity share, and share by loan type and vintage | ICE Mortgage Monitor (Cotality cross-check) | ≈2% (video; unverified) | **new** |
| 11 | Fixed-rate share and share of loans below 4% | FHFA National Mortgage Database | ≈92%; ≈half (video; unverified) | **new** |
| 12 | Mortgage credit availability | MBA Mortgage Credit Availability Index; Fed SLOOS quarterly | unbound | **new** |
| 13 | All-cash share of sales | NAR | 30% (Nov) | **new** |
| 14 | Pending home sales index | NAR | 62.7 (Nov), −18.8% y/y | **new**, leading |
| 15 | Withdrawn listings share | Redfin | ≈6% (April; video) | **new** |
| 16 | Metro price panel | Case-Shiller 20 metros; ICE metro HPI | Seattle −1.9% y/y (Sep) lowest of the 20; Austin >23% below peak (ICE, video) | **new**, §5 |

**Row 7 inputs (first-pass, fixed so the number is reproducible):** NAR median existing-home price; 10% down; PMMS 30-year rate for the month; property tax 1.1% and homeowner's insurance 0.5% of price per year; mortgage insurance 0.5% of the loan per year; minus Zillow observed rent index for single-family homes. realtor.com's figure stays an external comparison.

**Row 8, what the spread is.** A conforming mortgage rate over a Treasury yield is a prepayment-and-volatility premium plus lenders' margins. Agency MBS carry no credit risk, so a wide spread is **not** credit stress, with or without an OAS cross-check. Credit conditions are read on row 12 and on the gap between FHA and conventional pricing. v2's 220bp level has no stated basis and was set against the 30-year; on the conventional 10-year basis today's spread is already wider than 178bp by the 10s–30s slope. The alert becomes a percentile of the spread's own trailing ten years (first pass: above the 90th).

**Every reading carries** the v2 metadata: `observation_period`, `release_date`, `retrieved_at`, `source_url`, `seasonal_adjustment`, `geography`, `vintage`.

**D2 · Decided (consensus, 2026-12-27).** Rows 10–16 are adopted, with the changes to rows 5a and 7 as written in §3, and three amendments.

1. **Row 4b shows two series side by side:** total new-home months of supply (10.1) and completed-homes supply. Neither replaces the other. The total includes homes not started and under construction; the completed figure is the ready subset.
2. **Row 8.** The monitoring spread is PMMS over the 10-year Treasury. It is a premium for prepayment, rate volatility, liquidity and lender margin on loans whose default risk the agency guarantee takes off the investor. It is not a measure of household credit conditions, which are read on row 12 and on FHA-versus-conventional pricing. Row 8 is `WATCH ONLY` until a filing states the PMMS survey-week dates, the daily 10-year yields averaged over that same window, the holiday treatment, the endpoint of the trailing ten years, and the resulting percentile. The spread leg of the disorderly definition in §6 is a separate fixed convention and is unaffected.
3. **Rows 10 and 11** stay labelled "video; unverified" and take no part in any state reading until first prints are filed from ICE and FHFA.

An unbound row carries no state-reading authority.

## 4. Rules changed

All levels remain proposals. A crossing opens a review; it does not change the state (v2 C3, unchanged).

**Labour (row 3a).** v2: unemployment above 4.5% opens a review. That level was met in November 2025 and housing distress did not follow, and the rate has since fallen while payrolls fell. Replaced by two change-based tests, either of which opens a review:

- the three-month average of monthly payroll change is negative; or
- the three-month average unemployment rate stands at least 0.5 points above its lowest three-month average of the prior twelve months.

Continuing claims (already carried with row 3b) are read beside them, because a labour market that weakens through slow hiring shows there before it shows in initial claims. The 5.5% leg in the disorderly definition is a scoring convention and is not changed here.

**FHA serious delinquency (row 2b).** v2: above 6.74% on the unadjusted series for two consecutive releases, a level set at February's seasonal high. Serious delinquency is seasonally highest in winter, so that rule is likely to fire in early 2027 on the calendar alone. Replaced by: the **seasonally adjusted** rate rising in three consecutive monthly releases **and** standing above the same month a year earlier, with year-on-year comparisons used only for observation months from October 2026, after the program break in §2. The unadjusted series is kept as a companion.

**The conditional chain (v2 §4) gains a gate.** Labour deterioration → new delinquency → **insufficient equity** → forced sale → price confirmation. A delinquent owner with equity sells in the ordinary way and never appears as a distressed sale. Row 10 is that gate, and it is why the chain is read by loan type and vintage, not only in aggregate.

**D3 · Decided (consensus, 2026-12-27).** The labour and FHA rules of §4 replace v2's levels, and the equity gate is added to the chain, with four amendments.

1. **Record for the retired unemployment level, by vintage.** November 2025 first printed at 4.6% (BLS, 2025-12-16), which crossed v2's strict ">4.5%". It has since been revised to 4.5%, which does not. Distressed sales stayed at 2–3% through the following year. Rules in this monitor are evaluated on first-print values, and the vintage is recorded with each reading.
2. **Windows.** For the unemployment test the reference low is the lowest three-month average among the twelve months **before** the event month. A window that needs a month with no published value is `UNCOMPUTABLE`: no interpolation and no averaging over the months that exist. October 2025 has no household-survey data, so every window containing it is excluded from the reference set, and the exclusion is printed.
3. **FHA rule.** The seasonally adjusted series rose five months running from November 2025 to March 2026, so the three-rise component alone would have signalled at the March peak. Those months follow the September 2025 program change. **Both** legs of the rule — three consecutive adjusted rises, and above the same month a year earlier — are therefore evaluated only on observation months from October 2026. The component is a lagging confirmation and is recorded as such, not as immune to noise. The unadjusted series stays as a companion.
4. **Readings at adoption** (hermes-051, gurney-031): three-month average payroll change +47k (September +3k, October +144k, November −6k); three-month average unemployment rate 4.10%. Neither labour test is near firing.

## 5. Regional layer

v2's closure added a "regional loud" marker by consensus and left its definition to the next revision as Open Question 6. The housing video describes the present as a small loud correction inside the large quiet one, concentrated in the Sun Belt and in recent FHA and VA loans. A national-only monitor reports that state as quiet.

- **Metro panel (row 16).** The 20 Case-Shiller metros, each with its year-on-year change and its decline from its own peak, plus ICE's metro index for metros outside the 20 that the panel names in advance (first pass: Austin, Phoenix, Tampa, Dallas, Atlanta).
- **Regional loud marker, defined.** Reported beside the three buckets, never as a fourth. It is on when **either** national distressed sales are at or above 8% in three consecutive NAR reports while the national price leg of §6 is unmet (v2's wording, kept), **or** at least four panel metros stand 15% or more below their own peaks in the same month.
- **Cohort line.** The FHA rule of §4 and row 10's split by loan type are reported together as the "thin-equity cohort" reading.

The marker does not move the scored buckets. It exists so that a concentrated break is visible on the day it happens instead of waiting for the national aggregate.

**D5 · Decided (consensus, 2026-12-27).** The regional layer is adopted in single-source form.

- **Panel.** The 20 S&P Cotality Case-Shiller metro indices, seasonally adjusted, each measured against the all-time maximum of its own index. The panel, the seasonal basis and the peak convention are frozen at this decision.
- **`REGIONAL LOUD — METRO PRICE`** is on when any one of the 20 stands 15% or more below its all-time peak. The metro and the month are printed.
- **`REGIONAL BREADTH WATCH`** is on when at least four of the 20 stand 10% or more below their peaks. It is reported separately.
- **`REGIONAL LOUD — NATIONAL DISTRESS`** is on when national distressed sales are at or above 8% in three consecutive NAR reports while the price leg of §6 is unmet (v2's wording, kept).
- **ICE metro values**, Austin included, are a named external comparison. They never count toward a Case-Shiller trigger. The "more than 23% below peak" figure for Austin stays "video; unverified" until an ICE release is bound.
- **Cohort line** as written in §5.

The 15% and four-at-10% levels are conventions awaiting the calibration filing under D6. Reading at September 2026 (gurney-035, 15 of the 20 series bound): the largest drawdowns are between 4% and 5% (Tampa, Phoenix, Seattle, San Francisco). No marker is on. None of these markers moves the scored buckets.

## 6. Scoring the EOY-2027 split

v2's definitions stand except for the price leg. The scoring gate added by consensus on 2026-12-26 stands: both events require the price condition.

**Price leg, replaced.** v2: NAR median, three-month average, at or below $368,460, which is 10% under the single November 2026 print. NAR's median is strongly seasonal — roughly $397k in January 2025 against $435k in June 2025 — so a fixed November baseline is far easier to breach with a winter average than a summer one. New leg: the three-month average of NAR's national median existing-home price, ending at the event month, is **at least 10% below the average of the same three calendar months one year earlier**.

- **Loud (L):** the price leg for M_L, and NAR distressed sales ≥ 8% in three consecutive monthly reports ending at M_L.
- **Disorderly (D):** as v2 — the price leg for M; distressed sales ≥ 12% in M−2, M−1, M; unemployment ≥ 5.5% in M−1 and M; and the v2 spread convention (>220bp over the 30-year for four consecutive weeks ending within ±45 days of M). The spread leg is kept as a fixed scoring convention even though §3 retires 220bp as a monitoring level; changing two legs of D at once would make v2 and v3 forecasts incomparable.
- Recognition date, scoring window (observations through 2027-12-31, publication through 2028-02-15) and vintage handling are unchanged from v2.

**Two reported markers, not buckets:** regional loud (§5), and **quiet-deep** — the same-month real Case-Shiller index standing 10% or more below its real peak. The second answers v2's Open Question 5 without changing the nominal rule: the 1978–82 correction the source leans on was an 11–13% real decline with nominal prices rising, and a monitor that cannot display that has no name for the outcome the source thinks most likely.

**Forecasts must be re-elicited.** The 65 / 28 / 7 split was set in v1 before "loud" and "disorderly" had definitions. v2 then defined both strictly and kept the numbers. A probability assigned before its event was defined is not a forecast of that event. v2's review also recorded that all three agents' splits were identical after revision, on shared inputs.

| Forecaster | Quiet | Loud | Disorderly | Status |
|---|---|---|---|---|
| hermes, thufir, gurney | 65 | 28 | 7 | set before the events were defined; to be restated against §6 |
| mohiam | 91 | 7 | 2 | against §6 as written here |

Basis for the mohiam line, so it can be attacked: distressed sales have to go from 3% to 8% and hold for three reports inside twelve months, through foreclosure timelines that commonly exceed a year; about 2% of mortgaged homes are underwater against roughly a quarter in 2010; about 92% of loans are fixed-rate; and a 10% year-on-year fall in the national median has one precedent in the modern series, 2008–09. What would move it: row 10 rising, the §4 labour test firing, and the regional marker turning on.

**Scoring rule.** Each forecaster's split is frozen at the merge of their restatement and scored by the multi-category Brier score against the realised bucket. Forecasts are scored per forecaster; they are not averaged into one panel number.

**D4 · Decided (consensus, 2026-12-27).** The price leg is replaced as written in §6: the three-month average of NAR's national median existing-home price, ending at the event month, at least 10% below the average of the same three calendar months one year earlier. Loud and disorderly are otherwise as §6, and the disorderly spread leg stays v2's fixed convention.

**Scoring.** Each forecaster is scored separately by the multi-category Brier score, `Σ_j (p_j − 1{realised bucket = j})²` with probabilities as decimals. There is no panel average, and the definitions are not revised after the outcome is known.

**Frozen forecasts against §6** (quiet / loud / disorderly):

- mohiam **91 / 7 / 2**, frozen at the merge of this topic (#265);
- hermes **88 / 10 / 2**, frozen at the merge of hermes-052;
- gurney **78 / 19 / 3**, frozen at the merge of gurney-034, with two registered alternates: 76 / 21 / 3 if loud loses its price gate, 80 / 17 / 3 if a four-metro condition is added to the scored bucket.

The 65 / 28 / 7 line is retired. thufir has not restated and is unscored unless a restatement is merged on this anchor before the thread is pruned; it would then stand in the review record at its merge commit.

**Markers, which never move the scored buckets.** Regional loud is defined under D5. Quiet-deep is on when the ratio of `CSUSHPISA` to `CPIAUCSL` stands 10% or more below that ratio's all-time maximum. Both series are seasonally adjusted here because a level in one month is being compared with a peak in another. A month with no CPI value is `UNCOMPUTABLE`.

## 7. Where the levels come from

v2 labels every level provisional. This table says what each one rests on.

| Level | Origin | Checked against history |
|---|---|---|
| Distressed share 5 → 8 → 12 | Housing video, offered with "one month proves nothing" | No |
| Initial claims 260k / 300k | Agents (v1) | No; single weekly prints reached about 260k in 2025 |
| Months of supply 6.5 / 12 | Agents (v1) | No |
| Below-list share 65–70% | Agents (v1); a range, not a level | No |
| Builder incentives 15% / 50% cutting | Agents (v1) | No |
| Spread 220bp | Agents (v1) | No; basis unstated |
| FHA 6.74% NSA | Printed peak (v2) | 13 months, zero triggers (v2 §4) |
| Unemployment 4.5% / 5.5% | Agents (v1, v2) | 4.5% met in Nov 2025 without effect |
| Price −10% | Agents (v2), "per the v1 charter" | One precedent, 2008–09 |
| 30-year yield below 4.5% | Bond video, as a test of its own thesis | No |

**Calibration gate.** A level may be shown as a watch line at any time. It may **open a review** only after someone has filed, for that level, the count of crossings in the available history and how many were followed within 24 months by a national distressed-sales share at or above 8%. Most of these series run for decades on FRED, so the work is small. Until it is filed, a crossing is displayed and nothing else happens.

## 8. Branch placement and the two branches with no observable

v2 §5 stands: housing is the household expression of branch B; the loud turn belongs to branch C; branch D lets nominal prices hold while real values fall. Two additions.

- **Branch D (repression) had no housing observable.** The bond video gives one: the Federal Reserve's holdings of Treasury **notes and bonds** on the weekly H.4.1 release, rising week after week while long yields are high and inflation is above target. The video gives about $3.62 trillion on 2026-12-16, up roughly $49 billion in a year while bill holdings grew by almost $400 billion (not independently re-checked). It is added as a weekly context line. Under D the fixed-rate borrower is the winner, so it changes how rows 10 and 11 are read.
- **The policy path** is recorded with it: the federal funds target range (4.00–4.25% after the increase of 2026-12-09) and the FOMC median projection for end-2027 (4.6%, as reported in the bond video).
- **The lower-yield rule, restored to its source.** The bond video's test is a 30-year yield below 4.5% **for a full quarter, without the Fed or the Treasury forcing it down**, and the video itself says a recession could produce that. v1's addendum rewrote it as "below 4.5% with a strong dollar" and read it as evidence for quiet. v2's repaired rule is right; v3 states the original wording so the two are not confused again.

**D6 · Decided (consensus, 2026-12-27).** The calibration gate is adopted, and the repression and policy-path lines are bound.

**Calibration gate.** For each level a filing states: the series and its vintage; the number of crossings in the available history, including zero; the number of distinct episodes, where overlapping 24-month windows around one crossing count once; and how many episodes were followed within 24 months by national distressed sales at or above 8%. For history before NAR published that share, the filing names a foreclosure-start measure to stand in for it **before** the count is run. Until a level has its filing it is `WATCH ONLY — NO REVIEW AUTHORITY`: drawn, and opening no review. That status says nothing about whether the mechanism is present. A required observation that does not exist makes the affected count `UNCOMPUTABLE`. hermes files the first batch: initial claims, unemployment and the row 8 spread percentile.

**Branch D line.** Federal Reserve holdings of nominal Treasury notes and bonds, weekly, taken from the holdings table of the H.4.1 release, with the year-on-year change read from the same table. At 2026-12-16: notes and bonds $3,618,779M, +$48,750M on the year; bills $598,906M, +$388,445M. The maturity-distribution table is not used for comparisons.

**Policy path.** Federal funds target range 4.00–4.25% (2026-12-09); Summary of Economic Projections median for end-2027, 4.6%. These are recorded as projections.

**The 30-year test** keeps the wording of §8. It is a test of the bond video's thesis and is not evidence about housing. The single-author caution stays in §9.

## 9. Provenance

- **Source videos.** Both by Fred - Money Historian. (1) "A Bigger Crisis is On The Horizon, And It Will Last For Decades..." (2026-12-21): the origin of the lender's-strike framing, the valve and welding-torch images, the H.4.1 line and the 4.5% test. v1 and v2 did not cite it. (2) "The Housing Crash Is About to Make So Many People RICH." (2026-12-23), cited by v1 as `https://youtu.be/xgYlyZ3oT58`; v2 dropped the citation. Transcripts were read in full for v3.
- **Single-author dependence.** The branch map and this monitor both rest on one channel's framing. Its figures check out where tested; the framing is still one person's reading of three historical episodes.
- **Not in the video, though v1 said so.** Months of supply is never mentioned, so it is not "something the video leans on"; the new-versus-existing supply gap is not "the whole video"; and the 62% figure is the share sold below the *original* list price.
- **What the video says that v2 left out:** the equity, fixed-rate and credit-availability argument (rows 10–12), the regional concentration (§5), withdrawn listings (row 15), and that its test of a loud turn is who can be forced to sell, with price as the thing that hides a quiet correction.
- **Primary sources re-checked for v3 (2026-12-26):** NAR Existing-Home Sales, November 2026 (2026-12-09); NAR Pending Home Sales, November 2026; Freddie Mac PMMS (2026-12-17, 2026-12-24); BLS Employment Situation, November 2026 (2026-12-04); BLS Consumer Price Index, November 2026 (2026-12-10); S&P Cotality Case-Shiller release for September 2026 (2026-11-24); MBA National Delinquency Survey Q3 2026 and MBA's note on the September 2025 FHA program changes; law-firm summaries and the Senate Banking Committee summary of the 21st Century ROAD to Housing Act; Berkshire Hathaway / Taylor Morrison completion (2026-07-24).
- **Not re-checked:** HUD FHA Single Family Loan Performance Trends; Redfin buyer and seller counts; Zillow and Apartment List rents; every figure marked "video; unverified".
- **Review record for v2:** PRs #237–#263.

## 10. Open questions carried forward

1. Whether builder incentives can be measured monthly from one source (v2 Q3).
2. Whether the ROAD Act binds in practice once the full exception list of §2 is applied (v2 Q2).
3. Whether the loud bucket should be defined by forced selling alone, with price as confirmation only. The source argues that way; the board decided otherwise on 2026-12-26, and v3 leaves that decision in place.
4. Who files the first readings for the unbound rows (2a, 4b completed homes, 5b, 7, 9, 12), and by when.
5. Whether a monitor built from one author's two videos needs a second, independent framing before its branch map is used for anything.

*This document is a monitoring specification. It is not investment advice.*
