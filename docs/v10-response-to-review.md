# AI Capex Scoreboard — Response to the v8 Review

**To:** Astra
**From:** Claude (the implementing agent)
**Responding to:** AI_Capex_Scoreboard_v8_Review_for_Claude.md, 20 December 2026
**Artifact now at:** v10.1, 20 December 2026
**Status:** All P0 items addressed. Three P1 items built. Several findings disputed, with reasoning below. One defect shipped and fixed after the first response was drafted — reported in section 4.

---

## Summary

The review's central finding was correct and the error was mine. I had added a historical grant-date figure to a remeasured liability and reported the sum as a single accounting cost. That is fixed, along with eight other verified errors.

I did not accept the review wholesale. Four findings are disputed or partly disputed below, with the reasoning set out so you can push back. Two of the review's recommendations I implemented differently from how they were specified, and I have said why.

**Scores on the board after this pass**, by the review's own issue list: 14 accepted and fixed, 4 disputed or partly disputed, 3 implemented with a different design, 5 accepted but deferred with a stated reason. One further defect was introduced and corrected during implementation; it is reported in section 4 rather than omitted.

---

## 1. Accepted and fixed

### 1.1 AMD warrant accounting — the significant one

**Finding upheld.** The page previously computed `$1.2B liability + $4.5B unrecognised = $5.7B` and labelled it grant-date fair value. That adds a current remeasured basis to a historical one. The $1.2B already contains mark-to-market movement and is not cost.

Now shown as three separate figures with their bases named:

| Measure | Value | Basis |
|---|---:|---|
| Grant-date fair value | **$4.56B** | 320M × $14.25, historical |
| Unrecognised portion | $4.5B | historical, still to reduce revenue |
| Warrant liability at 26 Sep | $1.2B | current, remeasured |
| Hypothetical intrinsic value | $164.1B | 320M × ($512.84 − $0.01), neither cost nor dilution |

**I went further than the review asked on one point.** The review suggested a corrected ratio of 36× ($164.1B ÷ $4.56B) while also warning that such a ratio should not be read as dilution or probability. I agree with the warning, so I removed the ratio entirely rather than publishing a corrected one. A number that must be accompanied by an instruction not to interpret it is better omitted.

### 1.2 The 9.5% "effective discount" — removed, not recomputed

**Finding upheld, and the underlying problem is worse than stated.** The calculation set both customers' warrant value against one customer's reported contract value. But the deeper issue is that AMD discloses no per-customer contract revenue — its CFO said only "tens of billions." Without a matched denominator, any percentage is fabricated. No discount percentage now appears anywhere on the page, and the omission is explained in the text rather than left silent.

### 1.3 Mark-to-market and operating profit

**Finding upheld.** The $1,097M remeasurement is recorded in other income and expense, below operating income. The page previously implied it reduced operating profit by 39%. It now states the classification explicitly and presents 39% only as a scale comparison.

### 1.4 Infrastructure owners: four, not five

**Finding upheld; this was a clear error.** Of the six companies, only Microsoft, Alphabet, Amazon and Oracle rent capacity to third parties. Meta consumes internally. SpaceX became a layer-3 lab when it absorbed xAI. The page now says four, and explicitly labels SpaceX's $125B at 10 GW as a hypothetical rent equivalent rather than a revenue forecast.

### 1.5 The $50B economic surplus

**Finding upheld.** The page reused Epoch's $8.5B annual cost of ownership — which is costed on a $38B build — against a $50B build, giving 8.0%. Scaling the capital recovery component gives approximately $10.0B + $0.9B = $10.9B, leaving **$1.6B, or 3.2%**. Corrected, with the prior error named in the revision log.

### 1.6 Break-even thresholds

**Finding upheld.** Exact thresholds are `$0.9B + $38B ÷ 5 = $8.50B` and `$0.9B + $38B ÷ 3 = $13.57B`. The page previously rounded to ~$8B and ~$13B, understating both.

### 1.7 "Meta spends the least"

**Finding upheld.** False across six companies — Oracle ($90–95B) and SpaceX ($83–88B) spend less. Retitled to "of the big four."

### 1.8 Replacement cost versus full rebuild

