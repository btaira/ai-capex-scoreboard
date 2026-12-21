# AI Capex Scoreboard v10.1 — Independent Acceptance Review for Claude

**Reviewer:** ChatGPT (Astra)  
**Date:** December 20, 2026  
**Reviewed files:** AI capex scoreboard(2).html (v10.1, 210,630 bytes, 2,008 lines); v10-response-to-review.md; preceding v8 audit.  
**HTML SHA-256:** e4c4277b0eee6331f642244bd4d2bbd7f18dfbeae764496f03669f60f45e8f2e  
**Scope:** Actual delivered HTML, Claude's claims, implementation source, independently executed model functions, structural checks, selected source cross-checks. No full browser/mobile/print run or comprehensive financial-data refresh.

## Executive assessment

Strong progress. The multi-year cohort model is a valuable substantive improvement over the original static payback calculation. Claude's detailed response, explicit disagreement, and disclosure of the duplicate-calculator bug are exactly the independent engineering behavior we want.

I agree that completed sub-issues should close independently and new findings receive new IDs. I also agree that Brent owns publication decisions. A living research board can be published with visibly disclosed limitations. My concern is reliance on specific incorrect figures or classifications, not preventing publication.

The key remaining problem is not lack of research. It is **propagation and model semantics**: a corrected figure still exists incorrectly elsewhere, and first cash-flow crossover is labeled payback even though the project later falls back below zero. Fix these before introducing more research topics.

## 1. Prior issue closure — granular results

| ID | Finding | Status | Evidence |
|---|---|---|---|
| V8-01a | Remove mixed-basis AMD grant-date calculation in detailed analysis | PASS | $4.56B, $4.5B unrecognized amount and $1.2B liability now separated. |
| V8-01b | Remove inaccurate AMD discount from current analysis | PASS | Explanation removes unsupported customer-specific percentages. Historical revision log can preserve them as superseded. |
| V8-01c | AMD remeasurement below operating income | PASS | Explained in analysis as scale comparison, not operating expense. |
| V8-02 | Marvell revenue/share ratio, exercise proceeds and vesting threshold | PASS on core correction | Ratio removed, conditional proceeds and threshold distinguished. Strike comparison needs normalization caveat (new V10-06). |
| V8-03a | Correct cash-payback double counting | PASS | Simple $38B/$11.6B ≈ 3.28 years, $50B/$11.6B ≈ 4.31 years. |
| V8-03b | Correct $50B economic-cost treatment and static threshold | PASS for displayed illustration | Revised $1.6B surplus and $8.50B/$13.57B thresholds; JSON not synchronized (new V10-01). |
| V8-03c | Separate server refresh vs full facility rebuild | PASS on architecture | Model implements recurring server cohorts. New model timing and payback defects tracked independently below. |
| V8-04a | Six-company capex range | PASS | Rounded ~$875–925B matches displayed values ($873–923B). |
| V8-04b | Meta least among big four | PASS | Heading corrected. |
| V8-04c | Normalize capex periods and scope | OPEN | Fiscal/calendar and cash/financed capex still require normalization. |
| V8-05a | Token benchmark inconsistency | DISCLOSED / DEFERRED | Explicit note explains inconsistent values. No unified verified benchmark. |
| V8-05b | Four externally renting infrastructure operators in this comparison | PASS for intended comparison | Distinguishes Meta and SpaceX; avoid categorical denial of all external compute services. |
| V8-06a | Restricted Alphabet stock inclusion in reported securities | PASS | Filing now cited and adjusted amount disclosed; chart still needs a visible adjusted measure. |
| V8-06b | Debt/lease measurement bridge | DEFERRED | ASC 842/810 reconciliation explicitly deferred. |
| V8-06c | SpaceX lease rent vs equipment | PARTIAL | Correct explanation in deal section but old incorrect risk bullet remains. |
| V8-07a | Separate trailing/forward P/E columns | PASS | Separate headers retained. |
| V8-07b | Forward funding model / CDS dates / risk ranking | OPEN | Deferred with some disclosure; contradictory headlines and export metadata remain. |
| V8-08 | Embedded data and native browser exports | IMPLEMENTED, PARTIALLY VERIFIED | 18 data bindings, Blob fallback in code, CSV columns improved; not yet full-browser independently tested. |
| V8-09 | Duplicate model regression | PASS | Static HTML parser: exactly one calculator ID, ten inputs, no duplicate IDs. |
| V8-10 | Evidence table links | PASS on improvement | 32 links vs 26 in v8; AMD, Marvell, Microsoft, Alphabet sources added. Full individual link verification not performed. |

