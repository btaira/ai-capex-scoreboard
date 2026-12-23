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

## The interactive model

Ten inputs — build cost, revenue, cash opex, chip life, facility life, refreshed share, revenue decline, utilisation, discount rate, commissioning delay — driving an unlevered pre-tax cash-flow model of one gigawatt.

It reports **first cash crossover, sustained recovery and peak funding need separately**, because refresh capex can push cumulative cash back below zero after the first crossover. Reporting only the first crossing was the most consequential error found during review.

**The central finding is conditional, and the model shows why.** At a three-year chip life the project is NPV **+$5.6B** if only servers refresh (55.9% of upfront capex) and NPV **−$4.1B** if networking refreshes with them (68.9%). Whether a short chip life is a drag on returns or a failure of them depends on that assumption.

### Conventions

Build spend at t=0; commissioning after the chosen delay; operating flows at year end; refreshes at commissioning + k × chip life; straight-line residual on the unexpired cohort at the horizon. Refreshed share is on an **upfront capex** basis (Epoch: servers $21.19B, network $4.93B of $37.88B), not the annualised-cost basis that gives 60%.

Refresh capex makes the cash flows non-conventional, so IRR can have several roots or none. The model scans for them and reports **"ambiguous"** rather than trusting a single bisection. **NPV at the stated hurdle is the primary criterion.**

### Excluded

Corporate income tax, financing structure and interest, lease-versus-own treatment, occupancy ramp, and intrayear funding peaks (annual steps only, so interpolated crossover dates are approximate).

---

## Data vintage

Figures are as of **20 December 2026**, except the SpaceX price, multiples and entry levels and the orbital section, which are as of **23 December 2026**. None are live. The board carries an *Evidence and sources* table giving, per metric, the observation date, reporting period, source, and whether the value is **reported, filed, modelled, derived or estimated**.

Known weak points are stated on the board rather than omitted:

- Current gigawatt figures for Alphabet, Amazon and Microsoft are **derived** by subtraction from Wells Fargo's 2028 targets on an end-2025 base; Meta's and Oracle's are **estimates** from campus reporting. Only SpaceX's 1.7 GW is company-reported.
- In the orbital section, the 2027 and 2029 inputs are Deutsche Bank's as relayed in reporting; the 2032, stretch, satellite-return and chip-swap inputs are **assumptions**.
- The token-output row does not reconcile across sources and is flagged as the least reliable line in the chain.
- SpaceX's $38.8B debt figure differs from the ~$38.0B principal in its September filing; the scope difference is unreconciled and footnoted.
- Off-balance-sheet categories overlap and have not been reconciled to a clean non-overlapping total.

## Exports

**Print / PDF** (with a stylesheet that expands all company panels), plus **JSON**, **CSV** and **standalone HTML**. Exports use the host download capability where available and fall back to a browser Blob, so a downloaded copy keeps working offline.

The CSV carries per-record observation dates, left **blank where the exact date is unknown** rather than stamped with the release date.

## Revision history

The board keeps its own revision log, including corrections. Three errors found during review changed a published conclusion:

- A payback model that **double-counted capital** by subtracting annualised cost of ownership from revenue *and* dividing build cost by the remainder
- Warrant figures that **added a historical grant-date basis to a remeasured liability**
- A refresh share taken from **annualised** cost and applied to **upfront** capex

**[`docs/`](docs/) holds the complete review exchange** — four reviews by ChatGPT (Astra) and three responses by Claude, in order, including the disputes. The fourth review executed the model in Node rather than reading the page, and found the error that reversed a conclusion.

---

## Not investment advice

This is exploratory research with disclosed limitations. It is not a validated investment tool and has not been certified for financial decision-making. Model outputs are illustrative, not forecasts. Verify every figure against primary sources before acting on it.
