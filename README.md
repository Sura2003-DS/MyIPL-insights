# 🏏 IPL 2023 Analysis

Exploratory data analysis of every delivery bowled in the IPL 2023 season: batting, bowling and team performance, and how scoring changes across the innings.

## 📊 Dataset
- Source: IPL 2023 ball-by-ball data (public dataset)
- File: `ipl_2023_deliveries.csv`
- 17,386 deliveries from 72 matches (matches 64 and 72 are not in the file). One row is one delivery.

## ❓ Questions
1. Who scored the most runs, and who hit the most fours and sixes?
2. Who took the most wickets and bowled the most dot balls?
3. Which teams scored the most, took the most wickets and gave away the most extras?
4. How does scoring change in the powerplay, middle overs and death overs?

## 🛠 Tools
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## 📌 Key Findings
- Batters scored **23,775 runs** off the bat, and extras added **1,219 runs** (4.9% of all runs).
- **Top run scorers:** Shubman Gill (890), du Plessis (730), Conway (672).
- Gill hit the most fours (85). du Plessis hit the most sixes (36).
- **Best strike rates** (min. 100 balls faced): Maxwell (183.5), Suryakumar Yadav (182.2), Klaasen (177.1).
- **Top wicket-takers:** Shami (28), Rashid Khan (27), Mohit Sharma (27). Run-outs are not credited to bowlers.
- Shami bowled the most dot balls (184). Tushar Deshpande conceded the most boundaries (82).
- Gujarat Titans scored the most runs (2,906) and took the most wickets (118). Mumbai Indians conceded the most extras (165).
- **Scoring rises in the death overs:** about 9.2 runs per over, against 7.9 in the powerplay and the middle overs. GT, PBKS and RR scored fastest in the death overs (about 10 runs per over).

## 🔎 Method notes
- A **dot ball** is a delivery with no runs off the bat and no extras (a wide is not a dot ball).
- **Strike rate** = runs off the bat per 100 balls faced. Wides are not counted as balls faced.
- The `wide`, `noballs`, `legbyes` and `byes` columns are 0/1 flags, so extra runs are taken from the `extras` column.
- Phases: powerplay (overs 1 to 6), middle (overs 7 to 15), death (overs 16 to 20). Phase scoring uses runs off the bat only.

## 📈 Visualizations
Bar charts of the top 10 batters, bowlers and strike rates, team comparison charts, runs in each match, runs per over by phase and by over number, and a heatmap of runs per over by team and phase.

## 🚀 Run it yourself
1. Put `IPL_2023_Analysis.ipynb` and `ipl_2023_deliveries.csv` in one folder.
2. Install the libraries: `pip install pandas matplotlib seaborn jupyter`
3. Run `jupyter notebook`, open the notebook and run all cells.

## 📁 Files
- `IPL_2023_Analysis.ipynb`: main analysis notebook (results and charts included)
- `ipl_2023_deliveries.csv`: dataset
- `README.md`: project overview

## ⚠️ Limits
This is a descriptive analysis of one season. It shows what happened, not why.
