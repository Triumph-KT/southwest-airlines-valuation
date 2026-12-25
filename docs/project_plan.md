# Project plan

**Question:** How is Southwest performing, is it creditworthy, what is it worth, and is it a Buy, Hold or Sell?

**Period:** 2021 to 2025 annual results, plus 2026 quarterly filings. 2021 is distorted by COVID.

**Rule:** one unit = one branch = one pull request.

**Note:** this is a portfolio project, not investment advice.

## Progress

- [x] 0. Setup
- [ ] 1. SEC data
- [ ] 2. Filings deep dive
- [ ] 3. Industry, moat and macro
- [ ] 4. Earnings preview and recap
- [ ] 5. BTS data
- [ ] 6. Operations and channel checks
- [ ] 7. Peer costs and comps
- [ ] 8. Credit and default risk
- [ ] 9. Three-statement forecast
- [ ] 10. Valuation, scenarios and price target
- [ ] 11. LBO model
- [ ] 12. Dashboard
- [ ] 13. Investment memo and wrap-up
- [ ] 14. Tearsheet for networking
- [ ] 15. Finance interview practice

**Time-sensitive:** write the preview in unit 4 before Southwest reports Q4 2026 results (expected late January 2027, check the date). Do it early, out of order if needed.

## Units

### 1. SEC data (`sec-data-pull`)
- **Do:** pull annual (10-K) and quarterly (10-Q) figures.
- **Also track (from filing notes, by hand if needed):** aircraft order book, delivery timing, committed capex, and fuel hedge gains, losses and mark-to-market.
- **Output:** `src/fetch_sec.py`, `src/clean_sec.py`, `data/processed/sec_financials.csv`
- **Done when:** key figures match the filings.

### 2. Filings deep dive (`filings-deep-dive`)
- **Do:** read the 10-Ks and 10-Qs. Analyse sales, profit, cash, debt and balance sheet health. Note risks, leases, debt due dates and covenants.
- **Fleet and fuel:** compare planned with actual Boeing deliveries across filings, and show the effect on capex and operations. Explain what hedging added or cost versus Delta, United and American. Check each airline's policy (Delta also owns a refinery). Southwest ended its hedging program in 2025.
- **Output:** `sql/financials.sql`, `reports/financial_findings.md`
- **Done when:** each finding cites its filing.

### 3. Industry, moat and macro (`industry`)
- **Do:** describe industry structure and competitors. Test whether Southwest has a lasting advantage (moat). Cover fuel prices, interest rates and travel demand.
- **Output:** `reports/industry_and_moat.md`
- **Done when:** each claimed advantage has evidence for and against.

### 4. Earnings preview and recap (`earnings`)
- **Do:** before results, record what you expect and why. Afterwards, compare with actuals. Analyse the last few earnings calls: guidance, tone, repeated questions.
- **Output:** `reports/earnings_preview.md`, `reports/earnings_recap.md`, `reports/call_notes.md`
- **Done when:** the preview is committed before the results date.

### 5. BTS data (`bts-data`)
- **Do:** load On-Time Performance, T-100 Segment (All Carriers) and Form 41 financial schedules (Southwest, Delta, United, American) into DuckDB.
- **Output:** `src/load_bts.py`, `docs/data_sources.md`
- **Done when:** row counts are recorded and no months are missing.

### 6. Operations and channel checks (`operations`)
- **Do:** find the weakest airports and seasons, load factor and most-changed routes. Define "weakest" and "changed most" first. Channel checks use public evidence only: schedules, published fares, fees, customer complaint data.
- **Output:** `sql/airports.sql`, `sql/seasons.sql`, `sql/routes.sql`, `reports/operations_findings.md`
- **Done when:** each answer has a table behind it.

### 7. Peer costs and comps (`peers`)
- **Do:** compare fuel and operating cost per available seat mile with Delta, United and American. Then compare valuation multiples (comps), adding Alaska and JetBlue if useful.
- **Core metrics:** total CASM and CASM-ex (excluding fuel and special items), side by side, for Southwest, Delta, United and American. Use one definition for all and note any adjustments, such as profit sharing.
- **Output:** `sql/costs.sql`, `data/processed/cost_comparison.csv`, `excel/comps.xlsx`, `reports/peer_findings.md`
- **Done when:** all airlines are measured the same way, on the same dates.

### 8. Credit and default risk (`credit`)
- **Do:** measure liquidity, leverage and interest cover. Check covenant headroom, debt maturities and credit ratings. Stress test a bad year.
- **Output:** `reports/credit_assessment.md`
- **Done when:** there is a clear risk level (low, moderate, high) with reasons.

