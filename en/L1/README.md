# L1 — Questions and Answers (English)

Source: `FI. QUESTIONS and LEARNING OUTCOMES.txt` → L1_QUESTIONS and LEARNING OUTCOMES

## 1) What is the role of financial intermediaries in an economy?

Answer:
Financial intermediaries channel funds from surplus units (savers) to deficit units (borrowers), reducing frictions so investment can occur. They:
- Pool savings and allocate capital to productive uses
- Perform maturity, liquidity, and risk transformation (qualitative asset transformation)
- Produce and process information, mitigating adverse selection and moral hazard
- Provide payment services and reduce transaction costs via scale and specialization
- Enhance risk-sharing and diversification across many savers and borrowers

## 2) What is special about banks?

Answer:
- Banks issue liquid, par-valued, information-insensitive liabilities (deposits) on demand
- Provide liquidity insurance while holding illiquid assets (loans)
- Serve as delegated monitors with ongoing borrower relationships
- Are central to payment systems and monetary transmission
- Are tightly regulated due to maturity transformation and run risk

## 3) How do lenders’ and borrowers’ requirements differ? How can financial intermediaries bridge the gap between them?

Answer:
- Savers prefer safety, liquidity, and short horizons; borrowers need long-term, illiquid, risky funding
- Intermediaries bridge via: maturity transformation (short deposits → long loans), liquidity provision, diversification and credit screening, covenanting and monitoring, and standardization of contracts

## 4) Explain Risk Measurement goals.

Answer:
- Quantify exposures to different risks (market, credit, liquidity, operational)
- Estimate potential losses (e.g., VaR, Expected Shortfall) at chosen horizons/confidence
- Inform capital allocation, limits, pricing, and performance measurement (RAROC)
- Enable stress testing and scenario analysis for tail resilience

## 5) What are the differences between risk measurement and risk management?

Answer:
- Measurement: identification, quantification, reporting (models, metrics, data)
- Management: decision-making using measurements (limits, hedging, diversification, governance, incentives, contingency planning)

## 6) What is the difference between market makers and brokers in the FOREX market?

Answer:
- Market makers: quote two-way prices, take inventory risk, earn bid-ask spread
- Brokers: match buyers and sellers, do not assume inventory risk, earn commissions

## 7) What events led to the emergence of demand for derivatives?

Answer:
- Floating exchange rates post-1971 and interest rate volatility (1970s–)
- Financial deregulation and globalization
- Commodity price volatility, inflation shocks, and growing risk management needs
- Technological advances enabling pricing/trading

## 8) Define: (1) Forwards (2) Futures (3) Options (4) Swaps

Answer:
- Forwards: OTC agreements to buy/sell an asset at a set price on a future date; customized, bilateral counterparty risk
- Futures: Exchange-traded standardized forwards with daily margining and CCP clearing
- Options: Right, not obligation, to buy (call) or sell (put) at strike by/on expiry; buyer pays premium
- Swaps: Agreements to exchange cash flow streams (e.g., fixed–floating interest, currencies, total return)

## 9) What are the major functions of derivative markets in an economy?

Answer:
- Risk transfer/hedging and completion of markets
- Price discovery and informational efficiency
- Lower transaction costs via standardization and netting
- Facilitate arbitrage that enforces the law of one price

## 10) Why is speculation controversial? How does it differ from gambling?

Answer:
- Controversy: perceived to amplify volatility or enable leveraged losses; concerns about manipulation
- Difference: speculation provides liquidity and risk-bearing linked to economic fundamentals and arbitrage relations; gambling is zero-sum with no pricing or hedging function

## 11) Outer-space economy thought experiment (derivatives illegal) vs U.S. economy

Answer:
- Without derivatives: higher hedging costs, incomplete markets, wider bid-ask spreads, less price discovery, more basis risk and financing frictions; capital allocation less efficient
- With derivatives: efficient risk sharing, improved liquidity and pricing efficiency, lower cost of capital

## 12) Differences among scalpers, day traders, and position traders

