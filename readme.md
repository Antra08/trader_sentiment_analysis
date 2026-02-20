# Trader Behavior vs Market Sentiment — Hyperliquid

internship assignment for primetrade.ai

---

## setup

install what you need:
```bash
pip install pandas numpy matplotlib scikit-learn
```

you need two csv files:
- `historical_data.csv` — the hyperliquid trades data
- `fear_greed_index.csv` — daily bitcoin fear/greed index

open the notebook and change the file paths in the second cell to wherever you saved these files. then just run all cells top to bottom.

---

## files

```
fresher_notebook.ipynb
README.md
report.md
chart1_pnl_winrate_by_sentiment.png
chart2_longshort_behavior_by_sentiment.png
chart3_segments_by_sentiment.png
chart4_feature_importance.png
```

---

## quick summary of what i did

loaded both datasets, cleaned the columns, fixed a timezone issue between the two files, merged them on date, built daily metrics per trader account, segmented traders into groups, and trained a random forest to predict profitable days.

full details and findings are in report.md
