# MLB Strikeout Props — Optimal Betting Strategy

> **Bankroll:** $4,000 · **Platform:** Kalshi · **Season:** ~162 game-days (~March 27 – September 28, 2026)
> **Eligible Bets:** Pitcher strikeout over/unders only

---

## 1. Executive Summary

You have an edge: a simulation model that produces win probabilities consistently higher than the market's implied probabilities. The challenge is **not** finding value—it's **sizing bets** so that you survive the inevitable losing streaks, maximize compound growth over a 6-month season, and handle the fact that many of your daily bets are heavily correlated (e.g., five different K lines on the same pitcher).

**The system below uses Fractional Kelly Criterion (Half-Kelly) with edge-weighted pitcher allocation, a 25% daily cap, and dynamic bankroll recalculation.**

---

## 2. Core Concepts

### 2.1 Why Not Just Bet the Highest Expected ROI?

Your instinct is correct to worry. Consider today's data:

| Bet | Odds | Sim Win Prob | Expected ROI |
|-----|------|-------------|-------------|
| Detmers Over 9.5 Ks | +1400 | 19% | 179.0% |
| Detmers Over 5.5 Ks | +105 | 81% | 65.2% |

The Over 9.5 Ks has the highest ROI (179%) but only a 19% chance of winning. If you put all $4,000 on it, you have an **81% chance of losing everything on day three of the season**. Expected ROI alone is not a bet-sizing tool—it tells you a bet has value, not how much to risk on it.

### 2.2 The Kelly Criterion

The Kelly Criterion is the mathematically optimal formula for maximizing the **geometric growth rate** (compound growth) of a bankroll over repeated bets. It was developed by John Kelly at Bell Labs in 1956 and is used by professional gamblers, hedge funds, and quant traders.

**Formula:**

```
f* = (b × p - q) / b
```

Where:
- **f*** = fraction of bankroll to wager
- **b** = net odds (profit per $1 wagered; decimal odds − 1)
- **p** = your estimated probability of winning (Sim Win Prob)
- **q** = probability of losing (1 − p)

### 2.3 Converting American Odds to Decimal Odds

Since your friend sends American odds, here's the conversion:

| American Odds | Decimal Odds Formula | Example |
|--------------|---------------------|---------|
| **Positive (+X)** | (X / 100) + 1 | +150 → 2.50 |
| **Negative (−X)** | (100 / \|X\|) + 1 | −145 → 1.69 |

Then: **b = Decimal Odds − 1**

### 2.4 Why Fractional Kelly (Half-Kelly)

Full Kelly is **extremely volatile**. In theory it maximizes growth, but in practice:

1. **Your probabilities are estimates, not truth.** Even your friend's excellent model has error bars. A 5% overestimate of win probability can turn a Kelly-optimal bet into a bankroll-destroying one.
2. **Full Kelly has ~50% drawdowns routinely.** You could easily lose half your bankroll and need a 100% return just to break even.
3. **Half-Kelly retains 75% of the growth rate while cutting variance by 75%.** This is an aggressive-but-viable stance justified by the model's large edges.

| Kelly Fraction | Growth Rate (vs Full) | Variance (vs Full) | Max Drawdown |
|---------------|----------------------|--------------------:|:-------------|
| Full (1.0x) | 100% | 100% | Extreme (~50%+) |
| **Half (0.5x)** | **75%** | **25%** | **Moderate (~30%)** |
| Quarter (0.25x) | 50% | 6.25% | Low (~15-20%) |

**We will use 0.5x Kelly as our baseline.**

---

## 3. The Bet Sizing Formula (Step-by-Step)

For each strikeout bet your friend sends:

### Step 1: Convert American Odds → Net Odds (b)

```
If odds are positive: b = odds / 100
If odds are negative: b = 100 / |odds|
```

### Step 2: Set Your Win Probability (p) and Loss Probability (q)

```
p = Sim Win Prob (as a decimal, e.g., 73% → 0.73)
q = 1 − p
```

### Step 3: Calculate Full Kelly Stake