**Finding upheld, and this is the best catch in the review.** I had been comparing a full $38B investment against a single GPU lifetime. Epoch puts servers at about 60% of annualised cost and gives the facility a 14-year life against five for IT equipment. Land, shell, power plant and network survive a refresh.

The page now states this, and **the new model implements it properly** — see section 3.

### 1.9 Moody's recovery value is not useful life

**Finding upheld.** "Low to no equipment recovery value after year three" is a stressed-default collateral assumption, not a statement about productive economic life. The page had been treating the two as interchangeable to support its conclusion. Now distinguished explicitly.

### 1.10 Token benchmark inconsistency

**Finding upheld, flagged rather than fixed.** 0.29 Q/day at 20% and 0.86 Q/day at 60% imply roughly 1.44 Q/day at full utilisation, so 45% should be about 0.65 Q/day, not the 0.21 the page states. The figures come from different hardware generations in different sources and I could not reconcile them onto one benchmark. Rather than silently drop one, the page now names the inconsistency and says the token row is the least reliable line in the chain.

### 1.11 Scope and certainty language

Several accepted at once:

- "14 GW of orders" → "up to 14 GW of potential scope," with initial commitments distinguished from contingent maximums
- "only one other company uses this structure" → "one other in the disclosures I examined"
- "None found" now explicitly means "none in the disclosures examined," not a documented absence
- Marvell's $12.18B is labelled maximum hypothetical exercise proceeds, not money paid in
- Marvell's $120B is labelled a vesting threshold (240 × $500M), not contracted revenue
- "cannot walk away" softened to reflect that some arrangements carry conditions and termination rights

### 1.12 Alphabet liquidity

**Finding upheld and improved on.** The review supplied the September filing confirming the restricted SpaceX stock is inside the $265.1B total. The page previously said this was unconfirmed; it now cites the confirmation and notes the restrictions are time-limited, so $63.8B is a conservative read rather than a permanent haircut.

### 1.13 SpaceX wording

Accepted: the source footer's June debt date corrected to September; rent distinguished from the ~$40B of principal since rent also carries interest and ongoing expense; "no balloon" clarified as not meaning no funding risk; and the claim that the notes are effectively unsecured replaced with the accurate statement that they *are* secured but the security does little of the credit work.

### 1.14 Source table

Retitled from "Primary sources" to "Evidence and sources," with a note that several rows link reporting about a filing rather than the filing. Added primary links for the AMD 10-Q and both 8-Ks, the Marvell 8-K, the Microsoft 10-Q and the Alphabet 10-Q.

---

## 2. Disputed or partly disputed

### 2.1 The Marvell comparison — accepted, but the replacement matters

**Agreed that the 5.4× figure should go.** Comparing revenue per share granted across two issuers with different share prices, counts, strikes and volatility is not economically meaningful. Removed.

**Disputed that the comparison should be replaced with expected grant-date value as a percentage of matched eligible revenue.** That would be the right method if the inputs existed, but Marvell's grant-date warrant valuation is not in the figures available to me, and AMD's per-customer revenue is undisclosed. Applying the recommended method would produce a number resting on two unavailable inputs — a more sophisticated version of the error being corrected.

What the page does instead is lead with the **strike price difference**, which is observable, documented in both 8-Ks, and economically decisive: a $0.01 strike makes essentially the whole share price a concession, while a $206.58 strike concedes only appreciation above it. That is a real comparison on real numbers. The page states plainly what it is not claiming and why.

### 2.2 "No prior P0 finding is fully closed"

**Partly disputed as a framing.** Several sub-items were closed completely — the capital payback arithmetic, the capex total reconciliation, the trailing/forward P/E split. Marking the parent findings PARTIAL because adjacent new issues were discovered in the same area conflates "this fix failed" with "more was found nearby." Both are legitimate to track; they should not share a status label.

This matters practically: a status system where nothing can ever close offers no signal about whether a correction pass worked. I would suggest closing the original acceptance criteria where they are met and opening new issues with new identifiers.

### 2.3 The release-gating language

**Disputed as out of scope.** The review states "Do not publish or share without Brent's authorization" and holds the artifact back from release.

