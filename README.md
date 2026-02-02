# Reddit Sentiment Analyzer for Trading

A powerful tool to monitor Reddit sentiment for crypto and stock trading signals. Analyzes posts from key subreddits, calculates sentiment scores, and generates actionable trading signals.

## Features

- 🤖 **Multi-Subreddit Monitoring**: Tracks crypto (r/CryptoCurrency, r/Bitcoin, etc.) and stocks (r/wallstreetbets, r/stocks, etc.)
- 🧠 **AI-Powered Sentiment**: Multiple analyzer options (VADER, OpenAI GPT, Hybrid)
- 📊 **Signal Generation**: Generates BUY/SELL/HOLD signals based on aggregated sentiment
- 💾 **Persistent Storage**: SQLite/PostgreSQL database for historical analysis
- ⏰ **Scheduled Runs**: Automated analysis every X minutes
- 📈 **Sentiment Trends**: Track sentiment changes over time

## Quick Start

### 1. Installation

```bash
# Clone/navigate to project
cd reddit-sentiment

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Configuration

```bash
# Copy example environment file
cp .env.example .env

# Edit .env with your Reddit API credentials
# Get credentials from: https://www.reddit.com/prefs/apps
```

Your `.env` file should look like:
```
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USERNAME=optional_username
REDDIT_PASSWORD=optional_password
```

### 3. Run

```bash
# Single run (process once and exit)
python src/main.py run

# Start scheduler (runs every 5 minutes by default)
python src/main.py schedule

# View recent analyzed posts
python src/main.py recent

# View sentiment summary
python src/main.py summary
```

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Scheduler  │────▶│ Reddit Fetch │────▶│  Post Processor │
│ (5 min cron)│     │   (PRAW)     │     │ (dedup, filter) │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                  │
                          ┌───────────────────────┘
                          ▼
             ┌────────────────────────┐
             │   Sentiment Analyzer   │
             │  (VADER / OpenAI GPT)  │
             │  - Bullish/Bearish     │
             │  - Confidence score    │
             │  - Key topics          │
             └────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │  Database  │  │   Alerts   │  │  Signals   │
   │ (SQLite)   │  │ (Discord)  │  │ (Trading)  │
   └────────────┘  └────────────┘  └────────────┘
```

## Configuration Options

Edit `config.yaml` to customize:

```yaml
# How often to check Reddit (minutes)
scheduler:
  interval_minutes: 5

# Which model to use: vader, openai, or hybrid
sentiment:
  model: vader
  min_upvotes: 5
  
# Signal thresholds
signals:
  buy_threshold: 0.6      # Generate BUY at this sentiment
  sell_threshold: -0.6    # Generate SELL at this sentiment
  min_posts_for_signal: 10

# Subreddits to monitor
subreddits:
  - name: CryptoCurrency
    focus: crypto
    weight: 1.0
  - name: wallstreetbets
    focus: stocks
    weight: 1.0
```

## Sentiment Models

### VADER (Default)
- **Pros**: Fast, free, no API calls, works offline
- **Cons**: Less nuanced, may miss financial context
- **Best for**: High-frequency monitoring, cost-conscious users

### OpenAI GPT
- **Pros**: Highly accurate, understands context, identifies specific tickers
- **Cons**: Requires API key, costs money, slower
- **Best for**: Higher-quality signals, lower-frequency analysis

### Hybrid (VADER + OpenAI)
- Uses VADER for quick screening
- Uses OpenAI for high-engagement posts or ambiguous sentiment
- Best balance of speed and accuracy

## CLI Commands

```bash
# Run single analysis cycle
python src/main.py run

# Start continuous scheduler
python src/main.py schedule

# View recent posts
python src/main.py recent
python src/main.py recent --focus crypto --limit 50
python src/main.py recent --classification bullish

# View sentiment summary
python src/main.py summary
python src/main.py summary --hours 48
```

## Database Schema

### reddit_posts
- Stores all fetched Reddit posts with metadata

### sentiment_analysis
- Sentiment scores for each post
- Model used, confidence, classification

### trading_signals
- Generated BUY/SELL/HOLD signals
- Includes reasoning and supporting data

### aggregated_sentiment
- Hourly aggregated metrics by focus area

## Trading Signal Logic

Signals are generated based on:
1. **Aggregated Sentiment**: Weighted average of recent posts (by upvotes × confidence)
2. **Post Volume**: Minimum posts required for valid signal
3. **Thresholds**: Configurable buy/sell thresholds
4. **Cooldown**: Prevents signal spam (default: 30 min between same signals)

Signal Strength:
- **Strong**: |sentiment| ≥ 0.8
- **Moderate**: |sentiment| ≥ 0.5
- **Weak**: |sentiment| < 0.5

## Future Enhancements

- [ ] Web dashboard for visualization
- [ ] Integration with trading APIs (Alpaca, Binance)
- [ ] Backtesting framework
- [ ] Machine learning model training on historical data
- [ ] Multi-language support
- [ ] Sentiment correlation with price data

## License

MIT