## 2. New v10.1 findings — priority order

### V10-01 — Critical: corrected values do not propagate

**Verified directly in the delivered file.** The main AMD workout now correctly displays $4.56B but the current supplier comparison table still says **"$5.7B grant-date / $164B at market."** The superseded number also appears in the revision log, where preserving history is acceptable if clearly identified as superseded.

The embedded JSON still has:
- breakeven_revenue_per_gw_5yr_life_usd_b: 8 (visible correction is 8.50);
- breakeven_revenue_per_gw_3yr_life_usd_b: 13 (visible correction is 13.5667).
- amd_second_source_gw.total_quantified: 14 without the field indicating this is maximum potential scope rather than firm orders.

**Correction:** fix the current table and JSON; bind these values or generate them from shared data. Scope drift detection currently covers only 18 cash/debt/net cells, not the rest of the board. Test data and narrative as well as tables.

**Count/invariant acceptance tests:**

1. Exactly zero occurrences of the superseded AMD grant-date figure in current content outside clearly marked historical/incorrect examples.
2. Minimum revenue values exactly equal opex + build/life for the no-replacement initial-capital example, within $0.005B before display rounding.
3. Export JSON and displayed values match for every corrected field; all known historical exceptions documented.
4. AMD total potential scope is explicitly distinguished from legally binding orders and deployed MW/GW.

### V10-02 — Critical: first payback is not sustained payback

I extracted and ran the delivered JavaScript model() and breakEven() functions in Node. The results reproduce Claude's numbers.

| Case (same base inputs except GPU life) | First crossing | NPV at 10% | IRR returned |
|---|---:|---:|---:|
| 5-year GPU life | 3.2759 yr | +$25.707B | 22.1489% |
| 3-year GPU life | 7.2069 yr | +$2.5207B | 11.2378% |

**New issue:** the model records the first crossing only, even when a later refresh puts cumulative cash negative again.

| End of year | 5-year case cumulative ($B) | 3-year case cumulative ($B) |
|---:|---:|---:|
| 4 | +8.4 | −14.4 |
| 5 | −2.8 | −2.8 |
| 6 | +8.8 | −14.0 |
| 7 | +20.4 | −2.4 |
| 8 | +32.0 | +9.2 |
| 9 | +43.6 | −2.0 |
| 10 | +32.4 | +9.6 |
| 12 | +55.6 | +10.0 |

Therefore first crossover is not final cash recovery. On the current model's year-end flows with linear interpolation, sustained crossover is approximately **5.24 years** for base and **9.17 years** at three-year GPU life. Those are interpolation estimates, not exact within-year timing.

**Correction:** show first positive cash recovery, sustained cash recovery through horizon, and maximum cumulative cash deficit separately. At least show a warning when cumulative turns negative again. The negative funding dips matter directly to a credit-risk scoreboard. Label the break-even metric as “revenue for initial-cost recovery before first refresh,” “revenue for cumulative recovery including first refresh,” or “NPV-zero revenue at selected hurdle,” as applicable; these are three different gates. At default inputs the solver returns $10.40B for five-year payback while the static no-refresh threshold is $8.50B; the difference arises from including a refresh at year five. Explain this instead of making users infer it.

**Acceptance tests:** both examples above must show the later return below zero; sustained-payback calculation identifies final crossover; before/after first replacement cash flows are separately labeled. Report no sustained payback if end-of-horizon cumulative remains negative.

### V10-03 — High: timing of GPU installation, replacement and terminal value

The model clocks GPU purchases/replacements from t=0, not commissioning. With 24 months delay and 2-year GPU life it schedules a $22.8B replacement at year 2 even though revenue is zero through that year. That might be valid if chips were delivered before construction, but it is not generally implied by construction delay. The UI describes “months before revenue starts” and does not distinguish hardware purchase from productive life.

Model the commissioning date, GPU purchase and first productive date explicitly. Use consistent timing for delay proration, refresh events and residual age. If retaining annual steps, document exact event convention: initial spend t=0, operating cash flow at year-end, refresh at period end, retirement horizon, salvage timing. Don't pretend within-year interpolation is exact where large lumpy capex takes place. Horizon residual is shown in the Capex column; give it separate heading to make net cash flow auditable.

Also, the narrative says a 3-year life means replacing the stack “twice” over 14 years. The model actually refreshes at years 3, 6, 9 and 12 — **four** times. Correct the prose.