Answer:
- Scalpers: very short horizons, many small trades, capture micro-spreads
- Day traders: flat by end of day, intraday trends/mean reversion
- Position traders: multi-day/weeks, macro or carry themes; accept overnight risk

## 13) What are daily price limits, and why are they used?

Answer:
- Exchange-imposed bounds on daily price moves
- Aims: slow destabilizing moves, allow information assimilation, reduce margin spirals; can also displace liquidity and create pent-up pressure

## 14) Differences among offsetting trade, cash settlement, and delivery for futures; and forward termination

Answer:
- Futures:
  - Offsetting trade: enter opposite position to close; most common
  - Cash settlement: settle to index/price at expiry (no delivery asset exists/practical)
  - Physical delivery: deliver/take delivery per contract specs
- Forwards: typically closed by bilateral offset/novation or held to delivery; cash settlement if specified

## 15) Compare and contrast cash settlement with physical settlement.

Answer:
- Cash: settle value difference; efficient for indices or non-storable underlyings; lower logistics
- Physical: transfer asset; relevant for hedgers needing/taking the asset; may face delivery constraints, quality/location basis risk

## 16) What is hedging?

Answer:
- Taking an offsetting position to reduce exposure to an underlying risk; aims to reduce variance of outcomes, often at a cost (premiums, foregone upside)

## 17) Explain the notion of a replicative portfolio.

Answer:
- A dynamic/static combination of underlying and risk-free (and possibly other instruments) that exactly reproduces the payoff of a target claim; under no-arbitrage, claim price equals replication cost

## 18) Define arbitrage and the law of one price.

Answer:
- Arbitrage: riskless profit with zero net investment (in idealized sense)
- Law of one price: identical cash flows must have the same price; violations invite arbitrage that restores parity

## 19) Factors determining whether a strategy is a hedge or speculative

Answer:
- Intent and correlation sign vs exposure; position size vs exposure magnitude; use of derivatives to reduce vs increase variance; documentation (hedge accounting) and risk limits

## 20) Oil futures arbitrage in mid-2000s — why possible and sequence

Answer:
- Large contango with cheap storage/financing enabled cash-and-carry:
  1) Borrow funds; buy spot oil
  2) Store oil; sell futures at higher price
  3) On expiry, deliver oil against futures; repay loan + storage
  Profit if futures − (spot + carry costs) > 0

## 21) Interest rate parity and covered interest arbitrage implication

Answer:
- If foreign money market offers higher return, forward must trade at a discount to eliminate arbitrage: F/S = (1 + r_domestic)/(1 + r_foreign)

## 22) Sequence for covered interest arbitrage (JPY → USD example)

Answer:
1) Borrow JPY
2) Convert JPY→USD at spot
3) Invest USD at domestic rate
4) Simultaneously sell USD forward (buy JPY forward)
5) At maturity, use USD proceeds to fulfill forward, repay JPY loan; lock spread if IRP violated

## 23) Demonstrate currency forward pricing and arbitrage

Answer:
- No-arbitrage forward: F = S × (1 + r_domestic)^T / (1 + r_foreign)^T (discrete)
- Arbitrage: implement cash-and-carry or reverse cash-and-carry when F deviates from parity after carry costs

## 24) What is a money market hedge? How is it constructed?

Answer:
- Synthetically lock in forward rate via borrowing/lending:
  - For a foreign receivable: borrow foreign PV, convert to domestic and invest; use future receipt to repay foreign loan
  - For a foreign payable: invest foreign PV now by converting domestic and borrowing domestic; use investment to meet payable

## 25) French rep selling in Canada — FX risk and money market hedge

Answer:
- Risk: CAD receivables in future vs EUR costs
- Hedge: borrow CAD PV now, convert to EUR and invest; repay with future CAD receipts; locks EUR value similar to selling CAD forward

## 26) Compare forward hedge vs money market hedge in FOREX

Answer:
- Economic equivalence under IRP; differences in:
  - Implementation: forward uses OTC/CCP; MM hedge uses borrowing/lending
  - Credit/capital usage: forward has counterparty/CSA; MM affects balance sheet and covenants
  - Pricing: deviations from IRP and transaction costs can favor one over the other
