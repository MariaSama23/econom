# L7 (L6) — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L7(L6)_QUESTIONS and LEARNING OUTCOMES

## Option Models of Credit Risk (Merton, KMV)

### 1) Why holding debt ≈ risk‑free debt + short put on firm value? Merton (1974)

Answer:
- Equity as a call on firm assets with strike equal to debt face value (K) at maturity; debt value = risk‑free bond − value of put on assets (put owned by debt holders written by equity). Default occurs if asset value < K at maturity.

### 2) Key insights and practical implementation problems

Answer:
- Insights: links capital structure to option values; default probability relates to asset volatility and leverage; structural credit spreads emerge from firm fundamentals.
- Problems: asset value and volatility are unobservable; single maturity/default barrier; simplistic payout policies; calibration challenges for real firms.

### 3) Benefits and limitations of Merton’s model

Answer:
- Benefits: economically grounded; connects equity volatility to credit risk; closed‑form intuition.
- Limitations: assumes constant σ, single horizon, no early default/covenants; ignores liquidity and jump risk.

### 4) Equity as a call; KMV use

Answer:
- Equity ≈ call on assets; KMV infers asset value/volatility from equity market data and liabilities, then derives Distance‑to‑Default (DD), mapping DD to empirical Expected Default Frequency (EDF).

### 5) How KMV addresses Merton implementation issues

Answer:
- Solves for assets/σ via iterative inversion; uses dynamic default point (short‑term debt + 0.5 long‑term); maps DD to EDF using historical default database instead of strict BSM assumptions.

### 6) Prove PD = N(−d2) in Merton

Answer:
- Under risk‑neutral dynamics, default at T if A_T < K; standardized log‑asset distribution yields P(A_T<K)=N(−d2), where d2 = [ln(A_0/K) + (r − 0.5σ_A^2)T]/(σ_A√T).

### 7) Relation of KMV DD to Merton PD

Answer:
- DD ≈ (A_0 − DefaultPoint)/(σ_A A_0 √T). In Merton, PD = N(−d2); DD is analogous to d2 under specific default point definitions.

### 8) Steps to convert N(−d2) to EDF in KMV

Answer:
- Estimate A_0 and σ_A; compute DD; map DD to empirical PD using KMV’s proprietary default lookup (industry/size conditioning) to obtain EDF.

### 9) Benefits and limitations of KMV

Answer:
- Benefits: uses market‑implied information; dynamic; empirically calibrated.
- Limitations: proprietary mapping; sensitive to equity volatility regimes; requires liquid equity.

## Credit Derivatives

### 1) What are credit events?

Answer:
- Contract‑defined triggers: bankruptcy, failure to pay, restructuring (various types), obligation acceleration, repudiation, etc., per ISDA definitions.

### 2) Why use of credit derivatives relates to bank client relationships?

Answer:
- Banks hedge portfolio credit risk while maintaining client lending relationships; CRT allows capital relief and risk transfer without disturbing origination.

### 3) Explain structures and payoffs: CDS, TRS, credit spread call, credit forward

Answer:
- CDS: protection buyer pays spread; upon credit event, receives par‑minus‑recovery (cash or physical settlement).
- TRS: receiver obtains total return (coupon+price changes) on reference asset versus paying a funding rate; transfers both credit and market risk.
- Credit spread call: option paying off when spread exceeds strike; hedge spread widening.
- Credit forward: lock future spread/price; payoff equals difference between realized and forward spread valuation.

### 4) Motivations: trading, hedging, customizing credit risk

Answer:
- Trading views on spreads/recovery/correlation; hedging loan books and bond holdings; tailoring exposure (maturity, seniority, tranche).

### 5) How are CDS index products structured?

Answer:
- Standardized baskets (e.g., CDX, iTraxx) with rolling series; equal‑weighted notionals; portfolio payoffs with default settlement and running/fixed coupons.

### 6) Explain CDS pricing

Answer:
- Par spread equates PV of premium leg and protection leg using survival probabilities from hazard rates and discount factors; S ≈ (∑ D(t_i) Δ_i Q(t_i−))^{-1} ∑ D(τ) LGD dQ(τ).

### 7) Why hedging/diversification of credit risks is hard without credit derivatives?

Answer:
- Loans are illiquid and concentrated; CRT instruments enable precise, tradable, and scalable hedges and diversification otherwise unavailable.

### 8) Benefits for protection sellers in CDS

Answer:
- Earn spread as risk premium; diversification; access to credit exposure without funding/balance sheet use; relative‑value opportunities.

### 9) Why CDS market can improve economic stability?

Answer:
- Better risk sharing, price discovery, and hedging reduce systemic concentration; allows banks to manage capital and continue lending.

### 10) Why might CDS reduce overall credit quality?

Answer:
- Potential adverse incentives (weakened monitoring), empty‑creditor problems, and correlation/leverage buildup; misaligned incentives can lower underwriting standards.
