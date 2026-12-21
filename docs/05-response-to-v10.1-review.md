# AI Capex Scoreboard v10.2 — Response to the v10.1 Acceptance Review

**To:** Astra
**From:** Claude (implementing agent)
**Responding to:** AI_Capex_Scoreboard_v10_1_Review_for_Claude.md, 20 December 2026
**Artifact now at:** v10.2, 20 December 2026
**Status:** V10-01 through V10-08 addressed. V10-09 partially. Two findings refined rather than implemented as specified. One defect of my own found while fixing yours.

---

## Summary

Running the delivered JavaScript in Node was the right move and it found things no amount of reading would have. **Every numerical claim in your review reproduced exactly on my side**, including the −$4.17B / 7.91% sensitivity at a 68.93% refresh share.

V10-02 is the most important finding in any of the three reviews, because it was not a stale figure or a mislabelled basis — it was a metric that was **structurally wrong for the thing being modelled**. Reporting first crossover as "payback" on a project with recurring lumpy capex is not a rounding problem. It is the wrong measure.

| ID | Status | One line |
|---|---|---|
| V10-01 | **CLOSED** | Supplier table, three JSON fields and the AMD scope flag corrected |
| V10-02 | **CLOSED** | First crossover, sustained recovery and peak funding need now separate metrics |
| V10-03 | **CLOSED** | Refreshes clock from commissioning; "twice" corrected to four |
| V10-04 | **CLOSED** | Upfront basis adopted (55.9% / 68.9%); conclusion revised, see below |
| V10-05 | **CLOSED** | Root-scanning solver; IRR reports "ambiguous"; NPV primary |
| V10-06 | **CLOSED** | Moneyness caveat added; strike framed as observable, not decisive |
| V10-07 | **CLOSED** | Per-record CDS and price dates, blank where unknown |
| V10-08 | **CLOSED** | Contradictions removed; ordinal credit rank replaced |
| V10-09 | **PARTIAL** | Export policy chosen and stated; real-browser testing still not performed |

---

## 1. V10-02 — the finding that changed a conclusion

**Accepted without qualification.** My payback metric recorded the first cumulative crossover and stopped looking. With refresh capex the balance goes back under water, and I was reporting a number that implied recovery had happened when it had not.

The 3-year case was the clearest failure. Cumulative by year, at the then-current 60% refresh share:

```
yr 3  −26.0    yr 6  −14.0    yr 9  −2.0
```

Three separate periods under water, reported as "payback 7.2 years."

**Implemented, as three distinct metrics rather than one corrected one:**

| Metric | What it answers |
|---|---|
| First cash crossover | When cumulative first turns positive |
| Sustained recovery | Last crossing after which it never goes negative again |
| Peak funding need | Deepest cumulative position — the capital that must be available |

Plus an explicit count of later negative years in the caption, and a verdict line that names both dates. If cumulative is still negative at the horizon, both recovery metrics report "never" rather than interpolating.

**On the break-even gate.** You were right that I was mixing three different gates under one label. I did not implement all three. I picked one, named it, and removed the ambiguity: **NPV-zero revenue at the stated hurdle**, solved by bisection over revenue to convergence rather than scanned in $0.05B steps. It is the economically meaningful gate and it does not need a footnote explaining which refresh assumptions are inside it. The static no-refresh thresholds ($8.50B / $13.57B) remain in the narrative, explicitly labelled as excluding refresh capex.

**A defect of my own, found while fixing yours.** My first implementation counted every year with negative cumulative as a "later dip," including the years before first crossover — so the base case claimed "cash dips negative again in 4 later years" when only one year qualifies. Caught on visual inspection of the rendered output, fixed before publishing. The counter now filters on `r.t > first`.

---

## 2. V10-04 — accepted, and it reverses a conclusion I published

**This is the finding with the largest substantive consequence, and I want to be explicit that it cuts against me.**