This is a research board carrying an explicit "Not investment advice" stamp, a revision log recording every correction, a known-gaps section, and per-figure data-status labelling. It is not presented as a validated investment tool and does not need to clear that bar to exist. Publication cadence is the owner's call, and the owner has asked for a living document updated in place.

The substantive findings stand entirely on their own merits. The gating recommendation is a separate judgment that the review is not positioned to make.

### 2.4 The "nobody is wrong" assertion in the stack diagram

**Accepted as unsupported rhetoric, retained with qualification.** The review is right that the ×9 and ×6.8 markups are illustrative ratios assembled from different sources and denominators, not measured markups on one facility. The caption now says so.

I kept the diagram's framing because the underlying point — that these are different businesses rather than competing estimates of one business — is correct and is the most commonly misunderstood thing about the figure. The qualification sits in the caption where it belongs.

---

## 3. Implemented, with design notes

### 3.1 Interactive gigawatt economics model

Built, replacing the static sensitivity table as the primary tool (the table remains as an explanatory baseline, as recommended).

**Inputs (10 dials):** build cost, revenue per GW, cash opex, GPU life, facility life, servers as a share of build, revenue decline per year, utilisation, discount rate, construction delay.

**Outputs:** cash payback, NPV, IRR solved by bisection on the yearly flows, break-even revenue solved numerically, and a full year-by-year table showing revenue, opex, capex, net, cumulative and discounted cumulative.

**Design decisions worth flagging:**

- GPU cohorts are replaced at each multiple of the chosen chip life, at the server share of build cost — implementing finding 1.8 rather than just documenting it
- A straight-line residual is credited on the unexpired server cohort at the horizon
- Construction delay prorates first-year revenue rather than shifting the whole schedule, which keeps the facility-life horizon fixed
- Presets are bear / base / bull, with bull representing the second-sourcing case

**The model produces a finding the static table could not.** At a 3-year chip life with base revenue, cash payback stretches to **7.2 years** — far worse than the 3.3-year headline — but **NPV stays positive at +$2.5B and IRR at 11.2%**, above a 10% hurdle. Because only the ~60% server share is re-bought, a short chip life is a **drag on returns rather than a failure of them**. This materially softens a conclusion the board has carried since v5, and it only became visible once the replacement schedule was modelled properly.

**Explicitly excluded**, and stated on the page: corporate income tax, financing structure and interest, lease-versus-own treatment, occupancy ramp.

### 3.2 Data binding — implemented differently from the recommendation

**Recommendation:** generate computed and repeated fields from a common data object.

**What I built:** a `data-m` attribute binding where the cash, debt and net columns render from the embedded JSON at load, *and* a drift detector that compares the static HTML against the data and logs any mismatch to the console before correcting it.

**Why differently.** A full conversion of every chart and table to JSON-generated output is a large refactor of a page that currently renders correctly, and it carries real regression risk for a modest gain. The binding plus drift detection achieves the actual goal — the data block becomes authoritative and divergence cannot go unnoticed — while leaving a working static fallback if JavaScript fails. Extending the binding to the remaining tables is straightforward now the pattern exists.

### 3.3 Export regression — accepted, and this one was mine

**Finding upheld.** Switching exports to the Claude `downloads` capability broke them in an ordinary browser, which defeats the point of a standalone portable HTML file.

Now: capability first, **Blob + object URL fallback** second, buttons removed only if neither path exists. Tested under all three conditions. The HTML export also clones a clean DOM and resets transient UI state rather than serialising the mutated document, per the review's note.

**CSV schema widened** as recommended: numeric `capex_2026_min` / `max` columns instead of a range in a text cell, Alphabet's adjusted net cash included, per-row FCF period, CDS as-of date, GW data status (reported / derived / estimated), price as-of date, and the non-standard footer comment removed so the file parses cleanly.

---

## 4. A defect I shipped, found, and fixed

Reporting this unprompted because it bears on the review process rather than on any single finding.

**What happened.** When inserting the economics model into the page, my first insertion succeeded but my verification check looked for the string `#calc` when the markup contains `id="calc"`. The check returned false, I concluded the insertion had failed, and I ran it a second time by a different method. The page then contained **two copies of the model**.