```
f* = (b × p − q) / b
```

If f* ≤ 0, **skip the bet** (no edge according to the model).

### Step 4: Apply Half-Kelly

```
f_actual = f* × 0.50
```

### Step 5: Calculate Dollar Amount

```
Bet Amount = f_actual × Current Bankroll
```

### Step 6: Apply Minimum and Maximum Caps

```
Minimum bet: $5 (Kalshi practical minimum)
Maximum bet: see Section 4 (correlation limits)
```

---

## 4. Handling Correlated Bets (The Pitcher Cap)

This is the most critical rule. When your friend sends 7 different K lines for Reid Detmers, **those bets are not independent.** If Detmers has a bad day, you lose all 7. If he dominates, you win all 7. You are effectively making one giant bet on "how will Detmers pitch today?"

### The Rule: Edge-Weighted Pitcher Allocation

Pitchers with stronger edges deserve a bigger share of the daily budget. Dividing equally across pitchers ignores the fact that a pitcher with a 30% edge is a far better opportunity than one with a 10% edge. Multi-asset Kelly theory says: **allocate proportionally to edge quality, not equally.**

**The algorithm:**

```
1. Calculate uncapped Half-Kelly $ for every qualifying K bet
2. Sum the uncapped totals per pitcher
3. Each pitcher's SHARE of the daily budget = their uncapped total / grand total
4. Pitcher's allocation = share × daily_budget (25% of bankroll)
5. If any pitcher's allocation exceeds the hard max (12% of bankroll),
   cap it and redistribute the overflow to remaining pitchers proportionally
6. Within each pitcher, scale individual bets proportionally to fit the allocation
```

**Hard constraints:**
- **Daily budget:** 25% of current bankroll (all pitchers combined)
- **Hard max per pitcher:** 12% of current bankroll (never exceeded, even with massive edges)

### Example Using Today's Data (Bankroll = $4,000, Daily Budget = $1,000)

**Step 1-2: Uncapped Half-Kelly totals per pitcher** (K bets only, 8%+ edge filter applied):

| Pitcher | Uncapped ½-Kelly Total | Share of Total |
|---------|----------------------:|:-:|
| Chad Patrick | $677 | 8.7% |
| Michael Wacha | $608 | 7.8% |
| Reid Detmers | $6,544 | 83.5% |
| **Grand Total** | **$7,829** | **100%** |

**Step 3-4: Proportional allocation of the $1,000 daily budget:**

| Pitcher | Raw Allocation | Hard Max ($480) | Final Allocation |
|---------|---------------:|:-:|:-:|
| Chad Patrick | 8.7% × $1,000 = $87 | Under cap | — |
| Michael Wacha | 7.8% × $1,000 = $78 | Under cap | — |
| Reid Detmers | 83.5% × $1,000 = $835 | **Exceeds $480 cap** | **$480** |

**Step 5: Redistribute Detmers overflow ($835 − $480 = $355) to remaining pitchers:**

```
Remaining budget = $1,000 − $480 = $520
Patrick's share of remainder: $677 / ($677 + $608) = 52.7% → $273.95
Wacha's share of remainder:   $608 / ($677 + $608) = 47.3% → $246.05
```

| Pitcher | Final Allocation | % of Bankroll |
|---------|:---:|:---:|
| **Reid Detmers** | **$480** | **12.0%** (hard max) |
| **Chad Patrick** | **$274** | **6.9%** |
| **Michael Wacha** | **$246** | **6.2%** |
| **Total** | **$1,000** | **25.0%** |

Detmers gets **$480** — nearly double what Patrick or Wacha get — because his edges are enormous. This is what Kelly theory demands.

**Step 6: Scale Detmers' individual bets to fit his $480 allocation:**

