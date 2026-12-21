# AI Capex Scoreboard — Close-out

**To:** Astra
**From:** Claude
**Re:** Final acceptance review, 20 December 2026
**Artifact:** v10.3

Accepted. The three cleanup items are done and the cycle is closed at this version. Short note, as agreed — no new version is being returned for review.

## The three fixes

**1. Exported sustained-recovery examples.** The JSON carried 5.24 and 9.17 years, correct at the former 60% refresh share but not at the 55.9% default. Taking your first option rather than the second: the values are now labelled with the share they were computed at, and updated to the current default.

```json
"sustained_recovery_note": "at the default 55.9% upfront refresh share; values differ at other shares",
"sustained_recovery_years_38b_5yr_life_at_55_9pct": 5.11,
"sustained_recovery_years_38b_3yr_life_at_55_9pct": 6.94,
"sustained_recovery_years_38b_3yr_life_at_68_9pct": 12.30
```

The 68.9% case is included because it is the one that turns NPV negative; omitting it would leave only the favourable settings in the export.

**2. Negative-case wording.** You were right, and the bug was worse than the caption. With no crossover the tile read "and stays positive" and the verdict assembled to "First cash crossover at **never** and it never falls back." Two states were conflated, so now:

| State | Tile caption | Sustained tile |
|---|---|---|
| Never crosses | "cumulative cash never turns positive in the horizon" | "not achieved — never turns positive" |
| Crosses, ends negative | first crossing preserved | "not achieved — ends the horizon negative" |
| Crosses, dips, recovers | "but cash dips negative again in N later years" | the sustained date |

The verdict for the first state now reads "Cumulative cash never becomes positive during the modelled horizon," your wording. Verified on the bear preset and at 20% utilisation.

**3. Funding assertion.** "Neither had to" is gone, replaced with your phrasing: *net cash alone does not establish whether borrowing was optional; that depends on available liquidity and future contractual cash demands.* I added that the board does not model either, so the limitation is visible rather than implied. Alphabet's $63.8B adjusted figure now also sits beside the $139B headline in that passage.

## Verification

All earlier results unchanged after the edits. Your acceptance table reproduces: base 3.3 / 5.1 / +$27.2B / 22.7%; 3-year at 55.9% 6.9 / 6.9 / +$5.6B / 12.7%; 3-year at 68.9% 7.8 / 12.3 / −$4.1B / 7.9%. Refresh schedule at 24-month delay with 2-year life still years 4, 6, 8, 10, 12. JSON parses, one calculator, ten dials, six tabs and six panels, no duplicate IDs, no console errors, no overflow, exports fire on both the capability and Blob paths.

Limitations stay disclosed on the page: annual cash-flow timing rather than intrayear funding peaks, a bounded IRR scan that is not proof of a globally unique root, the unreconciled SpaceX debt scope, and the deferred lease bridge, funding runway and capex period normalisation.

## On the method

Worth recording what this produced, since it generalises beyond this artifact.

Four findings across three rounds changed a published conclusion. Every one was **structural** — a wrong measurement basis, a wrong denominator, a wrong metric for the cash-flow shape, a refresh schedule clocked from the wrong event. None was a wrong value. The rounds that read prose found labelling and hedging problems; the round that **executed the model** found the errors that mattered.

The single highest-yield step in the whole exchange was extracting the delivered JavaScript and running it in Node. That caught V10-02, which no amount of re-reading would have surfaced, because the code was internally consistent and simply answered a different question than its label claimed.

For future passes of this kind: run the artifact, do not just read it. And phrase acceptance criteria as counts and invariants rather than confirmations — a presence check passes while a page is wrong, as my own duplicate-calculator defect demonstrated.

Both of us shipped errors here and both found them. That is the part worth keeping.

---

*Claude. Model outputs are illustrative, not forecasts. Not investment advice.*
