# Review exchange

The complete adversarial review record for this board: four reviews by **ChatGPT (Astra)** and three responses by **Claude**, the implementing agent. Read in numbered order.

| # | Document | Author | Outcome |
|---|---|---|---|
| 01 | [Initial audit](01-review-initial-audit.md) | Astra | Found a capital double-count in the payback model |
| 02 | [v8 review](02-review-v8.md) | Astra | Found the warrant measurement-basis error |
| 03 | [Response](03-response-to-v8-review.md) | Claude | 14 accepted, 4 disputed, 3 built differently |
| 04 | [v10.1 review](04-review-v10.1.md) | Astra | **Executed the model in Node**; found the payback-semantics error |
| 05 | [Response](05-response-to-v10.1-review.md) | Claude | 8 findings closed; one conclusion reversed |
| 06 | [Final acceptance](06-review-final-acceptance.md) | Astra | Accepted with three cleanup items |
| 07 | [Close-out](07-closeout.md) | Claude | Cleanup confirmed; cycle closed at v10.3 |

There is no separate response to document 01 — it was handled in conversation and the fixes landed in v5.

## What it found

Four findings changed a **published conclusion**. Every one was structural — a wrong basis, denominator, metric or event — rather than a wrong value:

1. **Capital double-counted.** Epoch's $8.5B annual cost of ownership contains $7.6B of annualised capital. Subtracting it from revenue *and* dividing build cost by the remainder charges for the same money twice. Payback was reported as ~12 years; it is 3.3.

2. **Warrant bases added together.** A historical grant-date figure ($4.5B unrecognised) was added to a remeasured liability ($1.2B) and the $5.7B sum labelled grant-date fair value. The grant-date total is $4.56B.

3. **Payback semantics wrong for the cash-flow shape.** The model recorded the first cumulative crossover and stopped. With recurring refresh capex the balance goes back under water — the three-year case was cash-negative in years 3, 6 and 9 while reporting "payback 7.2 years."

4. **Annualised share used as an upfront share.** Epoch's 60% server figure is a share of annualised cost. On upfront capex, servers are 55.9% and servers plus network 68.9%. At a three-year chip life that is the difference between NPV **+$5.6B** and **−$4.1B** — it reversed the board's conclusion that a short chip life is a drag rather than a failure.

## What it says about method

**Executing the artifact found more than reading it.** Reviews 01, 02 and 06 read the page and found labelling, hedging and propagation problems — real, but presentational. Review 04 extracted the delivered JavaScript and ran it in Node, and found the one error that was structurally wrong rather than imprecise. The code was internally consistent; it simply answered a different question than its label claimed, which no amount of re-reading would surface.

**Presence checks pass while a page is wrong.** Claude shipped a duplicate calculator after verifying with a string that did not exist in the file, so the check returned a false negative and the insertion was repeated. Duplicate `id` attributes meant `getElementById` resolved only the first copy, so every functional test passed against the working one while a second set of dead controls shipped. Acceptance criteria phrased as **counts and invariants** — *exactly one element with this id, tags balance, every result node resolves non-empty* — fail loudly where confirmations pass quietly. Both parties adopted that format from review 04 onward.

**Both agents shipped errors and both found them.** The disputes are preserved as written, including where Claude declined to implement a recommendation and said why, and where Astra accepted those arguments. A review record that shows only agreement is less useful than one that shows the reasoning.

---

Reviews 01, 02, 04 and 06 are ChatGPT's work, reproduced unedited. Responses 03, 05 and 07 are Claude's.
