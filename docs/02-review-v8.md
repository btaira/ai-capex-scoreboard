# AI Capex Scoreboard v8 — Independent Regression Review for Claude

**Review date:** December 20, 2026  
**Actual reviewed artifact:** AI capex scoreboard(1).html, v8 dated December 20, 2026; 183,989 bytes, 1,692 lines.  
**SHA-256:** abc92154868daf2a8d83042a467809c8885c49ac99558de9a4d793b4d4a771b6  
**Reference:** AI_Capex_Scoreboard_Review_2026-12-20.md (previous review of December 18 baseline).  
**Scope:** Re-review of the actual new HTML; source inspection, independently recomputed arithmetic, targeted primary-source financial checks. No live market-data refresh, full browser/mobile run, or investment recommendation.

## Executive decision

**Substantially improved, but not ready for release as a validated investment tool.** The largest original arithmetic error is fixed. The new semiconductor-financing section adds valuable breadth but introduces a new material warrant-accounting error. Close the financial/model issues before expanding the research further.

Preserve the design, source table, revision log, and standalone portability. Do not rebuild the application.

## 1. Prior P0 acceptance results

| Previous finding | v8 status | Evidence and remaining action |
|---|---|---|
| P0-01 Capital payback | PARTIAL PASS | Lines 306–360 separate cash operating cost and total economic cost. 3.28 / 4.31 years are correct for stated rounded inputs. New economic-profit and life-cycle interpretations still need correction. |
| P0-02 Capex totals | PARTIAL PASS | Header now $875–925B, appropriate rounded representation of $873–923B. Mixed fiscal/calendar years and cash/financed capex are unresolved; “Meta spends the least” is false for the six-company chart. |
| P0-03 GW/token revenue | PARTIAL | New stack diagram usefully separates revenue layers. Inconsistent utilization, power boundary, unsupported markups and application to mixed GW bases remain. |
| P0-04 Lease accounting | PARTIAL | $3.56T replaced with $2.8T and overlap caveat; Microsoft updated to September $364.6B. ASC 842/810 bridge and SpaceX obligations still misleading. |
| P0-05 Liquidity and FCF | PARTIAL | Alphabet's $63.8B adjusted figure is present in prose and JSON; the graph/risk conclusions and funding bridge remain incomplete. SpaceX debt dates remain contradictory. |
| P0-06 Credit and valuation | PARTIAL | Trailing and forward P/E split. Credit tiers replace self-funding in summary; stale dates, unsupported ranking, confidence and default-probability methodology remain. |

**No prior P0 finding is fully closed against all original acceptance criteria.** That is not a claim that the improvements failed: several sub-tests pass. Continue with a narrow correction release rather than adding more sectors.

## 2. New P0 — semiconductor warrants and financing

### 2.1 AMD: $5.7B is not grant-date fair value

**Verified error, lines 421–441.** The page adds $1.2B warrant liability to $4.5B unrecognized grant-date value, labels $5.7B grant-date value, then derives a 29× disparity and 4.8–9.5% discount.

[AMD quarterly filing, September 26, 2026, Note 14 and other-income table](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm?trk=public_post_comment-text) reports different measurement bases:

| Metric | Amount / interpretation |
|---|---:|
| Warrants outstanding, maximum potential shares | 320M |
| Weighted average grant-date fair value per share | $14.25 |
| Implied aggregate original grant-date valuation | **$4.56B** (320M × $14.25) |
| Remaining unrecognized grant-date value | $4.5B (rounded filing amount) |
| Revalued liability for qualifying recognized revenue | $1.2B |
| Fair value per warrant share on Sept 26 | $178.58 |
| Q3 change in warrant liability, other income/expense | $1.097B loss |
| Maximum illustrative intrinsic value at dashboard price $512.84 | $164.1056B (320M × [$512.84 − $0.01]) |

**Do not add historical grant-date value to remeasured liability and call it historical cost.** The liability includes subsequent remeasurement through other income/expense. The $164B number is a hypothetical full-vesting, full-exercise intrinsic value at an unverified snapshot price; it is not realized cost, net dilution, or fair value. Use stock price, valuation date, existing diluted share count, and vesting constraints. All shares had not vested or become exercisable as of September 26; that historical status is not necessarily current.

Corrected illustrative ratio = $164.1056B / $4.56B ≈ **36×**, not 29×. Do not characterize this ratio as a measurement of actual dilution or probability of exercise.

The $5.7B / Meta-only $60B calculation also uses both customers' accounting amount against one customer's purported contract value. Do not report 9.5% as a Meta discount. If two contracts were hypothetically $120B combined, $4.56B / $120B = 3.8%, but the combined denominator is unverified and a grant-date accounting amount is not a realized cash discount. Remove the conclusion that the discount is ordinary until contract-specific revenues and warrant values can be reconciled.