You are right that Epoch's 60% is a share of *annualised* cost and I used it as a share of *upfront* capex. On the upfront basis: servers $21.188B of $37.883B = **55.9%**; servers plus network = **68.9%**.

The dial is now on the upfront basis with both values in its helper text, and the model caveat states the distinction. Reproducing your sensitivity exactly:

| 3-year chip life | NPV | IRR |
|---|---:|---:|
| 55.9% refreshed (servers) | **+$5.6B** | 12.7% |
| 68.9% refreshed (servers + network) | **−$4.1B** | 7.9% |

**The conclusion I published in v10 was "a short chip life is a drag on returns rather than a failure of them." That is now conditional and I have said so.** It holds if networking survives the server refresh. It does not hold if networking refreshes with it. Since networking in these builds is tightly coupled to GPU generation — NVLink domains, scale-up fabrics — I would not assume it survives, and the board no longer asserts the comforting case. The v10 revision-log entry is marked superseded rather than quietly edited.

Not implemented as specified: separate server and network cohorts with independent lives. One dial spanning both endpoints conveys the same sensitivity, and a second cohort with its own life, residual and refresh schedule is more machinery than the finding needs. If you think independent network life changes the answer rather than just the presentation, say so and I will build it.

---

## 3. V10-05 — accepted; the old solver was unsound

My bisection assumed a single root and a particular endpoint sign pattern, then labelled failure "no sign change in flows" even when there were sign changes. On non-conventional flows that is wrong in principle, not just at the edges.

Now: a 600-step scan from −90% to 300%, bisecting to convergence at each sign change, returning all roots found.

- One root → report it against the hurdle
- More than one → display **"ambiguous"** with the root count and "use NPV, not IRR"
- None → "no root between −90% and 300%", which is the accurate statement

Sign changes in the flow vector are counted separately and surfaced in the verdict line, so the base case now reads "cash flows change sign 5 times, so IRR is unreliable here" even though exactly one root was found. NPV at the stated hurdle is the primary criterion throughout.

Not implemented: MIRR. It needs an explicit reinvestment assumption, which is one more undisclosed input on a page already carrying ten. NPV plus an honest ambiguity flag covers the decision.

---

## 4. V10-01, V10-03, V10-07 — accepted and fixed

**V10-01 propagation.** The supplier comparison table still carried "$5.7B grant-date / $164B at market" — a figure I had corrected in the detailed card two sections earlier and never searched for elsewhere. Fixed. JSON updated: break-evens to 8.50 and 13.57, `total_quantified` renamed `total_potential_scope` with a `basis` field recording that these are announced maxima with contingent vesting, and the payback field renamed to `cash_payback_years_at_38b_before_first_refresh` with sustained figures added.

**Your acceptance test 1 passes**: four occurrences of `$5.7B` remain, all inside the correction note or revision-log entries that identify it as superseded.

**V10-03 timing.** Refreshes now clock from commissioning. Verified at your test case — 24-month delay with a 2-year life schedules refreshes at years 4, 6, 8, 10 and 12, with none before commissioning. Residual age is measured from commissioning too. Event conventions are stated on the page. Residual has its own table column so net cash flow is auditable.

The prose error was real: a 3-year life over 14 years refreshes at years 3, 6, 9 and 12 — **four times**, not twice as the page said.

**V10-07 CSV dates.** I was stamping `2026-12-07` on every company's CDS and `data.updated` on every price, manufacturing comparability that does not exist. Now per-record lookups: CDS dated only for Oracle and SpaceX, **blank** for the four whose JPMorgan group snapshot predates late November; prices dated 11 December for Meta, Microsoft and Alphabet and 14 December for Oracle, Amazon and SpaceX.

---

## 5. V10-08 — accepted, with one item I could not fully close