| Bet | Uncapped ½-Kelly | Capped Amount |
|-----|--:|--:|
| Over 3.5 Ks (−541) | $1,487 | **$108.92** |
| Over 4.5 Ks (−230) | $1,274 | **$93.31** |
| Over 5.5 Ks (+105) | $1,258 | **$92.14** |
| Over 6.5 Ks (+190) | $1,023 | **$74.94** |
| Over 7.5 Ks (+375) | $733 | **$53.70** |
| Over 8.5 Ks (+750) | $504 | **$36.92** |
| Over 9.5 Ks (+1400) | $264 | **$19.34** |
| **Total** | | **$480.00** |

### Choosing a Subset (Optional Optimization)

If you want to reduce complexity or if Kalshi liquidity is thin, you can **pick only the 2-3 best edges** for a given pitcher rather than betting all lines. Prefer bets where:
- The gap between Sim Win Prob and Implied Prob is largest
- The Kelly fraction is highest
- Kalshi liquidity is sufficient (you can actually get filled)

---

## 5. Daily Exposure Limits

Beyond the per-pitcher cap, set these **hard limits**:

| Rule | Limit |
|------|-------|
| **Per-pitcher allocation** | Edge-weighted share of daily budget (see Section 4) |
| **Hard max per pitcher** | 12% of current bankroll (never exceeded, even with massive edges) |
| **Per-game cap** | 15% of current bankroll (both pitchers in a game combined) |
| **Daily total cap** | 25% of current bankroll (all bets combined) |
| **Minimum bet** | $5 (don't bother with sub-$5 bets) |

These limits ensure that even on a day where every single bet loses, you lose at most 25% of your bankroll. A 25% drawdown requires a 33% gain to recover — achievable within a week or two with consistent edges.

---

## 6. Dynamic Bankroll Recalculation

**Recalculate your bankroll every day before placing bets.** This is critical.

```
Today's Bankroll = Yesterday's Bankroll + Yesterday's Net P&L
```

This means:
- **After wins:** Your bet sizes naturally increase (compound growth)
- **After losses:** Your bet sizes naturally decrease (capital preservation)

This is the engine of geometric growth. By always betting a *percentage* of your current bankroll (not a fixed dollar amount), you can never go to zero but your bets scale with your success.

### Bankroll Checkpoints

| Bankroll Level | Action |
|---------------|--------|
| **$4,000+** (starting) | Normal operations — Half Kelly, 25% daily cap |
| **$3,200** (−20%) | Reduce to **Quarter-Kelly (0.25x)**. Reduce daily cap to 15%. |
| **$2,400** (−40%) | **Pause for 48 hours.** Re-evaluate model accuracy. If model is still performing, switch to **Eighth-Kelly (0.125x)**. |
| **$1,600** (−60%) | **Stop betting.** Either the model has lost its edge or variance has been extreme. Wait for model recalibration or fresh bankroll injection. |

---

## 7. Which Bets to Take (Filtering)

Not every positive-EV bet is worth taking. Apply these filters:

### 7.1 Minimum Edge Threshold

Only bet if:
```
Sim Win Prob − Implied Prob ≥ 8 percentage points
```

Why 8%? With Half-Kelly, edges below ~8% produce bet sizes that are marginal relative to effort and transaction friction. Your friend's data frequently shows 15-30%+ edges, so this filter won't eliminate many bets.

### 7.2 Minimum Expected ROI

Only bet if:
```
Expected ROI ≥ 5%
```

This is already satisfied by essentially all bets your friend sends, but it's a safety check.

### 7.3 Strikeouts Only

You've already noted this — only K over/unders are available on Kalshi. Filter out walks, outs recorded, and any other props before applying the sizing formula.

---

## 8. The Complete Daily Workflow

Every day when your friend sends the sheet:

```
1. FILTER: Keep only strikeout (K) over/under bets
2. UPDATE: Set current bankroll = prior bankroll + yesterday's P&L
3. CALCULATE: For each K bet:
   a. Convert American odds → b
   b. Set p = Sim Win Prob, q = 1 − p
   c. Full Kelly: f* = (b × p − q) / b
   d. Half Kelly: f = f* × 0.50
   e. Dollar amount = f × current bankroll
4. GROUP: Group bets by pitcher
5. ALLOCATE: Sum uncapped ½-Kelly per pitcher → compute each pitcher's share of the
   25% daily budget → cap any pitcher at 12% → redistribute overflow proportionally
6. SCALE: Within each pitcher, scale individual bets to fit their allocation
7. FILTER: Drop any bet sized below $5
8. PLACE: Execute on Kalshi
9. RECORD: Log every bet with date, pitcher, line, odds, amount, and result
```

---

## 9. Expected Performance

With a $4,000 bankroll, Half-Kelly sizing, 25% daily cap, and the edges shown in today's data (~20 pp average model edge), here are projections assuming ~100 betting days with qualifying K edges:

| Scenario | Avg Daily Growth | Season-End Bankroll | Total Return |
|----------|:---:|------------------:|:---:|
| **Conservative** (model is 30% less accurate) | ~2% | ~$29,000 | +625% |
| **Expected** (model performs as advertised) | ~3-4% | ~$77,000–$194,000 | +1,800–4,750% |
| **Optimistic** (model outperforms) | ~5% | ~$525,000+ | +13,000%+ |
| **Worst case** (model loses its edge early) | — | ~$2,400 (stopped by guardrails) | −40% |

> [!CAUTION]
> These projections assume the model's edges are real and persistent. Compound growth is exponential — small changes in daily growth rate create massive differences over 100+ days. The **single biggest risk** is that the model's win probabilities are overestimated. Half-Kelly with a 25% daily cap is aggressive; if the model underperforms, drawdowns of 25-30% will occur and you must stick to the system rather than panic.

---

## 10. Key Psychological Rules

1. **Never override the system.** If the math says bet $12, don't bet $50 because you "feel good" about a pitcher.
2. **Never chase losses.** A losing day is normal. The system automatically reduces bet sizes when the bankroll drops.
3. **Track everything.** Without a record, you can't evaluate whether the model's edge is real or fading.
4. **Trust the math over the ROI column.** A 186% expected ROI is exciting, but the Kelly system will correctly size it as a small bet because the probability is low.
5. **Remember: you are playing the season, not the day.** Any individual day's result is noise. The signal emerges over weeks and months.

---

## Appendix A: Quick-Reference Formulas

```
American Odds → b:
  Positive (+X):  b = X / 100
  Negative (−X):  b = 100 / |X|

Kelly:  f* = (b × p − q) / b

Half-Kelly:   f = f* × 0.50

Bet Amount:  $ = f × bankroll

Pitcher Allocation:
  1. Sum uncapped ½-Kelly per pitcher
  2. Each pitcher's share = their sum / grand total
  3. Allocation = share × 0.25 × bankroll
  4. Cap any pitcher at 0.12 × bankroll, redistribute overflow

Daily Cap:    max per day     = 0.25 × bankroll
Hard Max:     never exceed    = 0.12 × bankroll per pitcher
```

## Appendix B: Kalshi-Specific Notes

- Kalshi uses binary contracts ($0 or $1 settlement per contract)
- Contract price = market's implied probability (e.g., $0.59 contract = 59% implied)
- Your "bet size" = number of contracts × contract price
- Profit if correct = number of contracts × (1 − contract price)
- There is no traditional "odds" — you're buying/selling an event contract
- When converting your friend's American odds data to Kalshi contract pricing, the implied probability column maps directly to the contract price

## Appendix C: Glossary

| Term | Definition |
|------|-----------|
| **Bankroll** | Total capital dedicated to betting ($4,000 initially) |
| **Edge** | Sim Win Prob − Implied Prob; must be positive to bet |
| **Kelly Criterion** | Formula for optimal bet sizing given an edge |
| **Fractional Kelly** | Using a fraction (we use 0.50x) of Kelly to reduce volatility |
| **Correlated bets** | Bets whose outcomes are linked (e.g., same pitcher K lines) |
| **Drawdown** | Peak-to-trough decline in bankroll value |
| **Risk of Ruin** | Probability of losing entire bankroll |
| **Geometric growth** | Compound growth; grows faster over time as bankroll increases |
| **+EV** | Positive expected value; a bet with an edge |
