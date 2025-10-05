# L8 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L8_QUESTIONS and LEARNING OUTCOMES

## Credit Ratings

### • Define a credit rating.

Answer:
- An ordinal assessment of relative creditworthiness of an obligor or a specific debt issue, reflecting expected default risk and loss severity over a defined horizon and under an agency’s methodology.

### • Why are ratings so common as a method of assessing credit risk?

Answer:
- Standardized, widely recognized, comparable across issuers; reduce information and monitoring costs; embedded in regulation, mandates, and investment guidelines.

### • Issuer vs issue ratings. Which type is used by agencies and which by banks?

Answer:
- Issuer rating: overall senior unsecured default risk of the entity; Issue rating: instrument‑level risk (seniority, security, subordination, covenants).
- Agencies publish both; banks often rely on issue ratings for securities and internal borrower ratings for lending.

### • “Through the cycle” vs “point in time”. Which one is used by banks?

Answer:
- TTC: smooths cyclicality; less reactive to short‑term changes; PIT: sensitive to current conditions.
- Banks’ internal ratings often closer to PIT for risk management and capital; agencies lean TTC.

### • Why is it more expensive to assign an external rating than an internal rating?

Answer:
- External process involves extensive disclosure, due diligence, surveillance, and fees; internal uses proprietary data/models without public issuance requirements.

### • Main features of internal and external ratings (scope, types, information, users)

Answer:
- Internal: scope = bank’s portfolios; types = borrower/transaction grades; info = financials, behavior, collateral, soft data; users = risk, pricing, capital.
- External: scope = public/large private issuers; types = issuer/issue, outlook, watch; info = public filings + confidential info to agency; users = investors, regulators.

### • Three main categories of internal ratings (Basel MTF)

Answer:
- Borrower (obligor) rating; Facility (loss severity) rating; Combined risk grade for capital/limits.

## Credit Risk Models

### 1) How does CreditMetrics measure credit risk?

Answer:
- Portfolio model of credit migration and default over horizon; revalues positions under rating transition matrix and spread curves; computes loss distribution and VaR/ES.

### 2) Why forward zero curves are used in bond valuation?

Answer:
- To discount each cash flow at its appropriate maturity‑specific rate; forward curves reflect term structure needed for scenario valuation.

### 3) Compare CreditMetrics with other credit risk models.

Answer:
- Structural (Merton/KMV): default from asset dynamics; good for public firms.
- Reduced‑form (intensity): default as Poisson with hazard rates; linked to market spreads.
- CreditMetrics: ratings‑based migration; suitable for broad portfolios and non‑market names.

### 4) Define default, exposure, recovery, migration risk.

Answer:
- Default risk: chance of failure to meet obligations.
- Exposure risk: uncertainty in exposure at default (EAD).
- Recovery risk: uncertainty in loss given default (LGD).
- Migration risk: credit quality changes short of default impacting value.

### 5) Ultimate vs market recovery; which used in CDS default payment?

Answer:
- Ultimate: eventual realized recovery after workout; Market: market‑implied recovery around default.
- CDS uses market recovery via auction (post‑default price) for cash settlement.

### 6) Determinants of recovery rates (at least three)

Answer:
- Seniority/collateral, industry cycle and macro conditions, leverage and asset tangibility, legal regime and restructuring terms.

### 7) Motivation for using credit risk models; ratings vs scoring

Answer:
- Capital allocation, pricing, limits, stress tests; ratings (expert/rules‑based) vs scoring (statistical models) differ in methodology and outputs.

### 8) Differences in methodologies and final products of ratings vs credit risk models

Answer:
- Ratings: ordinal grades, qualitative overlays; Models: probabilistic PD/LGD/EAD and portfolio loss metrics; models enable aggregation and risk decomposition.

### 9) Compare credit scoring models: linear probability, logit, discriminant

Answer:
- Linear probability: simplicity, but heteroskedasticity and out‑of‑range probabilities.
- Logit: maps to (0,1), robust for PD modeling.
- Discriminant: class separation via linear/quadratic boundaries; assumptions on covariance.

### 10) Altman’s Z‑score coefficients — which ratio appears most important?

Answer:
- The largest absolute coefficient indicates strongest contribution (typically profitability/retained earnings and leverage terms), but interpretation depends on scaling; model calibrated to historical default separation.

### 11) Type I and II errors of a credit scoring model; cost comparison for a bank

Answer:
- Type I (false negative): approve bad borrower (default later) — typically higher cost.
- Type II (false positive): reject good borrower — opportunity cost; banks tune thresholds to minimize expected loss subject to business goals.