The page's $1.097B mark-to-market loss may be compared with operating income for scale, but it is recorded **below operating income** and does not reduce operating profit by 39%. Label numerator and denominator and distinguish GAAP vs adjusted earnings.

**Acceptance test:** Reproduce $4.56B, correctly classify $1.2B and $4.5B, calculate hypothetical intrinsic value separately, and omit any cross-customer discount calculation as a factual conclusion.

### 2.2 AMD purchase commitments vs announcements

**Verified:** [Meta warrant 8-K](https://www.sec.gov/Archives/edgar/data/2488/000000248826000045/amd-20260223.htm) identifies an initial binding 1-GW purchase and additional purchase-dependent vesting up to 6 GW. [AMD/OpenAI announcement](https://newsroom.amd.com/news/amd-and-openai-announce-strategic-partnership-to-d/) describes a multi-generation 6-GW deployment plan and initial MI450 deployment.

Therefore “14 GW of orders” overstates what these announcements alone establish. Distinguish signed initial commitments, contingent maximums, options, projected deployments, and delivered capacity. Avoid claiming every future generation is MI450. Verify the Anthropic terms and Microsoft's arrangement directly; unverified in this pass. Do not add overlapping equity purchases or investments without checking whether they are the same transaction.

### 2.3 Marvell: vesting and value comparison

[Marvell August 2026 8-K](https://www.sec.gov/Archives/edgar/data/1835632/000119312526356217/d412696d8k.htm) confirms up to 58,970,907 shares at $206.58. But 1,360,867 shares are time-based; the remaining shares vest on discretionary purchases in 240 tranches, one per $500M of relevant revenue.

- $12.182B is maximum hypothetical exercise proceeds if all warrants are exercised, not already paid in.
- $120B (240 × $500M) is a threshold for full purchase-dependent vesting, not a guaranteed revenue contract.
- The 5.4× revenue-per-share comparison is not economically valid: share count, market price, strike, volatility, vesting, stock splits, and issuer capital structure differ. Compare expected grant-date value as a percentage of matched eligible revenue, or net dilution/cost under the same scenario, instead.

Remove universal statements such as “only one other company uses this structure” unless a documented search scope supports them. “None found in examined disclosures” is appropriate. The newly added Nvidia, Broadcom, Anthropic IPO and supplier-investment figures need individual sources; no primary citation for AMD or Marvell is actually present in v8's anchor links.

## 3. P0 — Remaining engineering and financial corrections

### 3.1 Cash payback fixed; economic profit and replacement still incorrect

Verified source: [Epoch AI one-GW model](https://epoch.ai/data-insights/ai-datacenter-cost-breakdown?trk=article-ssr-frontend-pulse_little-text-block).

**Pass:** Rounded $38/($12.5 − $0.9) = 3.28 years; $50/($12.5 − $0.9) = 4.31. Exact Epoch figures $37.883B, $0.907B annual opex, $7.607B annualized capital yield ~3.27 years and $3.986B annualized surplus at $12.5B assumed revenue.

**Still open, lines 330–386:**

1. The $50B project cannot reuse Epoch's $8.5B total cost and call its surplus 8%. Recalculate cost recovery for the added $12B, using actual asset composition and capital-life assumptions. Even proportionally scaling Epoch's $7.6B capital recovery by 50/38 gives ~$10B annually, ~$10.9B economic cost including opex, and ~$1.6B surplus. This is an illustration, not a sourced $50B facility cost.
2. Annualized surplus divided by initial investment is **not** IRR, ROI, or a conventional total investor return after financing. Label it economic surplus as percent of initial capital and show discounted cash-flow IRR separately.
3. Epoch's annualized costs assume different asset lives: approximately 5 years for IT equipment and 14 years for facilities. Compare the incremental GPU replacement cost to remaining cash flows, not the full $38B investment to a single GPU lifetime. Existing buildings, utility works, and land do not disappear when GPUs are replaced.
4. Exact cash-payback threshold based on rounded inputs is $0.9 + $38/5 = $8.5B/yr for five years, and $0.9 + $38/3 ≈ $13.57B/yr for three years. The current ~$8B and ~$13B labels understate both.
5. Moody's collateral recovery in a stressed default scenario is not productive economic useful life. A three-year GPU life does not by itself prove the project fails, nor does simple payback in 2.8 years prove AMD second-sourcing ensures economic viability.
6. Opex includes some property/payroll taxes in Epoch's model. The omission statement should distinguish taxes already included from corporate income tax not modeled.

**Model for next revision:** Year-by-year unlevered cash flows, beginning with separate facility / server / network / land costs, replacement schedules, occupancy and pricing, electricity and PUE, residuals, construction and commissioning timing, discount rate. Calculate NPV, IRR, payback and peak cash need. Keep the simple worked example as an explanatory baseline.

### 3.2 GW revenue stack: helpful graphic, overconfident conclusion

Lines 231–301 and 487: 0.21 Q/day × 365 × $1.15/million ≈ $88.15B/yr. The 0.29 Q/day at 20% and 0.86 Q/day at 60% imply 1.43–1.45 Q/day theoretical, or ~0.645 Q/day at 45%, not 0.21. If these refer to another model/hardware generation, state explicitly. No single calibrated benchmark is supplied.

The layer diagram is useful; keep it. But the shell-to-infrastructure ~9× and infrastructure-to-lab ~6.8× are **illustrative ratios** formed from different sources and denominators, not measured markups on the same facility. The “nobody is wrong” assertion is unsupported. The lab arithmetic ($88B/4 = $22B/GW; $88B − 4×$13B = $36B or 40.9%) works for one hypothetical four-GW example. It cannot establish actual 75% research share or recognize training compute as COGS rather than R&D. Label $36B as revenue less illustrative compute rent before other costs, not gross margin.

Correct “five of six are infrastructure owners” to distinguish operators selling capacity externally from companies consuming compute internally or operating AI services. SpaceX's $125B/yr at 10 GW is a hypothetical infrastructure-rent equivalent, not its revenue forecast. Explicitly align power measurement: 1 GW IT load at 1.14 PUE = 1.14 GW facility power; 1 GW facility = 0.877 GW IT load. Electricity utilization and token-serving utilization are not interchangeable.

### 3.3 Capex and capacity scopes

- Capex min/max test passes: $873–923B. Retain rounded ~$875–925B but state mixed fiscal/calendar basis until harmonized; big four range $700–740B; five $790–835B. Header should not say all spend this calendar year if Oracle is fiscal guidance.
- Rename “Capex: Meta spends the least” to “Meta spends the least of the big four.”
- 2028 forecast bars are estimates, not promises; solid bases mix dates and quality. The first three sum to ~40 GW vs quoted 39, so label approximate rounding. Do not attribute all capacity to AI or use 2028 AI-specific cost assumptions for all conventional cloud. Add base observation date in every row, target source and IT/facility basis.
- Treat $32B/GW lower-cost case as scenario; supplier gross margin is not directly equivalent to available customer savings.

### 3.4 Balance-sheet recognition and liquidity

[Microsoft September 2026 10-Q](https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm) confirms September uncommenced leases $364.6B including conditional arrangements; existing operating and finance lease undiscounted payments $33.012B / $95.246B and recognized liabilities $27.477B / $70.973B. [ASC 842-20-25-1](https://storage.fasb.org/ASU_2016-02_Section_A.pdf#page=107) generally requires asset and liability recognition at lease commencement. Minority ownership does not establish nonconsolidation under ASC 810.

The new $2.8T overlap caveat helps but “signed but off the books” and “cannot walk away” remain too definitive. Use a reconciliation by liability, conditional commitments and guarantees, not an unreconciled aggregate. Label Moody's figure reported by Moody's, and source actual rating research or state unverified.

[Alphabet's September filing](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm) confirms the restricted SpaceX stock is included in the $265.098B total; the v8 caveat that classification hasn't been confirmed can be updated with this source. Use $63.8B adjusted net position (based on dashboard debt) beside $139B headline, including chart. The adjusted figure remains illustrative; restrictions are short-term and may expire. No “could repay all debt tomorrow” inference.

SpaceX debt still conflicts: lines 668/JSON use $38.8B with September, source notes line 1524 say June. [September SEC debt disclosure](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/R18.htm) shows ~$38.006B principal and ~$37.861B carrying value. Reconcile any additional debt-like item.

SpaceX's $51.3B equipment value is not rent principal; line 1308 remains wrong. [October commitment 8-K](https://www.sec.gov/Archives/edgar/data/1181412/000110465926118614/tm2628247d1_8k.htm) describes ~$40B principal with closing conditions. Verify the subsequent final filing, terms and date before stating executed and unconditional; rent includes interest and ongoing expenses. “No balloon” does not mean no refinancing or funding risk for the issuer. Lenders can still incur default/recovery losses. Do not call secured debt literally unsecured.

### 3.5 Credit and valuations

- Keep separate P/E columns. Add EPS period/definition and aligned price date, N/M for loss, no multiple for missing values. Microsoft trailing vs Oracle forward cannot establish respective expensiveness.
- Summary labels “credit risk rank” place SPCX sixth, despite Oracle CDS 399.7 bps vs SPCX 279 bps and commentary saying second-weakest credit. State ranking method by risk dimensions or remove ordinal labels until reconciled.
- Credit tiers from JPMorgan are not actual funding runway. The header and FCF section still assert self-funding; build a consistent forward funding bridge including cash capex, lease principal, debt maturities, funding proceeds and liquidity reserves, with cash flow categories reconciled.
- CDS values and tenor conventions need common observation dates, recovery rate, source and implied vs realized probability distinction. Do not compare coupon to yield or different maturities as equivalent.
- Keep the confidence discussion only if qualitative and tied to evidence. Percent scores should not imply calibrated probabilities; use source quality, freshness and estimate/actual classification.

## 4. P1 — Code and usability regression findings

**Static checks passed:** valid embedded JSON; six tabs/six panels with corresponding IDs; no duplicate IDs; 26 unique anchor links. Tab mouse/arrow-key code and print stylesheet exist. Actual link availability, rendering, keyboard, mobile and print behavior were not comprehensively tested.

- JSON exists, but is not the canonical generator of the visible charts/tables. The JS only uses it for exporting. Visible values remain hard-coded and can drift. Generate computed and repeated fields from a common data object. Keep narrative context in HTML. Add metric-specific dates, sources, status and provenance.
- In v8, all file-download buttons are removed outside a Claude host implementing window.claude.use('downloads'). That's a regression for Brent's offline standalone HTML: CSV and JSON exports cannot work in an ordinary browser. Add normal browser Blob/URL.createObjectURL + anchor download fallback; preserve host integration only as optional enhancement. Export original or clean HTML rather than serialized mutated DOM (which may already have removed buttons).
- CSV exports omit adjusted Alphabet net cash and mix capex ranges in one text cell. Add numeric min/max columns, metric dates, units and source fields or separate tidy long-form dataset. Remove nonstandard footer comment from machine-readable CSV or place metadata in separate columns.
- Four companies' displayed rounded net values differ by $0.1B from cash minus debt displayed in JSON; likely rounding from finer source values. Store unrounded actuals, derive values, and show consistent rounding. Combined net $63.8B is arithmetic on reported displayed totals, not a liquidity-adjusted total.
- No user-input controls exist in current HTML: sensitivity table is static. Provide a compact calculator after P0; test zero/negative cash margin, 0% utilization, deployment delay, replacement capex and different asset lives.
- Source table labeled “Primary sources” includes many secondary summaries. Change title to “Evidence and sources” and link original filing/announcement where available. Meta row links June filing even though September is used; Microsoft links trade press instead of its actual 10-Q. Add source anchors for new AMD/Marvell data.
- Test mobile width 375/768px, desktop, print/PDF, keyboard focus/roving tabindex, zero console errors, external fonts unavailable, local downloads, and data-to-chart equality. Do not claim a test passed until performed.

## 5. Focused next assignment for Claude (v9)

1. **P0:** Correct AMD warrant math and accounting, Marvell contingent revenue/exercise wording, and all propagated conclusions including revision summary.
2. **P0:** Correct the $50B economic-profit case and exact thresholds, replace GPU-life assertions with cohort-based economics, fix token benchmark mismatch and stack interpretation.
3. **P0:** Fix remaining liability/credit/liquidity assertions and the SpaceX inconsistency. Cite primary filings above and document uncertain scopes.
4. **P1:** Move repeated calculations to the embedded data, fix browser-native CSV/JSON export, add evidence links and a simple calculator. No new framework.
5. Return one revised HTML, version/hash, changelog, and issue-level PASS / FAIL / UNVERIFIED / DISPUTED with tests. Use the existing Notion handoff/claim protocol and GitHub if already authoritative. Do not publish or share without Brent's authorization.

### Release checklist

- [ ] AMD grant-date valuation $4.56B and remeasured liability/unrecognized cost separately shown.
- [ ] 14 GW labeled potential scope, not confirmed orders; Marvell $120B threshold vs committed revenue and $12.18B contingent exercise proceeds explained.
- [ ] Exact payback threshold and separate $38B vs $50B capital recovery; no comparison to distressed collateral as productive life.
- [ ] All token scenarios and power denominators reproducible.
- [ ] Company capex scopes and 2028 forecast labels reconcile; no unsupported self-funding claims.
- [ ] Lease/accounting bridge, restricted liquidity, debt/lease dates, risk ranks and valuation bases reconciled.
- [ ] Every load-bearing claim linked to evidence and identified as actual/derived/estimate/scenario.
- [ ] Normal-browser exports work, machine-readable CSV/JSON match page, and representative mobile/desktop/print checks pass.

**Changelog:** v8 review supersedes the prior baseline-only status with direct review of the newly uploaded artifact. The previous audit remains historical. No HTML changes were made. Targeted financial primary-source checks performed; full financial certification and browser testing remain outstanding.
