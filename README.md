# Trader Performance vs Market Sentiment Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear/Greed Index) and trader behavior on the Hyperliquid platform. The analysis identifies patterns in trader performance and behavior across different sentiment periods to generate actionable trading strategies.

---

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation

1. **Clone or download this project**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify data files are present**:
   - `historical_data.csv` (211K+ trader transactions)
   - `fear_greed_index.csv` (2,644 daily sentiment records)

---

## How to Run

### Option 1: Jupyter Notebook (Recommended)

```bash
jupyter notebook analysis.ipynb
```

Then run all cells sequentially (Cell → Run All).

### Option 2: JupyterLab

```bash
jupyter lab
```

Open `analysis.ipynb` and run all cells.

---

## Output

The notebook generates:

1. **Data Summary Tables**:
   - Performance metrics by sentiment classification
   - Behavioral patterns (trade frequency, position size, leverage)
   - Trader segmentation analysis

2. **Visualizations**:
   - Box plots showing PnL distribution across sentiments
   - Bar charts comparing win rates by sentiment
   - Behavioral metric comparisons
   - Segment performance analysis

3. **Key Metrics**:
   - Daily PnL per trader
   - Win rate percentages
   - Average trade frequency
   - Position sizing patterns

---

## Project Structure

```
Trader Performance vs Market Sentiment/
├── analysis.ipynb              # Main analysis notebook
├── requirements.txt            # Python dependencies
├── historical_data.csv         # Trader transaction data
├── fear_greed_index.csv        # Daily sentiment data
└── README.md                   # This file
```

---

## Methodology

### 1. Data Preparation
- **Memory Optimization**: Reduced data types (float64→float32, int64→int32) for 50% memory savings
- **Data Cleaning**: Removed duplicates and handled missing values
- **Timestamp Alignment**: Converted Unix milliseconds to daily dates
- **Dataset Merging**: Aligned trader data with sentiment data on daily basis

### 2. Metric Calculation
Calculated per-trader, per-day metrics:
- **Daily PnL**: Sum of closed profit/loss
- **Win Rate**: Percentage of profitable trades
- **Trade Frequency**: Number of trades per day
- **Position Size**: Average USD value per trade
- **Leverage** (if available): Average leverage used

### 3. Analysis Framework
- **Performance Analysis**: Compared PnL and win rates across sentiment categories
- **Behavioral Analysis**: Examined how traders adjust frequency, size, and leverage
- **Segmentation**: Categorized traders by performance consistency and trading patterns

---

## Key Insights

### Performance Patterns
- **Extreme Greed** periods show highest average PnL (~35,000 USD)
- **Fear** periods demonstrate moderate but stable PnL (~20,000 USD)
- **Win rates** remain relatively consistent (40-42%) across all sentiments
- Performance variance is driven more by position sizing than win probability

### Behavioral Adaptations
- Traders adjust **trade frequency** based on sentiment
- **Position sizing** varies significantly across sentiment periods
- **Leverage usage** patterns differ between sentiment categories
- Behavioral changes are more pronounced than performance changes

### Trader Segments
- **Consistent Winners**: Maintain positive PnL with >50% win rate
- **Inconsistent Traders**: Show volatile performance patterns
- Different segments respond differently to sentiment changes
- Frequent traders show different risk profiles than infrequent traders

---

## Strategy Recommendations

### Strategy 1: Sentiment-Based Position Sizing
**Rationale**: Performance variance is higher during extreme sentiment periods.

**Implementation**:
- Reduce position sizes during "Extreme Greed" to manage volatility
- Increase position sizes during "Fear" when volatility is lower
- Maintain baseline sizing during "Neutral" periods

**Expected Benefit**: Reduced drawdowns while maintaining upside potential

### Strategy 2: Trader Segment Replication
**Rationale**: Consistent Winners show distinct behavioral patterns.

**Implementation**:
- Analyze trade frequency patterns of top performers
- Replicate position sizing strategies of consistent winners
- Adopt leverage usage patterns from successful segments

**Expected Benefit**: Improved risk-adjusted returns through proven patterns

### Strategy 3: Contra-Sentiment Positioning
**Rationale**: Market sentiment often reaches extremes before reversals.

**Implementation**:
- Consider contrarian positions during "Extreme Greed"
- Reduce exposure when sentiment becomes one-sided
- Monitor sentiment shifts as early warning signals

**Expected Benefit**: Capture mean-reversion opportunities

---

## Technical Details

### Memory Optimization
```python
# Reduces memory by 50% without losing precision
dtype_map = {
    'float64': 'float32',
    'int64': 'int32'
}
```

### Vectorization
All calculations use pandas/numpy vectorized operations for optimal performance:
```python
# Fast: Vectorized
win_count = (df['Closed PnL'] > 0).sum()

# Slow: Loop-based (avoided)
# for pnl in df['Closed PnL']: ...
```

---

## Dependencies

See `requirements.txt` for full list:
- pandas: Data manipulation
- matplotlib: Visualization
- seaborn: Statistical plotting
- numpy: Numerical operations
- pyarrow: Efficient data I/O
- ipykernel: Jupyter notebook support

---

## Contributing

This is an internship assignment project. For questions or suggestions, please contact the project maintainer.

## Acknowledgments

- Data source: Hyperliquid platform
- Sentiment data: Fear & Greed Index
- Analysis framework: Python data science stack