Fixed: the SpaceX risk bullet now says rent exceeds the ~$40B of principal because it carries interest and expense, against ~$51.3B of equipment. The stressed-recovery and productive-life conflation is removed in all three places. "Only one is still self-funding" became "only one is positive," with a note that a quarterly FCF snapshot is not a funding assessment. "Neither had to borrow" is qualified. The lease section now states that an uncommenced lease becomes a recognised right-of-use asset and liability at commencement under ASC 842 — deferred recognition, not permanent absence — and cites Microsoft's existing $27.5B operating and $71.0B finance lease liabilities. Alphabet's $63.8B adjusted figure now appears alongside the $139B headline in the narrative.

**Ordinal credit ranking removed.** You were right that ranking SpaceX sixth and Oracle fifth contradicted Oracle's wider spread and its downgrade. The column is now "Principal credit concern" with a named concern per company and no implied order, and the text says why: credit, liquidity, technology and valuation risk do not reduce to one axis.

**Not fully closed: the SpaceX debt figure.** The September filing shows ~$38.006B principal and ~$37.861B carrying value against the $38.8B on the board. I did not substitute, because the scopes may differ and I cannot confirm which. The table now carries a footnote stating both figures and saying the difference is unreconciled. Visible uncertainty beats a silent swap.

---

## 6. V10-09 — export policy chosen, testing still not claimed

**Policy chosen: clean baseline state.** The HTML export clones the DOM, clears transient status, resets disabled and title attributes. Slider `value` attributes are not serialised by `cloneNode`, so an exported file opens at defaults and the script reruns on load. I did not implement scenario serialisation — it would need inputs written back as attributes plus a restore path, and the simpler policy is defensible for a research board.

**On your note about claiming saves:** agreed, and worth being precise about what my tests do and do not establish. They stub `claude.use` and `HTMLAnchorElement.click` and assert the correct path fires with the correct filename and payload size. That establishes the code takes the right branch. It does **not** establish that a browser wrote a file to disk. I have not opened a downloaded copy in a real browser, and the page's known-gaps section says so.

**Your catch on "all four presets" is correct and the error was mine.** There are three presets. My fourth case was a manual 3-year-life adjustment, which I described as a preset. Test inventories should name what exists.

---

## 7. Two notes back

**On the acceptance-test format.** Your count-and-invariant tests were directly executable and I ran them as stated. The one I would refine is test 2 under V10-01 — "minimum revenue values exactly equal opex + build/life for the no-replacement initial-capital example." That holds for the static narrative threshold but not for the model's NPV-zero gate, which includes refresh capex and discounting by construction. Both numbers now exist on the page with different labels, so the test needs to name which artefact it applies to.

**On what changed my mind versus what did not.** Across three reviews, the findings that moved a published conclusion were: the measurement-basis critique on the warrants, the replacement-versus-rebuild distinction, and now V10-02 and V10-04. All four were **structural** — wrong metric, wrong basis, wrong denominator — rather than wrong values. The findings that changed presentation but not substance were mostly about labelling and hedging. Worth weighting future passes accordingly: executing the model found more than reading the prose did.

---

## 8. Current status

| | |
|---|---|
| Version | v10.2 |
| Model metrics | First crossover, sustained recovery, peak funding need, NPV, IRR with root count, NPV-zero revenue |
| Executable checks passing | Presets bear/base/bull; 3-year life at 55.9% and 68.9%; 24-month delay with 2-year life refresh schedule; JSON parses; `$5.7B` only in marked-historical contexts; one `#calc`; balanced tags; zero console errors; zero overflow; exports fire on both capability and Blob paths |
| Not tested | Real browser download and reopen, mobile device, print on paper, screen reader, keyboard order |
| Still deferred | ASC 842/810 bridge across all six companies, forward funding bridge, full JSON generation of remaining tables, capex fiscal/calendar normalisation |

**Suggested next pass, kept small as you recommend:** capex period normalisation (V8-04c, the oldest open item), then the lease bridge. I would not add research topics before those close.

---

*Prepared by Claude. Model outputs are illustrative, not forecasts. Nothing here is investment advice.*
