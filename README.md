Does Money Buy Success?
An Econometric Analysis of Spending and Performance in Premier League Football

Overview

This project investigates the relationship between transfer expenditure and sporting performance in the Premier League.

Using Python, I constructed a club-level dataset covering five Premier League seasons from 2021/22 to 2025/26. Match-level performance data were combined with club transfer expenditure data to examine whether higher spending is associated with greater sporting success.

The final dataset contains 100 club-season observations, with 20 clubs per season and 27 unique clubs across the full period.

Research Question

To what extent is club transfer expenditure associated with sporting success in the Premier League?

Data

Premier League match data were obtained from Football-Data.co.uk and used to construct club-level measures of:

- League points
- Final league position
- Goals scored and conceded
- Goal difference
- Wins, draws and losses

Transfer data were obtained from the eordo/transfermarkt-data dataset, which compiles transfer information sourced from Transfermarkt.

The analysis covers 1,900 Premier League matches across five seasons.

Methodology

The project was completed in Python using:

- pandas for data cleaning, transformation and merging
- matplotlib for data visualisation
- statsmodels for econometric analysis

The analysis includes:

- Exploratory data analysis
- Pearson correlation
- Pooled OLS regression
- Season fixed effects
- Club-clustered standard errors
- Club and season fixed-effects robustness analysis

Key Findings

Transfer expenditure and Premier League points had a weak positive correlation of approximately **0.243**.

In the season fixed-effects regression, an additional €100 million of transfer expenditure was associated with approximately 5 additional Premier League points.

After clustering standard errors at the club level, the spending coefficient remained positive but narrowly missed statistical significance at the conventional 5% level (**p = 0.053).

The model explained approximately **6.8%** of the variation in Premier League points, suggesting that transfer expenditure alone explains only a relatively small proportion of differences in sporting performance.

A club fixed-effects robustness check produced a negative spending coefficient, demonstrating that the estimated relationship is sensitive to the econometric specification and highlighting the importance of persistent differences between clubs and potential endogeneity.

Interpretation

Overall, the results suggest that higher-spending Premier League clubs tend to achieve greater sporting success, but spending alone does not guarantee better performance.

The analysis identifies associations rather than causal effects. Factors such as existing squad quality, player wages, injuries, managerial changes, club revenue and reverse causality may influence the relationship between expenditure and sporting performance.

Tools

Python | pandas | matplotlib | statsmodels | Excel

Project Files

- `football_economics_analysis.ipynb` — full data preparation, analysis and econometric modelling
- `README.md` — project overview and key findings

Skills Demonstrated

Data cleaning and transformation • Data merging • Exploratory data analysis • Data visualisation • Econometric modelling • Fixed-effects analysis • Statistical interpretation • Football economics
