# Call of Duty Player Performance Analytics Dashboard

**Analysis of 1,000 player records with pandas: engineered KPIs (K/D ratio, win rate, performance score), player rankings, comparisons by country and weapon, and a four-panel Matplotlib dashboard.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

![Call of Duty analytics dashboard](images/cod_analytics_dashboard.png)

## Questions explored

- Who are the top players by kills, K/D ratio and win rate?
- How are kills distributed across the player base?
- Do countries or weapon choices differ in performance?
- How do the performance metrics relate to each other?

## Dataset

`cod_players.csv`: 1,000 players from 10 countries, with eight fields: `Player`, `Country`, `Kills`, `Deaths`, `Wins`, `Matches`, `Accuracy` and `Weapon` (8 weapons).

## Workflow

1. **Load and audit:** data types, summary statistics, and checks for missing values and duplicates.
2. **Feature engineering:** `KD = Kills / Deaths`, `WinRate = Wins / Matches`, and a composite `PerformanceScore`.
3. **Rank and group:** top 10 players, plus averages by country and by weapon.
4. **Visualise:** bar charts, a histogram, a scatter plot and a correlation heatmap, combined into a dashboard.

## Findings

| Metric | Result |
|---|---|
| Median K/D ratio | 2.10 |
| Median win rate | 65% |
| Highest average K/D by country | Brazil (3.63), Germany (3.46) |
| Lowest average K/D by country | USA (2.64) |
| Most-used weapons | XM4 (149 players), Kilo 141 (134) |

<p align="center">
  <img src="images/top10_kills.png" width="49%" alt="Top 10 players by kills">
  <img src="images/kills_distribution.png" width="49%" alt="Distribution of kills">
</p>

**A data-quality observation:** kills, deaths and accuracy are almost completely uncorrelated (|r| < 0.05), and players with more matches don't record more kills. Real gameplay data wouldn't look like this, which suggests the dataset is synthetic. The project therefore shows the analysis and visualisation workflow; it doesn't support claims about real players.

## Why there is no predictive model

An earlier version trained a classifier to predict a `PerformanceTier`. That tier was calculated from the same K/D ratio and win rate used as inputs, so the model was effectively predicting its own inputs. I removed it rather than report a misleading accuracy figure. A real prediction task would need time-ordered match data and a next-match target.

## Run it

```bash
git clone https://github.com/Slimjoey56/Call-of-Duty-Player-Performance-Analytics-Dashboard-Python-Pandas-Matplotlib.git
cd Call-of-Duty-Player-Performance-Analytics-Dashboard-Python-Pandas-Matplotlib
pip install -r requirements.txt
jupyter notebook "Call of Duty Player Analytics Dashboard.ipynb"
```

Charts are saved to `images/`.

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
