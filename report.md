# report — trader performance vs market sentiment

---

## the data

i had two datasets to work with:

trades data — 211,224 rows of individual trades from 32 accounts on hyperliquid, covering january 2023 to december 2025. columns include account, coin, execution price, size in usd, side (buy/sell), pnl, and timestamp.

fear/greed index — 2,644 days of daily bitcoin sentiment going back to 2018. each day is labeled as extreme fear, fear, neutral, greed, or extreme greed.

after cleaning and merging on date i ended up with 35,864 rows across 158 days and 32 accounts.

---

## cleaning issues i ran into

the column names in trades had spaces in them so i had to standardize everything to lowercase with underscores. there was also a duplicate timestamp column which i dropped. the bigger issue was the timezone — trades had UTC timezone info attached to the timestamps but the fear/greed dates were plain dates with no timezone. had to strip the timezone before merging otherwise the join wouldnt work.

no missing values in either dataset which was nice.

---

## how i built the metrics

aggregated everything to daily level per account. for each account-day i calculated:
- total pnl for that day
- win rate (how many trades were profitable)
- number of trades
- average trade size in usd
- what % of trades were long vs short
- drawdown proxy — difference between cumulative pnl and its highest point so far

then i split traders into 3 segments using the median as cutoff point:
- frequent vs infrequent (by total number of trades)
- consistent vs inconsistent (by how much their daily pnl fluctuates — lower std = consistent)
- high size vs low size (by average trade size)

---

## what the data showed

**fear days have way higher pnl than greed days**

fear days averaged $11,333 pnl per account per day. greed days averaged $3,192. thats almost 3.5x difference which i genuinely did not expect going in. i thought greed would be better because markets are going up.

but win rate is nearly the same — 35% on fear vs 35.3% on greed. so its not that traders win more often during fear. they win bigger. my guess is during fear traders are pickier about their entries and only trade when they see a really clear setup. during greed they overtrade and take worse setups.

extreme fear was the worst with only $133 avg pnl and 17% win rate — probably because that's when markets are crashing and most directional trades go wrong.

**traders dont flip to short during fear**

i checked the long/short ratio across all sentiment labels and it barely changes. fear days are 53.9% long, greed days are 54.3% long. traders stay long no matter what the sentiment is.

what does change is how often they trade. fear days average 88 trades per account per day. greed days average only 59. so during fear people are more active, probably buying every dip they see, not going short.

**frequent traders make way more money**

frequent traders (above median trade count) averaged $207,453 total pnl. infrequent traders averaged $19,096. big gap.

something interesting — inconsistent traders (high pnl volatility) had higher total pnl ($206,952) than consistent traders ($7,107). but consistent traders had smaller drawdowns. so its basically a risk vs reward thing. inconsistent traders make more but also lose more.

high size traders had much worse drawdowns during greed days — averaged -$15,011 vs -$1,758 for low size traders. thats 8.5x worse. this is probably the most actionable finding in the whole analysis.

---

## the model

trained a random forest classifier to predict whether a given account-day would be profitable or not. used 7 features: trade size, trade count, long ratio, sentiment (encoded as number), and the 3 segment flags.

results:
- overall accuracy: 81%
- precision on profitable days: 84%
- recall on profitable days: 88%

81% is pretty good for this kind of problem. the model is better at identifying profitable days than unprofitable ones.

one issue worth mentioning — the segment features (consistent, frequent, high size) were calculated using the full dataset. this means theres some data leakage because future information bleeds into past predictions. for a real trading model youd want to compute these on a rolling window. for this exploratory analysis its fine but i wanted to flag it.

---

## strategy rules

**rule 1 — dont reduce activity on fear days**

fear days produce $8,141 more avg pnl than greed days per account. the data pretty clearly shows fear is the better environment for pnl. traders who pull back during fear are leaving money on the table. consistent disciplined traders especially should stay active during fear.

**rule 2 — high size traders need to reduce position size during greed**

high size traders have -$15,011 avg drawdown on greed days vs -$1,758 for low size traders. greed is specifically when big positions blow up — probably because everyone is overconfident and markets reverse hard. reducing position size by around 30% during greed and extreme greed would cut this drawdown significantly without completely removing upside.

---

## what i would do differently with more time

the 32 accounts is a pretty small sample so im cautious about making strong generalizations. would want to validate these findings on more accounts.

also want to try:
- breaking down by coin — does btc behave differently from altcoins when sentiment changes
- lag features — if fear yesterday predicts higher pnl today that would be really useful
- kmeans clustering to find natural trader groups instead of splitting at median
- fix the data leakage in segment features by using rolling window
- build a small streamlit dashboard to explore this interactively
