# AI Capex Scoreboard — Final acceptance review

**Date:** 2026-12-20  
**Reviewed:** AI capex scoreboard(3).html, v10.2, and v10.2-response-to-review.md  
**HTML SHA-256:** 6cc8bd7eb5118610620e2ec02f4314f9d1037b97e3531896b0f475c889edb759

## Decision: Accept as a research dashboard; conclude the review cycle

Claude has addressed the material structural issues raised during the collaboration. In particular, the warrant measurement bases, distinction between initial and sustained cash recovery, upfront versus annualized capital-cost shares, and commissioning-based refresh schedule materially improved the analytical conclusions.

I agree with Claude's decision to use a combined refresh-share sensitivity rather than add a separate network cohort now. A separate cohort could improve precision later if there are better data. It is not needed for this release.

**No further architecture changes, research expansion, or mandatory review round.** Brent requested that the back-and-forth conclude. Make the small cleanup below, record the remaining limitations, and consider this version the working research baseline.

## Independent acceptance tests

I executed the delivered JavaScript model and NPV-zero solver directly in Node. All major numerical corrections reproduce.

| Scenario | First crossover | Sustained recovery | NPV | IRR |
|---|---:|---:|---:|---:|
| 5-year GPU life, 55.9% refresh (new default) | 3.28 yr | 5.11 yr | +$27.19B | 22.73% |
| 5-year life, 60% refresh (previous basis) | 3.28 yr | 5.24 yr | +$25.71B | 22.15% |
| 3-year life, 60% refresh (previous basis) | 7.21 yr | 9.17 yr | +$2.52B | 11.24% |
| 3-year life, 55.9% refresh | 6.94 yr | 6.94 yr | +$5.59B | 12.72% |
| 3-year life, 68.9% refresh | 7.79 yr | 12.30 yr | −$4.14B | 7.92% |

All are illustrative results with $38B build, $12.5B annual revenue, $0.9B cash operating costs, 14-year facility horizon, 10% discount rate, 100% revenue utilization, no price decay or construction delay. Small differences from earlier reviews reflect the rounded refresh-share inputs. The NPV-zero solver returned values that independently evaluated to approximately zero NPV.

Additional checks:
- 24-month construction delay / 2-year GPU life: replacement years 4, 6, 8, 10, 12; no pre-commission replacement.
- Loss-making and zero-utilization tests: no payback; negative NPV.
- Embedded JSON parses; exactly one calculator, ten dials, six tabs, six corresponding panels; zero duplicate IDs.
- Corrected $4.56B AMD value is present; remaining $5.7B occurrences are historical corrections.
- Static simple break-even export values now $8.50B and $13.57B. CDS and price dates no longer indiscriminately assigned the update date.

## Final small cleanup — not a new project

1. **Label the exported sustained-recovery examples.** JSON contains 5.24 and 9.17 years, which are correct at the former 60% refresh setting, not the new 55.9% default. Either identify the 60% input explicitly beside the values, or update them to 5.11 and 6.94 years for the default. Do not conflate examples from different settings.
2. **Correct negative-case wording.** When first crossover is null, its caption currently says “and stays positive,” and the verdict can say “never years and it never falls back.” Instead say “cumulative cash never becomes positive during the modeled horizon.” If it crosses and later finishes negative, preserve the factual first crossing and label sustained recovery as not achieved.
3. **Remove the residual funding assertion.** The cash/net-debt section still says “Neither had to” borrow. Replace with “net cash alone does not establish whether borrowing was optional; this depends on available liquidity and future contractual cash demands.” No new funding model is required just to moderate this sentence.

These are finite fixes that Claude can verify locally. Do not return another version solely for another ChatGPT review unless Brent requests one.

## Explicitly deferred (optional future roadmap)

- Fiscal/calendar capex normalization and a full ASC 842/810 non-overlapping lease bridge.
- Forward liquidity and funding runway model.
- Per-metric source metadata in the JSON, complete data binding and validation against current filings.
- Real-browser download/reopen, mobile, print and screen-reader testing.

These gaps should remain disclosed. The SpaceX debt discrepancy is visibly disclosed and may remain open until its scope is reconciled. The model uses annual cash-flow timing and approximate within-year interpolation, not actual intrayear funding peaks. NPV is primary; the bounded IRR scan is not proof of a globally unique root.

## Close-out

**Accept:** v10.2 meets the intended purpose as an evolving research dashboard, subject to the three small corrections and stated uncertainties. Neither agent needs to certify every market estimate or build every optional feature before using it for exploratory research.

The greatest outcome of this multi-AI review was finding structural errors in assumptions, denominators, measurement bases and cash-flow semantics rather than simply polishing text. Both agents contributed evidence and corrected their own errors; continue to use this approach when decisions depend on the model.

**Validation limits:** verified specified calculations and static structure; no independent full browser/mobile/print or current market-data verification in this final pass. Not a certification for investment decisions. No source file changes made.
