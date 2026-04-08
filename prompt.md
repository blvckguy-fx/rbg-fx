# TASK: Architect and Code a High-Frequency Forex Trading Bot (85% Reliability Target)

## 1. PROJECT SETUP & ENVIRONMENT
Initialize a new Python project in the current workspace with the following structure:
- /src 
  - /data_ingestion (Tick Data, News, Calendar)
  - /regime_detection (Market State Classifiers)
  - /ensemble_logic (Multi-Model Voting)
  - /execution (Order Management, Risk)
  - /infrastructure (Latency, VPS Configs)
- /notebooks (For Walk-Forward Analysis)
- /config (YAML files for pairs/settings)

## 2. MODULE 1: MARKET REGIME DETECTION ("THE BRAIN")
Create a class `MarketRegimeDetector` in `/src/regime_detection/`.

**Requirements:**
- Implement a Hidden Markov Model (HMM) or LSTM-based classifier to detect 4 states:
  1. Low Volatility Range (Quiet)
  2. High Volatility Range (Choppy)
  3. Bull/Bear Trend (Directional)
  4. Market Consolidation (Accumulation)

- **Input:** Sliding window of OHLC tick data (last 1000 ticks).
- **Output:** Regime label + Confidence Score (0.0 - 1.0).

- Implement a `StrategyRouter` that maps regimes to strategies:
  - Trending -&gt; Momentum/MACD Strategy
  - Ranging -&gt; Mean Reversion/Bollinger Bands Strategy
  - Consolidation -&gt; NO TRADE (Freeze)

## 3. MODULE 2: MULTI-MODEL ENSEMBLE LOGIC
Create a class `EnsembleEngine` in `/src/ensemble_logic/`.

**Sub-modules:**
A. **Technical Layer:**
   - Detect Pin Bars, Engulfing patterns using TA-Lib or custom logic.
   - Calculate RSI, Bollinger Band %B, and Fibonacci retracements.

B. **Sentiment Layer:**
   - Integrate NewsAPI or Bloomberg API.
   - Use HuggingFace `transformers` (FinBERT) to analyze sentiment of headlines.
   - Output: Sentiment Score (-1.0 to +1.0).

C. **Macro Layer:**
   - Scrape ForexFactory or use API for Economic Calendar.
   - Create a `NewsFilter` class that:
     - Detects "High Impact" events (Red News).
     - Sets a global flag `TRADING_HALT` 30 minutes before event.
     - Tightens Stop Losses to 0.3x ATR if in trade during warning period.

**Ensemble Voting Logic:**
- Each layer votes: Buy (1), Sell (-1), Neutral (0).
- Weighted average: Technical (50%), Sentiment (30%), Macro (20%).
- **Signal Confirmation:** Only execute if |Weighted Score| &gt; 0.75.

## 4. MODULE 3: ADVANCED PRICE ACTION & CONFLUENCE SCORING
Create `ConfluenceScorer` in `/src/ensemble_logic/`.

**Scoring Algorithm (1-10 Scale):**
- Price Action Pattern (Pin Bar/Engulfing): +3 points
- Support/Resistance Level Touch: +2 points
- Fibonacci 61.8% Retracement: +2 points
- SMA/EMA Confluence (21/50/200): +1 point
- Volume Spike (&gt;150% average): +2 points

**Execution Rule:**
- IF `ConfluenceScore &gt;= 8` AND `RegimeConfidence &gt; 0.8` AND `EnsembleVote != 0`:
  -&gt; PROCEED TO EXECUTION.
- ELSE: STAND DOWN.

## 5. MODULE 4: DYNAMIC RISK & SELF-HEALING
Create `RiskManager` in `/src/execution/`.

**Features:**
A. **Adaptive Position Sizing:**
   - Base Risk = 1.0% of Equity.
   - IF Regime == "Choppy": Risk = 0.5%.
   - IF Regime == "Strong Trend" AND Score == 10: Risk = 1.5%.

B. **Correlation Filter:**
   - Maintain a correlation matrix of major pairs (EUR/USD, GBP/USD, USD/CHF).
   - IF Correlation &gt; 0.9 between two active trades: 
     - Reduce position size of second trade by 50%.
     - Log warning: "Correlation Risk Detected."

C. **ATR-Based Trailing Stop:**
   - Calculate 14-period ATR.
   - Initial Stop: 1.5x ATR.
   - Trailing Stop: Move stop to Breakeven + 0.5x ATR once price moves 1x ATR in favor.
   - Update stop every tick.

## 6. MODULE 5: INFRASTRUCTURE & EXECUTION
Create `ExecutionEngine` in `/src/execution/`.

**Requirements:**
- Use `MetaTrader5` Python API for order execution, supporting login via account ID and password.
- Support the following brokers: VANTAGE, HEADWAY, QUOMAERKETS, and brokers listed at https://www.forexbrokers.com/guides/nigeria.
- Implement broker selection and authentication logic to connect to the user's MT5 account.
- Implement a scheduler or `while True` loop that checks price and market data every X seconds/minutes.
- **Latency Optimization:**
  - Implement async/await for non-blocking I/O.
  - Ensure order placement logic completes in <50ms.
  - (Note: For production, advise user to deploy on AWS EC2 in `us-east-1` or LD4/LD5 in London).

**Data Pipeline:**
- Use `polygon.io` or `dukascopy` for real tick data ingestion (not minute data).
- Implement a real tick ingestion layer in `/src/data_ingestion/`.
- Store in TimescaleDB or Parquet format for backtesting.

## 7. MODULE 6: VALIDATION & ANTI-OVERFITTING
Create `WalkForwardOptimizer` in `/notebooks/`.

**Process:**
- Split data into 2-year "Optimization" period and 1-year "Validation" period.
- Use Genetic Algorithms or Bayesian Optimization to tune hyperparameters on Period A.
- Test untouched on Period B.
- Metric: Profit Factor &gt; 1.5, Max Drawdown &lt; 10%, Win Rate &gt; 85%.

## 8. SAFETY & MONITORING
- Implement a `CircuitBreaker`: If 3 consecutive losses occur, halt trading for 1 hour.
- Logging: Use `loguru` to log every decision point (Regime, Score, Sentiment, Execution).
- Telegram/Discord Bot integration for real-time alerts on trades and errors.

## 9. DELIVERABLES
Provide the complete Python code for:
1. `MarketRegimeDetector` (HMM/LSTM implementation).
2. `EnsembleEngine` (with FinBERT sentiment analysis).
3. `ConfluenceScorer` (scoring algorithm).
4. `RiskManager` (ATR stops + Correlation filter).
5. `main.py` (The event loop that ties it all together).

**DO NOT use placeholder logic.** Implement actual algorithms using `scikit-learn`, `hmmlearn`, `transformers`, and `pandas_ta`.