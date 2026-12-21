# AI Capex Scoreboard — Independent Audit and Revision Instructions

**Date:** December 18, 2026  
**Source artifact:** AI capex scoreboard.html  
**Status:** Static review complete; corrective implementation pending.

## Executive assessment

The existing scoreboard combines a strong visual design with useful research into GPU economics, financing structures, credit spreads and customer concentration. However, its financial and engineering calculations need correction before its investment conclusions can be relied upon.

**Priority:** Correct the underlying models before changing the visual design. Retain the standalone HTML architecture.

## 1. Audit findings

| Severity | Issue | Finding |
|---|---|---|
| Critical | Capex total | The prior audit calculated approximately $873–913B from individual figures versus the $800B headline; reconcile the periods and scope. |
| Critical | Token economics | The prior audit estimated approximately $88B/GW/year from token output and pricing assumptions, but the transition to $12.5B infrastructure revenue is not explicitly modeled. |
| Critical | Payback | Annual ownership costs include capital recovery; treating them entirely as cash operating costs double-counts capital. |
| Critical | Lease accounting | Unconsolidated SPV debt does not automatically mean the tenant has no recognized lease liability. |
| High | Capacity comparison | GW figures mix estimates, disclosures and forecasts from different years. |
| High | Liquidity | Restricted equity investments are not immediately available to fund capex. |
| High | GPU life | Collateral recovery, accounting useful life and commercial economic life are distinct. |
| High | Valuation | Trailing and forward P/E ratios appear in the same comparison column. |
| High | Confidence | The 50–85% confidence ratings lack a reproducible methodology. |
| High | Traceability | Source names are provided, but the HTML contains no clickable source links. |

### 1.1 GW economics and capital payback

**Prior review finding:** Epoch AI's estimate distinguishes annualized capital cost from cash operating expenditure.

