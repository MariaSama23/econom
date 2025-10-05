# L5 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L5_QUESTIONS and LEARNING OUTCOMES

## 1) Discrete-time binomial vs continuous-time Black–Scholes–Merton (BSM)

Answer:
- Binomial: discrete time/price steps; pricing by replication or risk‑neutral expectation on recombining tree; flexible for path features and early exercise.
- BSM: continuous time; lognormal diffusion with constant volatility; closed‑form formulas for European options; dynamic hedging foundation.

## 2) From binomial risk‑neutral to Black–Scholes

Answer:
- Let Δt→0 with properly scaled up/down moves (u= e^{σ√Δt}, d= e^{−σ√Δt}) and risk‑free factor R= e^{rΔt}; the binomial risk‑neutral expectation converges to the BSM PDE/solution; yields Black–Scholes formula.

## 3) Most critical variable in BSM

Answer:
- Volatility (σ): largest pricing sensitivity and main uncertainty; mis‑specification drives significant valuation and hedging errors.

## 4) Two terms on the RHS of BSM call formula — interpretation

Answer:
- C = S_0 N(d1) − K e^{−rT} N(d2)
  - S_0 N(d1): PV of expected share‑delivery under risk‑neutral measure (share component)
  - K e^{−rT} N(d2): PV of expected strike payment (bond component)

## 5) What is a delta‑hedged position?

Answer:
- A position where underlying quantity Δ offsets option’s first‑order price sensitivity (Δ_option); small moves in S leave portfolio approximately unchanged.

## 6) Algebra of delta hedging an underlying portfolio

Answer:
- Hold −Δ_option units of stock and invest residual in risk‑free asset so that dΠ ≈ (∂V/∂t + 0.5 σ^2 S^2 ∂^2V/∂S^2) dt (eliminate dS term). Rebalance as Δ changes.

## 7) Brief numerical example of delta hedging

Answer:
- Option Δ=0.6 on 1,000 options ⇒ hedge with short 600 shares; if S rises by $1, option value +$600; stock −$600 ≈ flat (ignoring Γ effects). Re‑hedge as Δ evolves.

## 8) Why true risk‑free delta hedging is difficult

Answer:
- Discrete re‑hedging, transaction costs, parameter/volatility uncertainty, jumps, and liquidity constraints create residual risk (Γ, Vanna, Vomma exposure).

## 9) Compare simple hedge with options vs delta hedge

Answer:
- Simple hedge: static options overlay (e.g., buy a put) — robust to model error but costs premium, retains basis risk.
- Delta hedge: dynamic replication — low upfront cost but operationally intensive; residual risks from higher‑order Greeks.

## 10) Why one spot position can be delta‑hedged with both calls and puts

Answer:
- Because Δ is a linear sensitivity; combinations of calls/puts (e.g., risk reversals) can achieve the same Δ exposure while shaping other Greeks and payoff asymmetry.

## 11) Link between delta hedging and option pricing; sensitivity N(d1)

Answer:
- No‑arbitrage pricing equates option to the cost of a continuously rebalanced Δ‑hedged portfolio; in BSM, call Δ = N(d1) — the risk‑neutral probability‑weighted sensitivity to S.

## 12) Delta values for ITM/ATM/OTM calls and puts

Answer:
- Call Δ: ITM ≈ 1, ATM ≈ 0.5, OTM → 0. Put Δ: ITM ≈ −1, ATM ≈ −0.5, OTM → 0.

## 13) Greeks for calls — definitions

Answer:
- Delta (Δ): ∂V/∂S — price sensitivity to underlying
- Gamma (Γ): ∂^2V/∂S^2 — curvature; hedging cost driver
- Rho (ρ): ∂V/∂r — sensitivity to interest rates
- Vega (ν): ∂V/∂σ — sensitivity to volatility
- Theta (θ): ∂V/∂t — time decay

## 14) How to make a portfolio Gamma‑neutral

Answer:
- Add instruments with opposite Γ (often options) to set net Γ ≈ 0; then maintain Δ‑neutrality via rebalancing.

## 15) How to make a portfolio Vega‑neutral

Answer:
- Combine options with offsetting ν (e.g., different maturities/strikes) so aggregate ν ≈ 0; maintain Δ/Γ targets simultaneously if needed.

## 16) How to make a portfolio Vega‑ and Gamma‑neutral

Answer:
- Use at least two option instruments (degrees of freedom) to solve linear system for both Γ and ν neutrality; then Δ‑hedge with underlying.

## 17) Compare positive vs negative Gamma positions

Answer:
- Positive Γ (long options): benefit from volatility and convexity; negative θ.
- Negative Γ (short options): pay for volatility (bleed on moves); positive θ; require active risk management.