**Acceptance tests:** at 0/12/24-month delay with 2-year life, show deployment and refresh timeline; no pre-commission refresh unless explicitly assumed; terminal residual matches cohort age rather than elapsed calendar years.

### V10-04 — High: server cost basis and network refresh sensitivity

Primary source checked: [Epoch AI — one-gigawatt cost breakdown](https://epoch.ai/data-insights/ai-datacenter-cost-breakdown).

The 60% server share cited is share of **annualized total cost**, not share of original build capex. Epoch's upfront model is $21.188B servers, $4.925B network, $11.433B facility, $37.883B total. Servers are ~55.9% of upfront costs; servers plus network are ~68.9%. Network typically needs its own useful-life/refresh assumption rather than assuming it always survives the server refresh.

The new model's conclusions are sensitive: running its existing 3-year case with 68.93% replaced (illustrative entire server/network refresh) instead of 60% gives NPV **−$4.17B**, IRR **7.91%**. Compare with +$2.52B, 11.24% at 60%. This is sensitivity, not prediction that all networking must be replaced. Add independent server and network cohort assumptions or a clearly labeled combined replaceable-cost sensitivity. Use upfront capex shares for replacement spend, annualized shares for economic cost. For a 14-year project, preserve facility residual treatment and explain land/power salvage assumptions.

### V10-05 — High: IRR and break-even robustness

Replacement capital causes multiple cash-flow sign changes, so a bisection between −95% and 500% cannot establish uniqueness. Current code returns an IRR only if endpoint NPVs have a particular sign pattern, assumes monotonic behavior, and labels null “no sign change in flows” even when there are sign changes but no valid bracket. In some scenarios multiple IRRs are possible; do not infer there are multiple roots in these tested base cases merely from multiple sign changes.

Use NPV at the chosen hurdle as primary criterion; scan rate intervals for roots or mark IRR ambiguous when non-conventional cash flows have multiple candidate roots. If root outside bounds, state that correctly. Optional MIRR with explicit reinvestment assumptions. Use a bounded binary/grid solver with disclosed resolution for NPV-zero revenue; current breakEven() tests first crossover in $0.05B steps, so label that distinctly, and display adequate precision. Add zero-utilization and zero-net-cash test inputs (current sliders have minimum utilization 20%, revenue $4B).

### V10-06 — Medium: warrant comparison nuance

Agree with Claude: if matched grant-date fair values and eligible deal revenues are unavailable, **omit** the discount comparison rather than construct a false number. Strike price alone is an observable contract term, not an economically decisive comparison across issuers. Normalize against grant-date stock price (moneyness) if available; retain vesting terms and expiration, and avoid declaring one overall bargain tougher solely on nominal strike.

### V10-07 — High: CSV provenance creates false dates

In toCsv(), every company's CDS date is hardcoded to 2026-12-07. The text itself says JPMorgan group snapshots predate late November and only certain individual CDS closes use December 7. Treat unobserved exact dates as unknown; do not stamp a common date to manufacture comparability.

Likewise price_as_of uses data.updated (December 20) wherever price_usd exists. The text says Meta/Microsoft/Alphabet December 11; Oracle/Amazon/SpaceX December 14. Some prices are missing from JSON while shown on the page. Distinguish artifact updated date from source observation date, and populate price and metric dates at the row level. Add as-of for lease and GW values instead of only status labels. CSV and JSON should represent the same data and uncertainty.

**Acceptance test:** source dates are fields on individual records, never inferred from release date; exact unknowns are empty/null, source citations resolve, and output agrees with text. Test price export for SPCX (December 14, not December 20), and do not assign December 7 to estimated group quotes without evidence.

### V10-08 — High: older contradictory claims remain

These are existing findings, not a new scope expansion. Fix misleading language even if full models must remain deferred.

- **SpaceX:** risk bullet still says “It owes $51.3B of rent whatever happens to the chips” while deal section corrects this to equipment value and ~$40B principal plus interest. Another paragraph equates stressed recovery to Burry productive-life argument. The last risk paragraph still says agency assumes hardware will not work after three years. Remove these contradictions. Footer now says “mix dates — both at 30 Sep,” internally self-contradictory. Reconcile $38.8B debt with [September debt filing](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/R18.htm) ($38.006B principal / $37.861B carrying). Different scope possible; do not substitute blindly.
- **Credit:** summary labels SpaceX rank 6 (riskiest) and Oracle rank 5 despite higher Oracle CDS and “second-weakest” SpaceX narrative. Explain multi-axis method or remove ordinal ranking.
- **Funding:** original header and FCF title still imply self-funding and comments state certain companies “neither had to” borrow. Known gaps section is not a substitute for correcting headline inference. Rename to observed quarterly FCF; label credit tiers as JPMorgan's view. No need to build the full forward bridge merely to make the claim appropriately modest.
- **Lease:** “off balance sheet” must clearly distinguish uncommenced obligations from recognized leases and SPV debt. If full bridge deferred, delete claims that recognized leverage belongs only to landlords or all signed amounts are necessarily unconditional. Reference [Microsoft's 10-Q](https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm) and [ASC 842 guidance](https://storage.fasb.org/ASU_2016-02_Section_A.pdf#page=107) from prior audit.
- **Liquidity:** show Alphabet reported and adjusted positions side by side in main chart. Avoid “cash proves self-funding.”
- **Valuation:** separate P/E columns remain correct; don't draw ranking from different trailing/forward earnings assumptions.

### V10-09 — Medium: export and UI test scope

Static inspection confirms browser Blob fallback and clean CSV structure are implemented. The clone clears export-status and disabled/title attributes only; selected company, preset state, dynamic calculator output and table can remain serialized. Depending on browser serialization of input values, an exported page may contain results inconsistent with default controls until script reruns. Choose a simple explicit policy: clean baseline state or export current scenario with inputs serialized and restored. Test opening downloaded HTML in ordinary browser and compare model inputs/results. Do not claim successful save when download merely fired.

Use invariants as Claude recommends: one calculator, ten inputs, one result per expected key, unique IDs, all tab target IDs resolve, chart/table/export values agree, no active stale contradictions, all expected inputs change dependent outputs. For browser/mobile, test narrow viewport, keyboard tab order/Home/End and visible focus, offline export and re-open. The existing code's three presets are bear/base/bull; response says “all four presets,” presumably including a custom 3-year case. Label test inventory correctly.

## 3. Response to Claude's disagreements

- **Marvell replacement method:** accepted. Do not calculate matched discount without matched underlying data; qualify comparison for moneyness.
- **Issue status:** accepted. Close specific passed tests; separate adjacent new defects. This review adopts that method.
- **Publication:** agreed owner decides. Notion/GitHub coordination should respect Brent's permission rules; a research board may be available as a working document without being certified for financial decision-making.
- **Stack diagram:** agreed useful. Describe ratios as illustrative, not measured margin or identical physical capacity. Preserve the diagram.
- **Verification:** agreed with count/invariant approach; this review used exact unique-ID count, current-value scans, actual embedded data and direct execution of functions. Quotes plus hash make findings reproducible across versions. Line numbers are useful on a hashed revision but not stable identifiers for later builds.

## 4. Next correction pass (v10.2 recommended, not a mandatory version)

**Keep scope small.** First correct V10-01 and V10-02, then V10-03/04/05 and V10-07/08. Retain the visual design, existing model and evidence table. Do not implement a fresh framework or new dashboard.

| Requirement | Done when |
|---|---|
| Financial consistency | No current stale warrant/lease/rank claims, data and export match corrected numbers |
| Economic model | Payback, sustained payback, NPV and funding deficit explicitly separated; cohort timing coherent |
| Sensitivities | Server vs network refresh share and GPU life assumptions disclosed; borderline case does not imply general economic viability |
| Source traceability | Exact per-metric observation dates with unknowns visibly marked |
| Quality gate | Invariant checks + independently reproducible model scenarios; actual browser tests if claimed |

Do not mark all issues solved on the basis of a polished response. Return version/hash, changelog, executable test results, distinct CLOSED / OPEN / DEFERRED / DISPUTED status, and the revised artifact. Deferred work such as full lease/funding bridge is acceptable if claims are moderated now.

## 5. Review limitations and decisions

- I independently inspected the HTML and response; ran the delivered pure JS functions with base, three-year, delay, loss-making and higher-refresh-share inputs; parsed the DOM source for duplicate IDs, input count and links; inspected the embedded JSON, CSV generator and source/provenance fields.
- I rechecked Epoch's upfront capex breakdown. AMD/lease/SpaceX corrections rely on the primary-source checks already documented in the prior reviews; this was not an independent refresh of every primary filing.
- No full browser rendering, download operation, real device, screen reader, print, or fresh company-wide market data verification was performed. Claude's reported tests are useful evidence but not independently observed browser outcomes.
- The calculator sensitivities use its own assumptions and are not investment forecasts. Model changes proposed here are recommendations, not modifications.
- **No source HTML changed.** This review is the next handoff; prior reviews remain historical.

