# L4 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L4_QUESTIONS and LEARNING OUTCOMES

## 1) Interest rate swaps and currency swaps — similarities and differences

Answer:
- Similarities:
  - Both are OTC (or cleared) agreements to exchange cash flows on a notional schedule.
  - Used to transform interest rate and/or currency exposure, reduce funding costs, and hedge risks.
  - No exchange of notionals in plain-vanilla IR swaps; currency swaps typically exchange notionals.
- Differences:
  - Legs: IR swap exchanges fixed vs floating in the same currency; currency swap exchanges cash flows in two currencies (often fixed–fixed, fixed–float, or float–float) and notionals at start and maturity.
  - FX exposure: currency swaps embed FX risk via principal exchanges; IR swaps do not.
  - Pricing inputs: IR swap relies on one currency curve(s); currency swap uses two currency curves and cross-currency basis.
- Payoff sketches:
  - IR swap NPV ≈ PV(floating leg) − PV(fixed leg) for a receiver; opposite for payer.
  - Currency swap NPV is the sum of discounted cash flows in each currency converted via FX forwards/spot, plus principal exchanges.

## 2) Logic behind pricing interest rate swaps; example

Answer:
- Par swap rate sets the fixed leg PV equal to floating leg PV at inception (NPV ≈ 0).
- With discount factors P(0,T_i) and accrual fractions τ_i, par fixed rate S satisfies:
  S = (1 − P(0,T_n)) / (∑_{i=1..n} τ_i P(0,T_i)) under single-curve assumption.
- Example (annual, τ=1): discount factors P=[0.97, 0.93, 0.89]; then S ≈ (1 − 0.89)/(0.97+0.93+0.89) ≈ 0.11/2.79 ≈ 3.95%.
- In multi-curve (OIS discounting), discount with OIS curve and project floating with forward curve; solve S where PV_fixed=PV_float.

## 3) How currency swaps help banks use comparative advantage in borrowing across currencies

Answer:
- A bank with cheaper credit in currency A borrows in A and enters a currency swap to obtain funding in currency B at favorable effective cost.
- The counterparty with cheaper access in currency B does the opposite.
- Swap exchanges principals and interest streams, allowing both to exploit their local market advantages while achieving desired currency exposure.

## 4) Options — characteristics and payoff structures; compare long/short CALL and PUT

Answer:
- Call: right to buy at strike K by/on expiry; payoff max(S_T − K, 0). Put: right to sell; payoff max(K − S_T, 0).
- Long positions: limited loss (premium), upside for calls; downside protection for puts.
- Short positions: receive premium, bear convex loss profiles (short call unlimited upside risk; short put large downside if price falls).
- Payoff diagrams show piecewise linear kinks at K; long calls slope +1 above K; long puts slope −1 below K.

## 5) Why do higher interest rates lead to higher call option prices?

Answer:
- Higher rates reduce the PV of strike payment, raising call value (cost-of-carry). For non-dividend equities: ∂C/∂r > 0 in Black–Scholes (C increases with r), while puts decrease with r (put–call parity).

## 6) Role of no-arbitrage in derivatives pricing

Answer:
- Enforces internal consistency (law of one price) across forwards, options, and underlying; defines replication strategies and bounds.
- Put–call parity and forward pricing emerge from no-arbitrage; model prices must be consistent with tradable hedges.

## 7) Three steps of the binomial model with algebraic exposition; numerical example

Answer:
- Setup: over Δt, stock S_0 moves to S_u = uS_0 or S_d = dS_0; risk-free factor R = 1 + rΔt.
- Step 1: compute option payoffs V_u, V_d at node up/down.
- Step 2: construct replicating portfolio with Δ shares and B in bond:
  Solve ΔS_u + B R = V_u and ΔS_d + B R = V_d ⇒
  Δ = (V_u − V_d)/(S_u − S_d), B = (S_u V_d − S_d V_u)/[(S_u − S_d) R].
- Step 3: price option as V_0 = Δ S_0 + B.
- Risk-neutral form: q = (R − d)/(u − d), V_0 = (1/R)[ q V_u + (1 − q) V_d ].
- Numerical example: S_0=100, u=1.1, d=0.9, K=100, r=5%, Δt=1 (R=1.05). Call payoffs: V_u=max(110−100,10)=10; V_d=max(90−100,0)=0. Then q=(1.05−0.9)/(1.1−0.9)=0.75. V_0=(1/1.05)[0.75×10+0.25×0]=7.1429≈6.79. (Or replication yields same.)

## 8) Why are the probabilities of up/down moves not included in the binomial pricing formula?

Answer:
- Under no-arbitrage, pricing uses risk-neutral probabilities derived from tradable returns, not real-world probabilities. Discounted expected payoff under risk-neutral measure equals price; risk premia embedded in q via R.

## 9) Limitations of the simple single-branch binomial and practical extension

Answer:
- Single-step oversimplifies dynamics, ignores path-dependence and volatility term structure; coarse hedging and large discretization error.
- Extend to multi-period (recombining) binomial/trinomial trees with small Δt; calibrate to volatility/term structure; allows early exercise valuation (American options) and more realistic processes.

## 10) Why is the risk-neutral approach used to determine market price for risk-averse investors?

Answer:
- In complete, arbitrage-free markets, any contingent claim can be replicated; therefore, its price equals the discounted risk-neutral expectation independent of investor preferences. Risk aversion affects optimal portfolios, not arbitrage-free prices.
