# AI capex scoreboard

A single-file research board on who is financing the AI build-out, and whether the economics work.

Covers six companies — **Microsoft, Alphabet, Amazon, Meta, Oracle and SpaceX** — across capex, free cash flow, cash versus debt, off-balance-sheet structures, credit spreads, and the unit economics of a gigawatt of AI compute.

**[Open the board](https://btaira.github.io/ai-capex-scoreboard/)** · one `index.html`, no build step, no dependencies at runtime.

---

## What's in it

| Section | What it answers |
|---|---|
| What one gigawatt buys | Build cost, token output, and why revenue per GW ranges 8× |
| Gigawatt economics model | Interactive year-by-year DCF — NPV, IRR, payback, funding need |
| The scale | Capex, free cash flow and gigawatt capacity across all six |
| Data centers in orbit | Whether space deployment cuts the cost of a gigawatt, including running cost and satellite return |
| Can they afford it | Cash versus debt, and who is borrowing by choice |
| Five structures | How each company keeps obligations off its balance sheet |
| The credit market | CDS tiers, bond spread widening, and what actually repriced |
| Suppliers paying customers in stock | AMD, Marvell, Nvidia and Broadcom compared |
| Deep dives | Per-company analysis behind a toggle |
| Who will keep paying for the compute? | Anthropic, OpenAI and Meta as customers: who pays, which suppliers they share, when each contract can end, and a test of losing a big customer |

## The interactive model

Ten inputs — build cost, revenue, cash opex, chip life, facility life, refreshed share, revenue decline, utilisation, discount rate, commissioning delay — driving an unlevered pre-tax cash-flow model of one gigawatt.

It reports **first cash crossover, sustained recovery and peak funding need separately**, because refresh capex can push cumulative cash back below zero after the first crossover. Reporting only the first crossing was the most consequential error found during review.

**The central finding is conditional, and the model shows why.** At a three-year chip life the project is NPV **+$5.6B** if only servers refresh (55.9% of upfront capex) and NPV **−$4.1B** if networking refreshes with them (68.9%). Whether a short chip life is a drag on returns or a failure of them depends on that assumption.

### Conventions

Build spend at t=0; commissioning after the chosen delay; operating flows at year end; refreshes at commissioning + k × chip life; straight-line residual on the unexpired cohort at the horizon. Refreshed share is on an **upfront capex** basis (Epoch: servers $21.19B, network $4.93B of $37.88B), not the annualised-cost basis that gives 60%.

Refresh capex makes the cash flows non-conventional, so IRR can have several roots or none. The model scans for them and reports **"ambiguous"** rather than trusting a single bisection. **NPV at the stated hurdle is the primary criterion.**

### Customer exit test

The customer chapter reuses `model()` with one optional input, `exit: {share, from, recover}`. From year `from`, revenue falls by `share x (1 - recover)`. Operating cost and the refresh plan do not change. The opening model never sets it, so its results are the same as in v10.13.

At the Base dials, losing a 20% customer after year 3:

| Lost revenue replaced | NPV, 3-year GPUs | NPV, 5-year GPUs |
|---|---:|---:|
| 100% (customer stays) | +$5.59B | +$27.19B |
| 80% | +$3.15B | +$24.75B |
| 50% | -$0.51B | +$21.09B |
| 0% | -$6.61B | +$14.99B |

With 3-year GPUs, 54.2% has to be replaced to keep NPV at zero. Replacement is assumed to start at once.

### Excluded

Corporate income tax, financing structure and interest, lease-versus-own treatment, occupancy ramp, and intrayear funding peaks (annual steps only, so interpolated crossover dates are approximate).

---

## Data vintage

Figures are as of **20 December 2026**, except the SpaceX price, multiples and entry levels and the orbital section, which are as of **23 December 2026**, and the customer chapter, which was checked on **31 December 2026**. Oracle's cash, debt, leases and supplier loan come from its 10-Q for **30 November 2026**, and the reporting on that loan was checked on **1 January 2027**. None are live. The board carries an *Evidence and sources* table giving, per metric, the observation date, reporting period, source, and whether the value is **reported, filed, modelled, derived or estimated**.

Known weak points are stated on the board rather than omitted:

- Current gigawatt figures for Alphabet, Amazon and Microsoft are **derived** by subtraction from Wells Fargo's 2028 targets on an end-2025 base; Meta's and Oracle's are **estimates** from campus reporting. Only SpaceX's 1.7 GW is company-reported.
- In the orbital section, the 2027 and 2029 inputs are Deutsche Bank's as relayed in reporting; the 2032, stretch, satellite-return and chip-swap inputs are **assumptions**.
- The token-output row does not reconcile across sources and is flagged as the least reliable line in the chain.
- SpaceX's $38.8B debt figure differs from the ~$38.0B principal in its September filing; the scope difference is unreconciled and footnoted.
- Oracle's supplier loan of up to $15.7B is filed, but the lender is not named. Broadcom as the lender, and OpenAI's chips as the purpose, are The Information's reporting; Semafor had named Nvidia. Nothing had been drawn at 30 November 2026.
- In the customer chapter, exit terms for Meta and for OpenAI's cloud contracts are undisclosed in the sources reviewed. OpenAI's Cerebras contract is the exception. SpaceX's 10-Q does not name Customer B; the Anthropic identification is Bloomberg's reporting. The status of Oracle's other OpenAI sites and the ~$300B Oracle contract value are reported, not filed.
- Off-balance-sheet categories overlap and have not been reconciled to a clean non-overlapping total.

## Exports

**Print / PDF** (with a stylesheet that expands all company panels), plus **JSON**, **CSV**, an **agreements CSV** and **standalone HTML** (the page's pictures are embedded, so a saved copy is about 5 MB). Exports use the host download capability where available and fall back to a browser Blob, so a downloaded copy keeps working offline.

The CSV carries per-record observation dates, left **blank where the exact date is unknown** rather than stamped with the release date.

## Customer agreements

`customer_demand.agreements` in the embedded `board-data` holds one record per agreement or amendment: buyer, supplier, role, scope, amount and basis, dates, exit terms, delivery, disclosure date, status and source. The tabs, supplier picker, timeline and agreements CSV all read it, so edit the record and every view follows. When terms change, add a new record and set `superseded_by` on the old one. Amounts are never added together or to the capex totals.

A supplier's own debt or rent uses the same record with `obligation_of` set to its ticker, such as SpaceX's equipment lease and Oracle's supplier loan.

Next checks: SpaceX's notice windows in January and March 2027, and Oracle's 10-Q around March 2027 for loan draws.

## Versions

The version sits in the bar at the top of the page, the snapshot line and `board-data`. Minor (v11.0 to v11.1): data refresh or fix. Major (v11.x to v12.0): redesign, or a section added or removed. One commit per version, titled `v11.1: what changed`.

## Revision history

The board keeps its own revision log, including corrections. Three errors found during review changed a published conclusion:

- A payback model that **double-counted capital** by subtracting annualised cost of ownership from revenue *and* dividing build cost by the remainder
- Warrant figures that **added a historical grant-date basis to a remeasured liability**
- A refresh share taken from **annualised** cost and applied to **upfront** capex

**[`docs/`](docs/) holds the complete review exchange** — four reviews by ChatGPT (Astra) and three responses by Claude, in order, including the disputes. The fourth review executed the model in Node rather than reading the page, and found the error that reversed a conclusion.

---

## Not investment advice

This is exploratory research with disclosed limitations. It is not a validated investment tool and has not been certified for financial decision-making. Model outputs are illustrative, not forecasts. Verify every figure against primary sources before acting on it.