Source: [Epoch AI — AI data center cost breakdown](https://epoch.ai/data-insights/ai-datacenter-cost-breakdown)

| Cost per GW | Amount |
|---|---:|
| Initial capex | $38B |
| Annual cash operating cost | $0.9B |
| Annualized capital cost | $7.6B |
| Annual total cost of ownership | $8.5B |

Using the scoreboard's assumed annual revenue of $12.5B/GW:

| Metric | Existing model | Corrected simplified model |
|---|---:|---:|
| Initial investment | $38B | $38B |
| Annual revenue | $12.5B | $12.5B |
| Annual cash operating cost | $8.5B | $0.9B |
| Annual operating cash surplus | $4B | $11.6B |
| Simple capital payback | 9.50 years | 3.28 years |

Formulas:

- Simple cash payback = initial capex / (annual revenue − annual cash operating cost).
- Annualized economic surplus = annual revenue − annual total cost of ownership.

The correction materially changes the interpretation of whether facilities can recover their capital before GPU obsolescence. It does **not** establish profitability: the simplified model excludes financing, replacement capex, taxes and construction delays and assumes the revenue and cost estimates are compatible.

### 1.2 Lease accounting

Under ASC 842-20-25-1, a lessee generally recognizes a right-of-use asset and lease liability at commencement, subject to applicable exceptions. Analyze consolidation separately under ASC 810.

Distinguish:

- Unconsolidated SPV debt.
- Recognized finance lease liabilities.
- Recognized operating lease liabilities.
- Contractual commitments for leases not yet commenced.
- Guarantees and contingent liabilities.

Reconcile and eliminate overlapping exposures. SpaceX's master finance lease and related transactions warrant particular attention. Retrieve and cite the exact relevant SEC filings and accounting guidance.

### 1.3 Alphabet liquidity

Using the scoreboard's own figures, subject to confirming the securities classification and debt definition:

| Metric | Amount |
|---|---:|
| Reported cash and securities | $265.1B |
| Restricted SpaceX investment | −$75.2B |
| Debt | −$126.1B |
| Illustrative adjusted net liquid position | $63.8B |

Reported net cash of $139B and adjusted liquidity measure different things. Display both, verify whether the restricted investment is included in the reported total, and avoid implying restricted assets can be immediately monetized.

## 2. Additional analytical issues

| Issue | Required correction |
|---|---|
| Self-funding | Net debt alone does not establish whether a company can self-fund. Model future operating cash flow, capex, lease payments and debt maturities. |
| GPU obsolescence | Separate physical reliability, commercial usefulness, performance competitiveness and residual value. |
| Power capacity | Distinguish utility power, IT load, installed capacity, energized capacity and available capacity. |
| AI versus conventional cloud | Do not apply AI-specific revenue per GW to conventional cloud infrastructure. |
| Customer concentration | Separate signed commitments, conditional commitments, backlog and recognized revenue. |
| CDS | Align observation dates, maturities and recovery assumptions. |
| Risk ranking | Distinguish credit, liquidity, technology, execution and valuation risks. |
| Financing | Include interest, cost of capital and refinancing. |
| Meta ROI | Model incremental advertising revenue, margin and productivity benefits rather than cloud rental revenue. |
| Circular financing | Quantify actual exposure rather than simply identifying relationships. |

### Internal inconsistencies to reconcile

- Microsoft lease commitments: $364.6B versus $329.1B.
- SpaceX debt figures: mismatched September and June dates.
- Microsoft described as most expensive while SpaceX displays a higher multiple.
- Self-funding claims are not supported by a forward liquidity model.
- Financing methods described inconsistently as four and five.
- The $3.56T off-balance-sheet exposure headline lacks an explicit reconciliation demonstrating no overlapping obligations.

## 3. Recommended engineering model

Build an interactive sensitivity calculator within the existing GW section.

Illustrative results using $38B initial capex and $0.9B annual cash operating cost:

| Annual revenue/GW | Cash operating surplus | Simple payback |
|---:|---:|---:|
| $4B | $3.1B | 12.3 years |
| $6B | $5.1B | 7.5 years |
| $8B | $7.1B | 5.4 years |
| $10B | $9.1B | 4.2 years |
| $12.5B | $11.6B | 3.3 years |
| $15B | $14.1B | 2.7 years |

These are illustrative calculations, not forecasts; they exclude replacement capital, financing and taxes.

| Adjustable parameter | Purpose |
|---|---|
| Construction cost/GW | Infrastructure capital intensity |
| GPU/networking cost | Replaceable technology investment |
| GPU useful life | Replacement cycles |
| Facility useful life | Long-lived infrastructure |
| PUE | Facility versus IT power |
| Utilization | Monetizable compute capacity |
| Revenue decline/year | Pricing pressure |
| Performance improvement/year | Technology advancement |
| Cost of capital | Financing hurdle |
| Construction delay | Deferred revenue and carrying cost |
| Residual value | Remaining economic value |

Calculate NPV, IRR, cash payback, annualized economic profit and break-even utilization. Show bull/base/bear outcomes.

## 4. Website and code review

| Component | Assessment |
|---|---|
| Visual design | Strong |
| Plain-language definitions | Strong |
| Company comparison | Useful but inconsistent |
| Company deep dives | Good structure |
| Dark mode | Implemented in CSS |
| Tab navigation | Implemented in JavaScript |
| Source hyperlinks | None found |
| Duplicate HTML IDs | None found |
| Data maintainability | Poor |
| Calculation reproducibility | Poor |
| Mobile responsiveness | CSS implemented; not browser-tested |
| Offline portability | Mostly standalone; external Google Fonts |
| Historical tracking | Not implemented |

Repeated manually entered data in approximately 1,262 lines of HTML creates update errors. Centralize shared financial data in an embedded JSON object and generate dependent displays from it. Do not add a framework or database unless justified.

## 5. Prioritized improvements

| Priority | Feature | Benefit |
|---|---|---|
| P0 | Correct financial models | Prevent misleading conclusions |
| P0 | Clickable primary sources | Auditability |
| P0 | Centralized data | Consistency |
| P1 | Interactive GW economics | Test the AI investment thesis |
| P1 | Quarterly financial history | Show trends |
| P1 | CDS and credit spread history | Monitor credit deterioration |
| P1 | Cash-flow and debt-maturity forecast | Assess financing sustainability |
| P2 | Customer exposure matrix | Visualize interconnected risks |
| P2 | Bull/base/bear valuations | Evaluate alternative outcomes |
| P2 | Revision and validation log | Preserve continuity |

Consider CoreWeave, Nvidia, Broadcom and private-credit providers in a separate ecosystem view, not as directly equivalent hyperscalers.

---

## 6. Copy-ready instructions for the implementing AI agent

### Objective

Improve the financial accuracy, engineering rigor, source traceability and maintainability of the existing AI Capex Scoreboard.

Preserve the handwritten infographic design, company deep dives, educational definitions, dark mode and standalone HTML portability. Do not rebuild the application from scratch.

### P0 — Mandatory corrections

1. Correct the GW economics model. Epoch AI's $8.5B annual total cost of ownership includes $7.6B of annualized capital costs and $0.9B of annual operating costs. Verify the original source, then separate cash payback from annualized economic profitability. Never double-count capital expenditure.
2. Reconcile six-company capex totals against individual figures. Distinguish calendar-year estimates from fiscal-year guidance.
3. Correct lease accounting under ASC 842 and consolidation analysis under ASC 810. Separate unconsolidated SPV debt, recognized lease liabilities, uncommenced leases, guarantees and other commitments. Prevent double counting.
4. Recalculate Alphabet's usable liquidity after verifying the classification of restricted equity investments. Display reported net cash and adjusted net liquid assets.
5. Reconcile repeated metrics, particularly Microsoft's lease commitments and SpaceX's balance-sheet dates.
6. Do not compare trailing P/E with forward P/E in the same valuation column.
7. Replace unsupported confidence percentages with documented evidence-quality scoring.
8. Add clickable primary-source references at the metric level. Identify observation date, reporting period, source, definition and data status (reported, estimated, forecast or derived).

### P1 — Improve analytical capability

- Create an interactive GW economics model with adjustable construction cost, GPU cost, replacement cycles, facility life, PUE, utilization, revenue, operating cost, financing cost and construction delays.
- Calculate simple cash payback, annualized economic profit, NPV, IRR, break-even utilization and bull/base/bear outcomes.
- Separate utility power, IT power, energized capacity, deployed hardware and monetizable compute.
- Create distinct risk assessments for liquidity, credit, technology obsolescence, customer concentration, execution and valuation.
- Add quarterly trends for operating cash flow, capex, free cash flow, debt, lease commitments and credit spreads.
- Develop a forward financing model incorporating debt maturities, lease commencement schedules and potential funding shortfalls.

### P2 — Improve research

- Add a customer and financing exposure matrix covering hyperscalers, AI labs, semiconductor suppliers, lenders and private-credit providers.
- Distinguish confirmed contractual exposure from speculative or conditional exposure.
- Present bullish and bearish interpretations of the AI infrastructure investment cycle.
- Avoid treating negative free cash flow as proof of distress or positive net cash as proof of self-funding capability.

### Architecture

- Maintain a single standalone HTML deliverable.
- Store repeated data in one embedded JSON structure.
- Generate tables, charts, totals, valuations and company summaries from shared data.
- Avoid unnecessary frameworks, servers and dependencies.

### Validation and acceptance criteria

- [ ] All totals reconcile within stated rounding tolerances.
- [ ] Derived calculations are reproducible.
- [ ] Material numerical claims have verified primary sources and working links.
- [ ] Capital costs and lease obligations are not double-counted.
- [ ] Repeated values are consistent.
- [ ] Reporting periods and units are explicitly identified.
- [ ] Missing or unverified data is clearly labeled.
- [ ] Bull/base/bear calculations pass independent arithmetic checks.
- [ ] Tabs work with mouse, touch and keyboard.
- [ ] Desktop and mobile layouts are tested.
- [ ] Document remains usable offline with fallback fonts.
- [ ] Revision history records corrections, sources and unresolved uncertainties.

Return the revised HTML, concise changelog and validation report that identifies what was and was not independently verified. Do not claim financial validation merely because the page renders correctly.

## 7. Overall assessment

| Category | Qualitative score |
|---|---:|
| Visual presentation | 9/10 |
| Educational value | 8/10 |
| Research breadth | 8/10 |
| Financial methodology | 5/10 |
| Engineering methodology | 4/10 |
| Source traceability | 3/10 |
| Maintainability | 4/10 |
| Investment decision readiness | 4/10 |
| Overall (rounded average) | 5.6/10 |

These are reviewer judgments, not statistical confidence scores.

The major problem is that the presentation is more convincing than the underlying calculations warrant. Correcting the capital-payback model materially changes the investment thesis.

## 8. Validation and project status

- **Goal:** A reproducible, traceable AI infrastructure and credit-risk dashboard.
- **Done criteria:** All P0 items and acceptance criteria pass.
- **Completed in prior review:** Static HTML review, structural checks, selected arithmetic checks and targeted source verification.
- **Not completed:** Comprehensive verification of every financial figure, live browser testing or independent multi-agent review.
- **Decision:** Preserve the design and standalone architecture; prioritize accuracy and shared data.
- **Next action:** Implement P0 corrections, verify primary sources, then run acceptance tests.
- **Changelog v1.0:** Markdown consolidation of the prior audit and implementation instructions; no changes to source HTML.

**Scope note:** This Markdown reproduces the earlier audit and its recommendations, with minor clarifications. It is not a fresh external-source audit; the implementing agent must recheck source links, filing dates, figures and calculations. The source HTML was not modified. This is research feedback, not investment advice.
