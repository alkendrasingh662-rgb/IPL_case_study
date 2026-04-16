# 🏏 IPL Cricket Analytics — Data Exploration and Visualisation
> Exploratory Data Analysis | Business Case | Scaler Data Science Program

---

## 📌 About IPL

The Indian Premier League (IPL) is the world's most popular T20 cricket league, generating over **$10 billion in brand value**. Every season, franchise owners spend crores at player auctions — and every wrong pick is a crore wasted. Data analytics has become central to how modern franchises make decisions: who to retain, who to buy, what strategy to play, and how to exploit opponent weaknesses.

---

## 🎯 Business Problem

> *A cricket franchise management team wants to use historical IPL data to make smarter decisions — from player auctions to match strategy. Analyse player performance, team win patterns, and match-winning factors to help the franchise build a winning team.*

**Specific questions to answer:**
1. Which teams have the best win percentage and what drives their success?
2. Does winning the toss actually help win the match?
3. Who are the top batsmen and bowlers worth bidding for at auction?
4. What is the ideal first-innings score to set when batting first?
5. Which venues favour batting first vs chasing?
6. How has T20 run-scoring evolved season by season?

---

## 📊 Dataset

### Dataset 1 — `ipl_matches.csv` (Match-level data)

| Column | Description |
|---|---|
| `match_id` | Unique match identifier |
| `season` | IPL season year (2010–2022) |
| `date` | Date of the match |
| `venue` | Stadium where match was played |
| `team1` | First team |
| `team2` | Second team |
| `toss_winner` | Team that won the toss |
| `toss_decision` | bat or field |
| `team1_score` | First innings total score |
| `team2_score` | Second innings total score |
| `winner` | Match winner |
| `win_by_runs` | Margin of win (if batting team won) |
| `win_by_wickets` | Margin of win (if chasing team won) |
| `player_of_match` | Player of the match award |
| `umpire1` | On-field umpire |

**Known Data Quality Issues (intentional for practice):**
- `player_of_match` — ~6% missing
- `venue` — ~4% missing
- `toss_decision` — ~3% missing
- `win_by_runs` — ~5% missing
- `team1_score` / `team2_score` — Contains outliers (scores above 280 and below 40)

### Dataset 2 — `ipl_deliveries.csv` (Ball-by-ball data)

| Column | Description |
|---|---|
| `match_id` | Links to matches dataset |
| `season` | IPL season year |
| `inning` | 1 or 2 |
| `batting_team` | Team currently batting |
| `bowling_team` | Team currently bowling |
| `over` | Over number (1–20) |
| `ball` | Ball number within over (1–6) |
| `batsman` | Batsman on strike |
| `bowler` | Bowler delivering the ball |
| `runs_batsman` | Runs scored by batsman off this ball |
| `runs_extras` | Extra runs (wide, no-ball, bye) |
| `runs_total` | Total runs off this delivery |
| `is_wicket` | 1 if wicket fell, 0 if not |
| `dismissal_kind` | caught / bowled / lbw / run out / stumped / hit wicket |
| `player_dismissed` | Name of dismissed batsman |

**Known Data Quality Issues (intentional for practice):**
- `batsman` — ~4% missing (data entry gaps)
- `bowler` — ~3% missing
- `runs_batsman` — Contains outliers (values of 25, 30, 50 — physically impossible, max is 6 in cricket)

---

## 🏆 Product Portfolio (Teams)

| Team | Home Venue | Strength |
|---|---|---|
| Mumbai Indians | Wankhede Stadium | Strong batting lineup |
| Chennai Super Kings | MA Chidambaram | Experienced squad |
| Royal Challengers Bangalore | Chinnaswamy Stadium | Power hitting |
| Kolkata Knight Riders | Eden Gardens | Balanced team |
| Delhi Capitals | Feroz Shah Kotla | Young talent |
| Rajasthan Royals | Sawai Mansingh | Emerging players |
| Sunrisers Hyderabad | Rajiv Gandhi Stadium | Bowling depth |
| Punjab Kings | PCA Stadium | Aggressive batting |

---

## 💡 What Good Looks Like

1. **Import datasets and do usual data analysis** — check structure, dtypes, shape, statistical summary
2. **Detect outliers** — using boxplot and IQR method for match scores and runs per ball
3. **Treat data quality issues** — explain your treatment decisions (impute vs drop vs cap)
4. **Visual analysis** — univariate (histogram, KDE, countplot) and bivariate (boxplot, violin, scatter)
5. **Player analysis** — top run scorers, top wicket takers, best strike rates
6. **Team analysis** — win %, toss impact, score distributions
7. **Venue analysis** — which venues favour batting or fielding first
8. **Phase analysis** — Powerplay vs Middle vs Death overs (runs + wickets)
9. **Correlation heatmap + Pairplot**
10. **Business insights and recommendations** — actionable, non-technical, backed by data

---

## 📋 Evaluation Criteria (100 Points)

