# Credit-Risk-Dashboard
An end-to-end credit risk analytics pipeline using SQL, Python, and Power BI

# Corporate Credit Risk Analytics Dashboard
Simulated a Corporate Risk Analyst workflow to evaluate a portfolio of 30,000+ consumer loans. The goal was to identify high-risk demographics, calculate financial exposure, and build an interactive dashboard for an investment committee.

# Database / Storage: DB Browser (SQLite)
Data Processing & Analytics:** Python (Pandas, NumPy)
Data Visualization: Power BI, Microsoft Excel

1. Data Extraction: Queried raw loan data using SQL to identify baseline default rates and average exposure.
2. Feature Engineering (Python): Utilized Pandas to calculate Debt-to-Income (DTI) ratios and segmented borrowers into risk categories using NumPy conditional logic.
3. Dashboarding: Connected cleaned data to Power BI to visualize total default exposure, risk by loan intent (e.g., Venture vs. Medical), and interactive demographic slicers.

# Insights
Analysis revealed that Venture loans carry the highest average Debt-to-Income (DTI) ratio in the portfolio, suggesting a need for tighter underwriting standards in this segment.

Analysis further revealed that during a boom in the economy expected loss for low risk indiciduals decline by almost 50% but expected losses double during a recessionary period. 

A large majority of the loabs are given to people who rent rather than own by about 4 million
Medical Debt and debt consolidation are the two biggest categories, but education faces a higher expoected loss value than both
