# Securitisation-Risk-Analytics
📊 Full-Stack Securitisation Risk Analytics Platform 🚀 

Project Overview Engineered an end-to-end financial reporting platform using Power BI and advanced DAX to analyze a simulated prime auto-loan securitisation pool. The platform transforms raw, loan-level performance extracts into boardroom-ready predictive insights for institutional investors.  

🏗️ Data Architecture (Star Schema)

<img width="983" height="514" alt="Screenshot 2026-04-16 061218" src="https://github.com/user-attachments/assets/eb7d05c3-2cba-46af-a163-7ebe2e189ba9" />

1. Built a robust Star Schema to handle dynamic month-over-month snapshots. 
2. Resolved Dimension-to-Dimension filtering traps using Fact table propagation.  

📈 Key Financial Engineering Features
1. Vintage Loss Curves ("Spaghetti Charts"): Programmed dynamic cumulative net loss (CNL) tracking by origination cohort.
2. Roll Rate Matrices: Mapped early delinquency transitions (e.g., 30-DPD to 60-DPD).
3. Priority of Payments Waterfall: Utilized disconnected tables and SWITCH functions to build an interactive cash flow distribution engine.
4. Predictive Forecasting: Deployed ML-driven exponential smoothing to forecast portfolio amortization and Monthly Excess Spread.

💻 Advanced DAX Showcase

Waterfall Master Value = SWITCH(
                                SELECTEDVALUE(DimWaterfall[Order]),
                                1, [Total Cash Collected],
                                2, [Outflow - Servicing Fees],   
                                3, [Outflow - Realized Losses],  
                                BLANK()
                                )

🖼️ Dashboard Gallery
1. Executive Summary

<img width="992" height="560" alt="Screenshot 2026-04-16 062440" src="https://github.com/user-attachments/assets/e9fdf511-e684-44b2-aac4-c35cb36dd207" />

2. Risk & Credit Performance

<img width="908" height="479" alt="Screenshot 2026-04-16 062502" src="https://github.com/user-attachments/assets/53d4fca7-8f16-4b7b-98f2-916267d99dfd" />

3. Cash Flow & Waterfall

<img width="989" height="558" alt="Screenshot 2026-04-16 062518" src="https://github.com/user-attachments/assets/762f3dfc-ff93-45fb-81b9-bc0e2564138b" />

