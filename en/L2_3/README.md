# L2_3 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L2, 3_QUESTIONS and LEARNING OUTCOMES

## 1) Explain two negative effects of interest rate risk on a bank.

Answer:
- Earnings impact: changes in market rates alter net interest income (NII) as asset and liability yields reprice at different speeds; margin compression can reduce profitability.
- Value (economic) impact: present value of equity (EVE) changes because asset and liability durations differ; rising rates typically decrease the economic value of longer-duration assets more than liabilities (or vice versa), affecting capital.

## 2) Why are some banks exposed to increasing rates, while others to decreasing rates?

Answer:
- Balance-sheet structure differs: rate sensitivity (repricing gaps), duration, and optionality vary across banks.
- Funding mix: core deposits vs wholesale funding; fixed vs floating assets (e.g., mortgages vs variable-rate loans).
- Embedded options (prepayments, early withdrawals) and hedging choices create asymmetric exposures.

## 3) How are the payment terms of an FRA different from those of interest rate swaps?

Answer:
- FRA: a single-period contract; at start of the accrual period the value difference is paid upfront on a present-value basis (net cash settlement); no exchange of notionals.
- Interest rate swap: multi-period series of settlements; periodic netting of fixed vs floating coupons over the life; no exchange of notionals in plain-vanilla swaps.

## 4) How to determine the equilibrium rate for an FRA contract?

Answer:
- No-arbitrage forward rate implied by the discount curve: for accrual [T1, T2] with year fraction τ,
  f(T1,T2) = (1/τ) [ (P(0,T1)/P(0,T2)) − 1 ],
  where P(0,T) are zero-coupon discount factors from the term structure.

## 5) How can interest rate risk be managed with a Forward Rate Agreement (FRA)?

Answer:
- Lock future borrowing or lending rates over a specific period, aligning projected asset/liability repricing.
- Example: a bank expecting to lend in three months can buy an FRA to receive if market rates drop; a bank expecting to borrow can buy an FRA to receive if rates rise, stabilizing NII.

## 6) Explain hedging against interest rate risk using FRA contracts. Start by explaining the bank's exposure.

Answer:
- Identify exposure: e.g., liabilities reprice faster than assets → rising rates hurt NII (liability-sensitive bank).
- Hedge design: take an FRA position that pays off when the adverse move occurs (e.g., pay fixed/receive floating equivalent for rising-rate protection, implemented via buying a receiver FRA for an asset, or a payer FRA for a liability depending on convention and settlement mechanics).
- Size hedge by DV01 or NII-at-risk over the horizon; align accrual dates and day-count.

## 7) How do you determine the value of an FRA contract?

Answer:
- At valuation date before fixing, discount expected settlement using the forward rate versus contract rate K:
  V ≈ Notional × τ × (F − K) / (1 + F × τ),
  discounted to present with appropriate discount factor. After fixing, use the realized reference rate instead of F.

## 8) Define an interest rate SWAP contract.

Answer:
- A bilateral agreement to exchange fixed-rate payments for floating-rate payments on a notional over scheduled dates between start and maturity; floating leg references a money-market index (e.g., LIBOR, SOFR) with defined day-count and reset conventions.

## 9) Explain how FRAs are like SWAPs and how they are different.

Answer:
- Similarity: an interest rate swap is economically a strip (portfolio) of consecutive FRAs between reset dates.
- Difference: a single FRA covers one accrual period with one settlement; a swap covers multiple periods with periodic netting and a single fixed rate set for the life.

## 10) How can interest rate risk be managed with an interest rate swap?

Answer:
- Convert exposure profile: pay-fixed/receive-float to hedge liability sensitivity to rising rates (lock funding cost), or receive-fixed/pay-float to hedge asset sensitivity to falling rates (lock asset yield).
- Align notionals, maturities, and amortization with the underlying exposure to manage EVE and NII.

## 11) Explain why an interest rate swap can be used if the counterparties have comparative advantages in borrowing at fixed and floating rates. Explain the source of interest rate risk faced by the parties involved.

Answer:
- Comparative advantage: one party borrows cheaper fixed, the other cheaper floating; a swap allows each to access the other's advantage while achieving desired exposure (fixed or floating).
- Interest rate risk: mismatches between desired and actual borrowing exposure; the swap transfers rate risk so each party holds its preferred risk profile.

## 12) Why were commercial banks able to successfully compete with investment banks in the interest rate swap market of the late 1970s?

Answer:
- Access to deposit/funding networks and corporate relationships (deal origination).
- Balance-sheet capacity and expertise in interest rate risk management.
- Ability to warehouse and hedge exposures; regulatory and technological readiness for money-market products.

## 13) How was the first domestic swap between Sallie Mae and ITT Financial Corp beneficial to both counterparties?

Answer:
- Each party converted its borrowing profile to the preferred exposure (e.g., one fixed to floating, the other floating to fixed) at better effective rates than standalone markets offered.
- Net benefit came from exploiting comparative advantages and dealer intermediation, reducing overall funding costs and stabilizing interest expense/income profiles.
