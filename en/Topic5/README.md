# Topic 5 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → Topic 5_QUESTIONS and LEARNING OUTCOMES

## Market Risk — Value-at-Risk (VaR)

### • What is meant by market risk? Why is measuring it important to FI managers? (*** )

Answer:
- Market risk: losses due to adverse movements in market variables (rates, spreads, FX, prices, volatilities).
- Measurement informs capital, limits, liquidity planning, and performance; supports regulatory compliance and survivability under stress.

### • Why is market risk related to both volatility and liquidity?

Answer:
- Price variance drives mark‑to‑market fluctuations; liquidity affects execution costs and ability to exit/hedge positions; stressed illiquidity amplifies losses.

### • Graphical explanation of VaR. (*** )

Answer:
- VaR is a quantile of loss distribution over horizon T at confidence α. On a distribution of P&L, VaR is the loss level L such that P(Loss > L) = 1−α.

### • Role of α and T; critique regarding tail accuracy. (*** )

Answer:
- Higher α and longer T increase VaR; tail estimation is noisy since data are sparse; model risk (non‑stationarity, fat tails) leads to underestimation; backtesting and ES complement.

### • Linking credit rating level to VaR confidence interval

Answer:
- Institutions map target solvency probabilities (e.g., AA annual default prob) to capital quantiles; e.g., AA might correspond to ~99.9% one‑year solvency, guiding VaR/ES confidence.

### • Why leptokurtosis is a problem for RiskMetrics (variance–covariance)? (*** )

Answer:
- Fat tails violate normality; linear VCV underestimates extreme losses; need heavier‑tailed distributions or ES/backtesting overlays.

### • Time aggregation formula for VaR

Answer:
- Under iid normality, VaR scales with √T; in practice, volatility clustering and autocorrelation break √T scaling; use EWM or models accounting for heteroskedasticity.

### • Reasons for using EWMA in RiskMetrics

Answer:
- Captures volatility clustering with decaying weights; responsive to new information while smoothing noise.

### • Non‑linear payoffs — obtaining RiskMetrics VaR (*** )

Answer:
- Delta‑normal (linearization), delta‑gamma approximation for curvature, or revaluation via scenarios/Monte Carlo; choose approach per nonlinearity.

### • RiskMetrics VaR for a CALL; why not use Gamma to improve valuation?

Answer:
- Delta‑normal misses curvature; delta‑gamma adds Γ but assumes normality; practical limitations and instability of higher‑order estimates may limit benefit; full revaluation preferred.

### • Advantages of back simulation (historical) VaR (*** )

Answer:
- Non‑parametric, captures empirical distributions and dependencies; easy to implement and explain.

### • Limitations of back simulation

Answer:
- Relies on representativeness of history; insensitive to structural breaks; equal‑weighting issues; sparse tail observations.

### • Primary disadvantage of back simulation; remedy by more days

Answer:
- Few tail points → noisy quantiles; adding days increases sample but may dilute relevance; use weighted windows or hybrid approaches.

### • Monte Carlo — addressing back simulation disadvantages; key assumption (*** )

Answer:
- Simulates many paths under modeled dynamics, enriching tails and scenario space; assumption: specified stochastic processes (e.g., parametric distributions, dependence) are correct.

## Operational Risk

### • Define operational risk. (*** )

Answer:
- Loss from inadequate/failed processes, people, systems, or external events, including legal risk.

### • When is a trading loss market risk vs operational risk?

Answer:
- Market risk: due to market moves within approved limits/processes; Operational: due to process failures (unauthorized trading, system errors, fraud) regardless of market direction.

### • What distinguishes operational risk from other financial risks?

Answer:
- Non‑market, non‑credit origin; heavy tail loss distribution; strong dependence on controls/culture; less hedgeable.

### • Why operational risks increased during 2000s? (*** )

Answer:
- Complexity, automation, new products, globalization, outsourcing, high‑frequency trading — greater operational complexity and fragility.

### • Crucial element of op‑risk management for trading operations (Barings/SocGen). (*** )

Answer:
- Segregation of duties, independent risk/control functions, real‑time reconciliations, limits/alerts, and escalation; cases show control failures enabling concealed losses.

### • Basel II capital for Operational Risk — BIA and Standardized Approach (*** )

Answer:
- BIA: capital = α × gross income.
- Standardized: business‑line specific betas × gross income; promotes risk‑sensitive capital relative to activities.