| # | Section | Points |
|---|---|---|
| 1 | Problem statement + basic metrics (shape, dtypes, category conversion, summary) | 10 |
| 2 | Non-graphical analysis: value counts, win %, unique attributes | 10 |
| 3.1 | Continuous variables: histogram + KDE for scores, runs per over | 10 |
| 3.2 | Categorical variables: boxplots for team scores, toss analysis | 10 |
| 3.3 | Correlation: heatmap + pairplot | 10 |
| 4 | Missing value heatmap + outlier detection + treatment with reasoning | 10 |
| 5 | Business insights from analysis | 10 |
| 6 | Recommendations — simple, actionable, no jargon | 10 |
| 7 | Player analysis — top batsmen, bowlers, strike rate analysis | 10 |
| 8 | Phase analysis — Powerplay vs Middle vs Death overs | 10 |

---

## 🗂️ Repository Structure

```
ipl-eda/
│
├── ipl_matches.csv              # Match-level data (900 matches, 15 columns)
├── ipl_deliveries.csv           # Ball-by-ball data (126,522 deliveries, 15 columns)
├── ipl_eda.ipynb                # Main EDA notebook (clean version)
├── ipl_eda_explained.ipynb      # EDA notebook with code explanations
└── README.md                    # This file
```

---

## 🔍 Analysis Performed

### 1. Data Understanding & Basic Metrics
- Shape, dtypes, statistical summary for both datasets
- Category conversion for team names, venue, toss decision
- Date conversion for match dates

### 2. Missing Value & Outlier Analysis
- Missing value heatmap for both datasets
- Boxplot + IQR outlier detection for match scores
- Boxplot + threshold check for runs per ball
- Treatment: clip outlier runs at 6, fillna with placeholders

### 3. Univariate Analysis
- Score distribution — histogram + KDE (both innings)
- Runs per over — histogram + phase-wise bar chart
- Season-wise average score trend — line chart

### 4. Bivariate Analysis
- Win count by team — horizontal countplot
- Toss decision split — pie chart
- Toss winner vs match winner — bar chart
- Win % by toss decision (bat vs field) — bar chart
- Score distribution by team — boxplot
- Win % by venue — bar chart

### 5. Player Analysis
- Top 15 run scorers — horizontal bar chart
- Top 15 wicket takers — horizontal bar chart
- Top 12 batsmen by strike rate — bar chart with average reference line

### 6. Multivariate Analysis
- Correlation heatmap (lower triangle)
- Dismissal type distribution — bar + pie
- Pairplot coloured by toss + match win

---

## 💡 Key Findings

| Finding | Insight |
|---|---|
| **Toss win ≈ 50% match win** | Toss advantage is statistically marginal |
| **Fielding first preferred (~55%)** | Modern T20 teams prefer chasing |
| **Death overs score the most** | 16-20 overs are the highest impact phase |
| **Scores increasing season by season** | T20 game is evolving — need power hitters |
| **Caught is the #1 dismissal** | Fielding quality directly creates wickets |
| **Strike rate > Total runs** | SR 160 in 20 matches > SR 120 in 40 matches |

---

## ✅ Recommendations

| # | Recommendation | Data Backing |
|---|---|---|
| 1 | **Prioritise death over specialists** | Overs 16-20 are highest-impact |
| 2 | **Buy power hitters with SR > 150** | Strike rate wins T20s |
| 3 | **Build a strong chase lineup** | Fielding first wins slightly more |
| 4 | **Invest in athletic fielders** | Caught = #1 dismissal type |
| 5 | **Set targets above 175 batting first** | 165-185 is the safe zone |
| 6 | **Adjust auction budgets upward yearly** | Average scores rising each season |
| 7 | **Don't over-invest in toss strategy** | Toss advantage is statistically marginal |
| 8 | **Use economical bowlers in middle overs** | Middle overs need economy not wickets |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core programming language |
| Pandas | Data loading, merging, groupby, phase analysis |
| NumPy | IQR calculation, array operations, correlation mask |
| Matplotlib | Base plotting, custom bar charts, line charts |
| Seaborn | Boxplot, KDE, heatmap, pairplot, countplot |
| Jupyter Notebook | Interactive analysis environment |

---

## ▶️ How to Run

1. Keep both CSV files and notebooks in the **same folder**
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `ipl_eda.ipynb` and **Run All Cells**

> 💡 For beginners: Open `ipl_eda_explained.ipynb` — every code block has a `📦 Why this code block?` explanation.

---

## 🌟 What Makes This Case Study Resume-Worthy

- **Two datasets joined** — match-level + ball-by-ball granular data
- **Intentional data quality issues** — outliers (impossible cricket scores) + missing values to practice real-world cleaning
- **Phase analysis** — Powerplay vs Middle vs Death overs (domain knowledge applied)
- **Strike rate engineering** — creates a more meaningful metric than raw runs
- **DA + BA angle** — technical analysis + franchise strategy recommendations
- **Interesting domain** — IPL case studies are memorable in interviews

---

## 👤 Author

**Alkendra Singh**
Quality Engineering Analyst → Data Analytics Transition
Scaler Data Science & Business Analytics Program

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black)](https://github.com/your-username)

---

## 📄 License

This project is for educational and portfolio purposes.
Dataset is synthetically generated to simulate real IPL data patterns.