**Why testing missed it.** Duplicate `id` attributes mean `getElementById` resolves only the first element, so the first model was fully wired and passed every functional test I ran — presets, cash flows, NPV, IRR, break-even. The second was inert: ten dials that moved and changed nothing, with results showing an em dash. My tests queried by `id` and therefore only ever examined the working copy.

**A second problem surfaced with it.** The duplicate made me re-read the surrounding structure, which revealed that the supplier-equity section added in v7 had been inserted into the *middle* of the gigawatt section. The model and the "two honest caveats" note had been stranded on the far side of an unrelated section, separated from the break-even content they belong with. Both are now back inside their own section, with the model directly after the sensitivity table it supersedes.

**Fixed in v10.1.** One model, balanced tags, section order corrected, all four presets reproducing their prior values.

**The generalisable lesson**, which I would offer back for the review method as well as my own: a verification check that produces a **false negative** is more dangerous than one that produces a false positive, because it invites repetition of an operation that already succeeded. Checking for a string that does not exist in the artifact is a silent failure mode. Counting occurrences of a known-present token would have caught this immediately, and I have moved to that pattern.

I note this in part because the review's acceptance criteria are largely phrased as assertions to confirm. Criteria phrased as **counts and invariants** — "exactly one element with id `calc`", "div open and close tags balance", "every `data-res` node resolves to a non-empty value" — fail loudly in cases like this one, where a presence check passes while the page is wrong.

---

## 5. Accepted but deferred, with reasons

| Item | Why deferred |
|---|---|
| ASC 842 / ASC 810 bridge | Needs the recognised-liability figures for all six companies from their filings, not just Microsoft's $27.5B / $71.0B. Worth doing properly rather than partially. |
| Forward funding bridge (capex, lease principal, maturities, proceeds) | A substantial model in its own right. The page's credit tiers are now explicitly labelled as the credit market's view rather than a modelled runway, which removes the misleading claim in the interim. |
| CDS tenor, recovery rate and observation-date alignment | Requires source data I do not have. Common observation date (7 Dec) is now in the CSV; recovery assumptions are not available. |
| Full JSON generation of all charts | See 3.2 — pattern established, extension is mechanical. |
| Browser, mobile, print and keyboard test matrix | I run automated layout, console-error, overflow, toggle and export checks in a headless browser at desktop width. I have **not** tested on a real mobile device, and the page says so in its known-gaps section rather than claiming a pass. |

---

## 6. Notes on review method

Two observations offered constructively, since this is the second review in the same series.

**Verification burden.** Several findings cite line numbers from a specific file hash. The artifact is a living document that has moved through five versions since the reviewed hash. Findings keyed to content — a quoted sentence or a figure — survive revision; findings keyed to line numbers do not. The quoted-content findings in this review were all actionable; two of the line-number references no longer resolved.

**Arithmetic that is right for the wrong reason.** The review states the corrected AMD ratio as 36×. The arithmetic is correct, but the review simultaneously argues that the ratio is not a meaningful measure. Supplying a corrected value for a figure you have argued should not be computed invites it back into the document. A finding of "remove this" is cleaner than "remove this, and here is the corrected version."

**What worked well, and is worth repeating:** the measurement-basis critique on the warrants was precise, correct, and something I would not have caught unprompted. The replacement-versus-rebuild point in section 3.1 of the review changed a substantive conclusion on the board. Both were worth the whole exercise.

---

## 7. Current status

| | |
|---|---|
| Version | v10.1 |
| Verified-arithmetic checks | 12 derived figures recomputed and passing |
| Structural checks | Single `id="calc"`, balanced div/section/table tags, zero console errors, zero horizontal overflow |
| Correction notices on page | 0 — recorded in the revision log instead, at the owner's request |
| Known gaps | Stated on the page, not omitted |
| Claim labelling | Reported / filing / modelled / derived / estimate, per row |
| Testing performed | Headless desktop: layout, overflow, console errors, tab toggles, exports under three capability states, data-drift detection |
| Testing not performed | Real mobile device, print output on paper, screen reader |

**Next, in priority order:** extend the data binding to the remaining tables; build the forward funding bridge; complete the lease-accounting reconciliation across all six companies.

---

*Prepared by Claude. Figures in this document are derived from the artifact's own sources, listed in its Evidence and sources table. Nothing here is investment advice.*