### 9. Three-statement forecast (`forecast-model`)
- **Do:** link income statement, balance sheet and cash flow forecasts.
- **Fleet and fuel:** forecast capex from the order book and delivery timing, with a delayed-delivery case. Assume no new fuel hedges, and include any remaining accounting effects of terminated ones.
- **Output:** `excel/southwest_model.xlsx`, `docs/assumptions.md`
- **Done when:** the balance sheet balances and cash ties out every year.

### 10. Valuation, scenarios and price target (`valuation`)
- **Do:** run a DCF and combine it with comps into a valuation range. Test fuel, demand and fee scenarios. Optionally add share price trend and simple quantitative factors. Set a 12-month price target and Buy / Hold / Sell rating. Write the rating rules first.
- **Output:** valuation and scenario tabs in the model, share price source recorded
- **Done when:** the target and rating follow from the stated rules. After unit 11, check them against the LBO floor value.

### 11. LBO model (`lbo-model`)
**Purpose:** set a floor valuation, and test how much debt Southwest's cash flows can support in a takeout or a restructuring. Public information only.

1. **Cash flow base:** normal, weak and severe cases for EBITDAR and free cash flow after aircraft spending.
2. **Debt capacity:** test leverage (debt plus leases / EBITDAR), interest and fixed charge cover, and debt paydown. Set the limits first. Note assets that could secure borrowing, such as aircraft and the loyalty program.
3. **Takeout:** find the highest price a buyer could pay and still earn the target return. This is the LBO floor value.
4. **Restructuring:** in the severe case, estimate sustainable debt, company value and which lenders would likely be repaid first and how much.
5. **Memo:** floor value, debt capacity, what breaks first and what private diligence would need to confirm.

- **Limits:** lending terms and recovery rates are assumptions. Note leases, labour contracts and US foreign ownership rules.
- **Output:** `excel/southwest_lbo.xlsx`, `reports/lbo_memo.md`
- **Done when:** sources equal uses, the debt schedule ties out, and the memo states a floor value and a supportable debt amount for each case.

### 12. Dashboard (`dashboard`)
- **Do:** show findings, scenarios and valuation in Power BI. **Needs Windows.**
- **Output:** `powerbi/southwest.pbix`, screenshots
- **Done when:** numbers match the model and SQL.

### 13. Investment memo and wrap-up (`memo`)
- **Do:** give the rating, price target, valuation range, recommended action, key risks, credit view and long-term thesis (including what would prove it wrong). Write the README and fill in resume bullets.
- **Output:** `reports/investment_memo.md`, `README.md`
- **Done when:** someone new understands the answer in a few minutes.

### 14. Tearsheet for networking (`tearsheet`)
- **Do:** summarise the project in 1 to 2 PDF pages: rating, price target, valuation range and floor, credit view, thesis, key risks, two or three charts, methods used, your contribution and the repo link.
- **Output:** `reports/southwest_tearsheet.pdf`
- **Done when:** the main call is clear in 30 seconds, numbers match the memo, the data date is shown, it says "student project, not investment advice", and someone else has proofread it.

### 15. Finance interview practice (`interview-prep`)
- **Do:** ask Claude to build a mock interview screen where I type my own answers. A wrong or weak answer shows what was missed, an explanation and a Southwest example. Missed questions come back later.
- **Topics:**
  1. Accounting and the three statements, free cash flow, working capital, leases
  2. Enterprise value, equity value and multiples
  3. DCF, WACC, CAPM, beta, terminal value
  4. Airline measures: ASM, RPM, load factor, yield, RASM, CASM, CASM-ex, EBITDAR
  5. Credit: leverage, coverage, liquidity, covenants, seniority
  6. LBO and restructuring: sources and uses, IRR, MOIC, recovery
  7. Returns and judgement: margins, ROIC, ROE, moat, variant view, catalyst
  8. My project: defend the rating, assumptions and limits
- **Formula checks:** yield x load factor gives PRASM, not total RASM. CASM / yield is only a rough breakeven load factor because it ignores non-passenger revenue.
- **Output:** `interview/` (the practice page and question bank)
- **Done when:** I can answer every topic aloud without notes and explain my own project's numbers.

## Coverage

| Requirement | Unit |
|---|---|
| Buy / Hold / Sell, 12-month price target | 10, 13 |
| Earnings previews, recaps, call analysis | 4 |
| Financial models, DCF, comps | 7, 9, 10 |
| LBO model | 11 |
| Investment memo, long-term thesis | 13 |
| Credit and default risk, covenants | 2, 8 |
| Valuation range | 10 |
| 10-K / 10-Q deep dive, balance sheet | 1, 2 |
| Moat, industry, macro | 3 |
| Channel checks | 6 |
| Technical or quantitative factors | 10 |
| Tearsheet for networking | 14 |
| Interview practice | 15 |

## Rules for every unit

- Record where each number came from.
- Keep raw data unchanged. Don't commit call transcripts.
- Fill in `[number]` and `[action]` from results, never in advance.
- Tick the unit off here in the same pull request.
