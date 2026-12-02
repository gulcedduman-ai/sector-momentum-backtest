# Sector Momentum & Cash Filter Backtest

**Question:** Do momentum-based sector selection and a cash filter improve risk-adjusted returns after trading costs?

Group project for AD49F at Boğaziçi University (Group 8: Gülce Duman, Emir Erçin, İdil Ertok).
**My contribution:** Co-wrote and validated the backtest code, interpreted the results, and presented the findings.

## What we did
- Ranked 9 U.S. sector ETFs by 6-month returns, rebalanced monthly
- Compared 4 strategies with SPY buy-and-hold, including trading costs
- Tested on 2001–2015, then on 2016–2025
- Compared the momentum strategy with 1,000 random portfolios

## Key findings
- The cash filter cut the maximum drawdown from ~55% (SPY) to ~18% in 2001–2015
- In 2016–2025, none of the strategies beat SPY after costs (SPY Sharpe: 0.86)
- Momentum picking beat only 59.6% of random picks, so there is no clear edge

## Tools
Python, pandas, NumPy, yfinance, matplotlib, Google Colab
