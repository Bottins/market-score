# Market Score

**An AI-powered financial research platform** that analyzes ~100 tickers per run, calculates comprehensive quantitative metrics, aggregates news context, and generates structured analysis using OpenAI's LLM technology with batch API optimization.

Market Score is an open-source financial research platform designed for scalability, reproducibility, and production deployment. The system features a clear data pipeline architecture spanning market data acquisition, quantitative metrics computation, news aggregation, and AI-powered synthesis, all exposed through a modern FastAPI backend and React web application.

---

## Key Features

### Quantitative Analysis Engine
- **Multi-horizon returns calculation** (1D, 5D, 1M, 3M, 6M, 1Y)
- **Advanced risk metrics**: Sharpe ratio, Sortino ratio, maximum drawdown
- **Technical indicators**: RSI, moving averages (20/50/200-day), momentum indicators
- **Market correlation analysis**: Beta calculation and correlation with benchmark (SPY)
- **Volume analytics**: relative volume, average volume, volume trends
- **Price pattern detection**: breakout detection, volatility compression analysis
- **Distance from extremes**: proximity to 52-week high/low

### AI-Powered Research
- **OpenAI LLM integration** with GPT-4 and GPT-4o-mini models
- **Batch API optimization** with 24-hour completion window (50% cost reduction)
- **Structured JSON output** with Pydantic validation
- **Multi-stage analysis pipeline**: individual ticker analysis + weekly market summary
- **News sentiment scoring** and context aggregation
- **Web search integration** for deep research mode using OpenAI's Responses API

### Production-Ready Architecture
- **FastAPI backend** with comprehensive REST API
- **React + TypeScript frontend** with Vite build system
- **Modular design** with clear separation of concerns
- **Local caching** for market data and news (reduces API calls)
- **Environment-based configuration** with `.env` file support
- **Fallback mechanisms** for offline/dry-run mode
- **JSON schema validation** ensuring data consistency
- **Date-stamped outputs** for historical tracking

### Financial Data Pipeline
- **Yahoo Finance integration** via `yfinance` for OHLCV data and fundamentals
- **Configurable universe**: ~100 tickers with extensible metadata (sector, industry, peers)
- **News aggregation** with primary provider (yfinance) and pluggable fallback system
- **30-day news window** with configurable article limits
- **Benchmark comparison** against market indices (default: SPY)

---

## Project Philosophy

### Open Source & Transparency
- **Readable, maintainable code** with explicit configuration
- **Separate backend and frontend** for independent scaling
- **Structured JSON outputs** enabling API integration and dashboard reuse
- **Public repository ready**: code, schemas, and documentation are shareable while API keys, cache, and generated outputs remain local

### Security First
- **Never commit `.env`**: Contains sensitive credentials like `MARKET_SCORE_OPENAI_API_KEY`
- **Use `.env.example`** as a public template
- **Pre-commit verification**: Always check `git status --ignored` to ensure `.env`, `.claude`, `.venv`, `node_modules`, and generated outputs are properly ignored

### Reproducible Research
- **Clear pipeline stages**: data → metrics → news → LLM analysis
- **Date-stamped runs**: All outputs saved in `backend/data/outputs/YYYY-MM-DD/`
- **Deterministic fallback**: System fully operational without API keys in dry-run mode
- **Schema-driven validation**: Consistent data structures across all outputs

---

## Technical Architecture

### Project Structure

```
market-score/
├── backend/
│   ├── config/
│   │   ├── tickers.json                    # Universe of ~100 tickers with metadata
│   │   ├── pipeline_config.json            # Pipeline configuration
│   │   └── schemas/
│   │       ├── ticker_analysis.schema.json # Individual ticker output schema
│   │       └── weekly_summary.schema.json  # Weekly summary output schema
│   ├── data/
│   │   ├── raw/                            # Downloaded market data (cached)
│   │   ├── processed/                      # Computed metrics and news context
│   │   └── outputs/                        # Date-stamped analysis results
│   │       └── YYYY-MM-DD/
│   │           ├── AAPL.json
│   │           ├── MSFT.json
│   │           └── weekly_summary.json
│   ├── scripts/
│   │   ├── run_all.py                      # Complete pipeline execution
│   │   ├── run_market_data.py              # Market data download
│   │   ├── run_metrics.py                  # Quantitative metrics calculation
│   │   ├── run_news_context.py             # News aggregation
│   │   ├── run_llm_ticker_analysis.py      # Individual ticker LLM analysis
│   │   ├── run_weekly_summary.py           # Market-wide summary generation
│   │   ├── run_single_ticker.py            # Single ticker analysis
│   │   ├── run_api.py                      # FastAPI server
│   │   ├── export_schemas.py               # JSON schema export utility
│   │   └── sync_openai_batches.py          # Batch job monitoring and download
│   ├── src/
│   │   ├── api/                            # FastAPI endpoints and models
│   │   ├── config/                         # Configuration management
│   │   ├── llm/                            # OpenAI integration (batch + direct)
│   │   ├── market_data/                    # Yahoo Finance data provider
│   │   ├── metrics/                        # Quantitative metrics computation
│   │   ├── news/                           # News aggregation with fallback
│   │   ├── pipelines/                      # Pipeline orchestration
│   │   ├── portfolio/                      # Portfolio construction logic
│   │   ├── storage/                        # Data persistence layer
│   │   ├── tickers/                        # Ticker universe management
│   │   └── utils/                          # Shared utilities
│   └── tests/                              # Unit and integration tests
├── webapp/
│   └── src/
│       ├── components/                     # Reusable UI components
│       ├── pages/                          # Page-level components
│       ├── services/                       # API client
│       └── types/                          # TypeScript type definitions
├── .env.example                            # Environment variables template
└── README.md                               # This file
```

### Technology Stack

**Backend**
- **Python 3.11+** with type hints and Pydantic validation
- **FastAPI 0.115+** for high-performance REST API
- **OpenAI SDK 1.52+** with batch API support
- **yfinance 0.2.50+** for market data
- **Pandas 2.2+** and NumPy 1.26+ for data processing
- **Uvicorn** ASGI server
- **Tenacity** for retry logic and resilience

**Frontend**
- **React 18.3** with TypeScript
- **Vite 7.3** for fast development and optimized builds
- **React Router 6.27** for navigation
- **Recharts 2.13** for price history visualization

**Data Validation**
- **Pydantic 2.9+** for runtime validation
- **JSON Schema** for API contract enforcement
- **Type-safe** data models throughout

---

## Getting Started

### Prerequisites

- **Python 3.11+** (backend)
- **Node.js 18+** (frontend)
- **OpenAI API key** (optional for dry-run mode)

### Backend Setup

```bash
cd "market-score/backend"

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Configuration

```bash
cd "market-score"
copy .env.example .env  # Windows
# cp .env.example .env  # macOS/Linux
```

**Key Configuration Variables:**

| Variable | Description | Default |
|----------|-------------|---------|
| `MARKET_SCORE_OPENAI_API_KEY` | OpenAI API key for LLM analysis | `sk-...` |
| `MARKET_SCORE_DRY_RUN` | Use deterministic fallback without remote LLM calls | `true` |
| `MARKET_SCORE_OPENAI_USE_BATCH` | Enable batch API (50% cost reduction) | `true` |
| `MARKET_SCORE_OPENAI_COMPLETION_WINDOW` | Batch completion window | `24h` |
| `MARKET_SCORE_OPENAI_MODEL_TICKER` | Model for ticker analysis | `gpt-4o-mini` |
| `MARKET_SCORE_OPENAI_MODEL_WEEKLY` | Model for weekly summary | `gpt-4o-mini` |
| `MARKET_SCORE_OPENAI_MODEL_NEWS` | Model for news research | `gpt-4o-mini` |
| `MARKET_SCORE_BENCHMARK_SYMBOL` | Market benchmark for correlation | `SPY` |
| `MARKET_SCORE_RISK_FREE_RATE_ANNUAL` | Annual risk-free rate for Sharpe/Sortino | `0.02` |
| `MARKET_SCORE_MAX_TICKERS_PER_RUN` | Maximum tickers to analyze per run | `100` |
| `MARKET_SCORE_NEWS_WINDOW_DAYS` | News lookback period | `30` |

### Export JSON Schemas

JSON schemas are already included in the repository. To regenerate:

```bash
cd "market-score/backend"
python scripts/export_schemas.py
```

This generates:
- `backend/config/schemas/ticker_analysis.schema.json`
- `backend/config/schemas/weekly_summary.schema.json`

---

## Running the Pipeline

### Complete Pipeline Execution

**Dry-run mode** (local fallback, no API calls):
```bash
cd "market-score/backend"
python scripts/run_all.py
```

**Live mode with OpenAI batch API**:
```bash
python scripts/run_all.py --live
```

**Live mode with immediate results** (no 24h batch queue):
```bash
python scripts/run_all.py --live-no-batch --symbols AAPL,MSFT,NVDA
```

**Deep research mode** (web search + sentiment analysis):
```bash
python scripts/run_all.py --live-no-batch --openai-news-research --symbols NVDA,AMZN
```

**Advanced: Custom news research model**:
```bash
python scripts/run_all.py --live-no-batch --openai-news-model o4-mini-deep-research --symbols TSLA,META
```

**Pipeline execution flow:**
1. Download market data (OHLCV + fundamentals)
2. Calculate quantitative metrics
3. Aggregate news context
4. Generate LLM analysis (per ticker)
5. Create weekly market summary

### Execution Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| **Dry-run** | Local deterministic fallback | Testing, development without API costs |
| **Live** | OpenAI batch API with 24h window | Production runs with 50% cost savings |
| **Live no-batch** | OpenAI direct API (synchronous) | Immediate results, standard pricing |
| **OpenAI news research** | AI-powered web search for news | Enhanced news context and sentiment |
| **Deep research** | Advanced models with web search | Maximum research depth |

### Individual Pipeline Stages

Execute pipeline stages independently:

```bash
# 1. Download market data (3-year history)
python scripts/run_market_data.py --period 3y

# 2. Calculate quantitative metrics
python scripts/run_metrics.py

# 3. Aggregate news context
python scripts/run_news_context.py

# 4. Generate LLM ticker analysis
python scripts/run_llm_ticker_analysis.py --live

# 5. Create weekly summary
python scripts/run_weekly_summary.py
```

### Single Ticker Analysis

```bash
python scripts/run_single_ticker.py AAPL --live
```

### Monitoring OpenAI Batch Jobs

When using batch API, jobs are queued for up to 24 hours. Monitor status:

```bash
# List pending batches
python scripts/sync_openai_batches.py --list-only

# Check status and download completed batches
python scripts/sync_openai_batches.py

# Filter by specific run date
python scripts/sync_openai_batches.py --run-date 2026-03-17
```

**Batch registry:** `backend/data/processed/openai_batches_registry.json`

The sync script will:
- Check OpenAI for batch status updates
- Download completed batch results
- Parse and validate JSON outputs
- Regenerate `weekly_summary.json` with updated data
- Display failure messages for any failed requests

---

## Data Outputs

### Output Structure

All analysis runs are saved in date-stamped directories:

```
backend/data/outputs/YYYY-MM-DD/
├── AAPL.json                 # Individual ticker analysis
├── MSFT.json
├── NVDA.json
├── ... (up to 100 tickers)
└── weekly_summary.json       # Market-wide summary
```

### Ticker Analysis Schema

Each ticker JSON file contains:

```json
{
  "ticker": "AAPL",
  "company_name": "Apple Inc.",
  "sector": "Technology",
  "industry": "Consumer Electronics",

  "quant_summary": "Technical analysis summary...",
  "qualitative_summary": "Fundamental and news-based analysis...",

  "key_positive_factors": ["Strong revenue growth", "Market leadership"],
  "key_negative_factors": ["Regulatory risks", "Supply chain concerns"],

  "news_sentiment_score": 72.5,
  "risk_score": 35.0,
  "benefit_score": 85.0,
  "confidence_score": 78.0,

  "investment_view": "Bullish",
  "time_horizon": "Medium-term (3-6 months)",
  "monitoring_triggers": ["Earnings report", "Product launch"],
  "short_advice": "Consider accumulation on dips...",

  "sources_used": ["Company news", "Analyst reports", "Market data"],

  "quant_metrics": {
    "return_1d": 0.015,
    "return_5d": 0.032,
    "return_1m": 0.087,
    "volatility_30d": 0.245,
    "sharpe_ratio": 1.42,
    "sortino_ratio": 1.89,
    "max_drawdown": -0.187,
    "beta": 1.08,
    "rsi_14": 58.3,
    "ma_20": 175.32,
    "ma_50": 172.45,
    "ma_200": 168.90
  },

  "fundamentals": {
    "market_cap": 2850000000000,
    "pe_ratio": 28.5,
    "dividend_yield": 0.005
  },

  "price_history": [
    {"date": "2023-03-17", "open": 170.5, "high": 172.3, "low": 169.8, "close": 171.9, "volume": 58392100},
    ...
  ],

  "timestamp": "2026-03-17T14:32:15Z"
}
```

### Weekly Summary Schema

The weekly summary provides market-wide insights:

```json
{
  "week_ending": "2026-03-17",
  "top_recommendations": [
    {"ticker": "NVDA", "score": 92.5, "rationale": "Strong AI momentum"},
    {"ticker": "MSFT", "score": 88.3, "rationale": "Cloud growth acceleration"}
  ],
  "sector_analysis": {
    "Technology": {"score": 85, "outlook": "Positive"},
    "Healthcare": {"score": 72, "outlook": "Neutral"}
  },
  "macro_themes": ["AI adoption", "Fed policy normalization"],
  "market_sentiment": "Cautiously optimistic",
  "risk_factors": ["Geopolitical tensions", "Inflation persistence"]
}
```

---

## API Reference

### Starting the API Server

```bash
cd "market-score/backend"
python scripts/run_api.py --host 0.0.0.0 --port 8000 --reload
```

**API Documentation:** `http://localhost:8000/docs` (Swagger UI)

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/runs/latest` | Retrieve latest analysis run date |
| `GET` | `/api/runs` | List all available analysis run dates |
| `GET` | `/api/tickers` | Get all analyzed tickers for latest run |
| `GET` | `/api/ticker/{symbol}` | Retrieve detailed analysis for specific ticker |
| `GET` | `/api/weekly-summary/latest` | Get latest weekly market summary |
| `POST` | `/api/run-analysis` | Trigger full pipeline execution |
| `POST` | `/api/run-single-ticker/{symbol}` | Trigger single ticker analysis |

### Example API Usage

```bash
# Get latest run date
curl http://localhost:8000/api/runs/latest

# Get all tickers from latest run
curl http://localhost:8000/api/tickers

# Get specific ticker analysis
curl http://localhost:8000/api/ticker/AAPL

# Get weekly summary
curl http://localhost:8000/api/weekly-summary/latest

# Trigger full analysis
curl -X POST http://localhost:8000/api/run-analysis

# Analyze single ticker
curl -X POST http://localhost:8000/api/run-single-ticker/TSLA
```

---

## Web Application

### Frontend Setup

```bash
cd "market-score/webapp"

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

**Default configuration:** Frontend connects to `http://localhost:8000` (configurable via `VITE_API_BASE_URL` in `.env`)

### Web App Features

**Homepage**
- Top-performing tickers of the week
- Sector performance heatmap
- Market sentiment indicator

**Ranking Dashboard**
- Complete ticker rankings with sortable columns
- Sector filtering
- Multi-metric comparison (risk, benefit, confidence scores)

**Best Basket View**
- AI-recommended portfolio composition
- Diversification analysis
- Risk-adjusted allocation

**Macro Themes & Watchlist**
- Market-wide trend identification
- Key events and catalysts
- Custom watchlist management

**Ticker Detail Page**
- Comprehensive analysis with quantitative and qualitative summaries
- Investment view and time horizon
- Key positive/negative factors
- Monitoring triggers and actionable advice
- News sources and sentiment
- **Interactive price chart** (Recharts) with technical indicators
- Historical performance visualization

**Search Functionality**
- Real-time ticker search
- Symbol and company name matching
- Quick navigation to detailed analysis

---

## Advanced Features

### OpenAI Batch API Integration

**Architecture:** `backend/src/llm/batch.py` + `backend/src/llm/pipeline.py`

**Batch Processing Flow:**
1. **Construct JSONL batch file** containing all ticker analysis requests
2. **Upload to OpenAI** via Files API
3. **Create batch job** with `/v1/chat/completions` endpoint
4. **Set completion window** (default: 24h) for 50% cost reduction
5. **Optional polling** for job status updates
6. **Parse and validate** JSON outputs with Pydantic schemas
7. **Automatic fallback** to local deterministic analysis if batch unavailable

**Cost Optimization:**
- 24-hour batch window: **50% discount** vs standard API pricing
- Configurable token budgets to control costs
- Batch processing for ~100 tickers simultaneously

**Monitoring batches:**
```bash
# List all pending batches
python scripts/sync_openai_batches.py --list-only

# Download completed results
python scripts/sync_openai_batches.py
```

### News Research Modes

**Standard Mode (yfinance provider):**
- Company-specific news from Yahoo Finance
- Sector-wide news aggregation
- Structured output with title, source, summary, URL
- Local caching for repeated runs

**OpenAI Deep Research Mode:**
- Web search capability via OpenAI Responses API
- AI-powered news summarization and sentiment analysis
- Custom model selection (GPT-4, o4-mini-deep-research)
- Automatic fallback to local provider on failure

**Configuration:**
```bash
# Environment variables
MARKET_SCORE_OPENAI_NEWS_MAX_OUTPUT_TOKENS=8000
MARKET_SCORE_OPENAI_NEWS_SEARCH_CONTEXT_SIZE=high
MARKET_SCORE_OPENAI_NEWS_WORKERS=5  # Parallel processing
```

### Model Selection

**Recommended Models:**

| Use Case | Model | Configuration Variable | Notes |
|----------|-------|------------------------|-------|
| Ticker analysis (batch) | `gpt-4o-mini` | `MARKET_SCORE_OPENAI_MODEL_TICKER` | Cost-effective, fast |
| Ticker analysis (quality) | `gpt-4o` | `MARKET_SCORE_OPENAI_MODEL_TICKER` | Higher quality analysis |
| Weekly summary | `gpt-4o-mini` | `MARKET_SCORE_OPENAI_MODEL_WEEKLY` | Sufficient for aggregation |
| News research (standard) | `gpt-4o-mini` | `MARKET_SCORE_OPENAI_MODEL_NEWS` | Default for web search |
| News research (deep) | `o4-mini-deep-research` | `--openai-news-model` flag | Requires `search_context_size=medium` |

### Extending the Ticker Universe

**Add tickers:** Edit `backend/config/tickers.json`

```json
{
  "symbol": "TSLA",
  "company_name": "Tesla, Inc.",
  "sector": "Consumer Cyclical",
  "industry": "Auto Manufacturers",
  "market": "NASDAQ",
  "peers": ["F", "GM", "RIVN"]
}
```

**Metadata fields:**
- `symbol`: Ticker symbol (required)
- `company_name`: Full company name (required)
- `sector`: Sector classification (required)
- `industry`: Industry classification (optional)
- `market`: Exchange listing (optional)
- `peers`: Array of comparable tickers (optional)

**After updating:** Run full pipeline to analyze new tickers

---

## Quantitative Metrics Reference

### Returns
- **1-day, 5-day, 1-month, 3-month, 6-month, 1-year returns**
- Calculated as percentage change from period start to current price

### Risk-Adjusted Performance
- **Sharpe Ratio**: (Return - Risk-free rate) / Volatility
- **Sortino Ratio**: (Return - Risk-free rate) / Downside volatility
- **Maximum Drawdown**: Largest peak-to-trough decline over period

### Market Correlation
- **Beta**: Sensitivity to market movements (vs SPY)
- **Correlation**: Statistical correlation with benchmark

### Technical Indicators
- **RSI (14-period)**: Relative Strength Index for overbought/oversold conditions
- **Moving Averages**: 20-day, 50-day, 200-day SMAs
- **Distance from 52-week high/low**: Percentage distance from extremes
- **Momentum**: Rate of price change

### Volume Analysis
- **Average volume**: 30-day average trading volume
- **Relative volume**: Current volume vs historical average
- **Volume trend**: Increasing/decreasing volume patterns

### Volatility
- **30-day rolling volatility**: Annualized standard deviation
- **Volatility compression**: Periods of unusually low volatility
- **Breakout detection**: Price moves beyond volatility bands

### Fundamentals (from yfinance)
- **Market capitalization**
- **P/E ratio** (Price-to-Earnings)
- **Dividend yield**
- **Book value**
- **EPS** (Earnings per share)

---

## Testing

```bash
cd "market-score/backend"

# Run all tests
pytest

# Run with minimal output
pytest -q

# Run specific test file
pytest tests/test_metrics.py

# Run with coverage
pytest --cov=src --cov-report=html
```

**Test coverage includes:**
- Market data download and caching
- Metrics calculation accuracy
- News aggregation with fallback
- LLM pipeline integration
- API endpoint validation
- Schema validation

---

## Troubleshooting

### OpenAI News Research: "No JSON object found in model output"

**Cause:** Model returned incomplete response (status: `incomplete`)

**Solutions:**
1. Increase token budget: Set `MARKET_SCORE_OPENAI_NEWS_MAX_OUTPUT_TOKENS=8000` in `.env`
2. System uses automatic fallback to local news provider
3. Check `provider_mode` and `openai_errors` in output JSON for details

### Deep Research Models: "Only support search_context_size 'medium'"

**Status:** Auto-resolved

**Explanation:** Deep research models (`o4-mini-deep-research`) automatically use `search_context_size=medium` as required by OpenAI API.

### Direct Mode: "No JSON object found in model output"

**Cause:** Model returned truncated or empty response

**Solutions:**
1. System now uses structured output (`json_schema` strict mode) for reliability
2. Verify model supports structured output
3. Increase `MARKET_SCORE_OPENAI_TICKER_MAX_COMPLETION_TOKENS` (default: 1500)

### Batch Job Not Completing

**Symptoms:** Batch stuck in "processing" state

**Solutions:**
1. Check batch status: `python scripts/sync_openai_batches.py --list-only`
2. Review OpenAI dashboard for API issues
3. Use `--live-no-batch` for immediate results
4. Check `openai_batches_registry.json` for failure messages

### Market Data Download Failures

**Symptoms:** Missing price data or fundamentals

**Solutions:**
1. Verify ticker symbols in `tickers.json` are valid
2. Check Yahoo Finance API availability
3. Review logs for specific error messages
4. Local cache in `backend/data/raw/` may need clearing

### Frontend Not Connecting to Backend

**Symptoms:** API calls failing in web app

**Solutions:**
1. Verify backend is running: `python scripts/run_api.py`
2. Check `VITE_API_BASE_URL` in `.env` matches backend URL
3. Ensure CORS is properly configured in FastAPI
4. Check browser console for specific error messages

---

## Future Enhancements

The architecture is designed to support:

### Scalability
- **Expanded universe**: Beyond 100 tickers (no hard limits)
- **Alternative data sources**: Bloomberg, Refinitiv, Alpha Vantage integration
- **Multi-asset class support**: Options, futures, forex, crypto

### Advanced Analytics
- **Custom metrics**: User-defined quantitative indicators
- **Factor models**: Fama-French, momentum, value factors
- **Sentiment analysis**: NLP on earnings calls, social media
- **Alternative data**: Satellite imagery, credit card data, web traffic

### LLM Capabilities
- **Multi-model ensemble**: Combine outputs from GPT-4, Claude, Gemini
- **Fine-tuned models**: Domain-specific financial analysis models
- **RAG integration**: Retrieval-augmented generation with financial databases
- **Streaming responses**: Real-time analysis updates

### Automation
- **Scheduled batch runs**: Weekly/daily automated analysis
- **Alert system**: Email/SMS notifications for trigger events
- **Auto-rebalancing**: Algorithmic portfolio adjustment
- **CI/CD integration**: Automated testing and deployment

### Risk Management
- **Portfolio-level risk**: VaR, CVaR, stress testing
- **Correlation analysis**: Multi-asset correlation matrices
- **Scenario modeling**: What-if analysis and sensitivity testing
- **Risk profiling**: User-specific risk tolerance matching

### User Experience
- **Custom dashboards**: Drag-and-drop widget customization
- **Backtesting**: Historical performance simulation
- **Paper trading**: Simulated portfolio tracking
- **Mobile app**: iOS/Android native applications

---

## Security Best Practices

### API Key Management
- **Never commit `.env` files** to version control
- **Use environment variables** for all sensitive credentials
- **Rotate API keys** periodically
- **Implement rate limiting** on production APIs
- **Use `.env.example`** as template for onboarding

### Data Privacy
- **Generated outputs** (ticker analysis, summaries) are local only
- **Market data cache** excluded from repository
- **User data** never shared with external services
- **Logs** sanitized to remove sensitive information

### Deployment Security
- **HTTPS only** for production deployments
- **Authentication** required for API endpoints (implement JWT/OAuth)
- **Input validation** on all user-provided data
- **CORS configuration** restricted to known origins
- **Dependency scanning** for vulnerability detection

---

## Contributing

This project is designed for portfolio/CV demonstration. If you'd like to extend or adapt the codebase:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** with clear commit messages
4. **Add tests** for new functionality
5. **Ensure all tests pass**: `pytest`
6. **Update documentation** as needed
7. **Submit a pull request** with detailed description

---

## License

This project is open source. Please check the repository for license details.

---

## Acknowledgments

**Technology Stack:**
- **OpenAI** for GPT models and batch API
- **Yahoo Finance** for market data via `yfinance`
- **FastAPI** framework for high-performance APIs
- **React** and **Vite** for modern web development
- **Pydantic** for robust data validation

**Methodology:**
- Modern portfolio theory and quantitative finance principles
- Technical analysis indicators and pattern recognition
- Natural language processing for sentiment analysis
- AI-powered synthesis of quantitative and qualitative factors

---

## Contact & Support

For questions, issues, or collaboration opportunities:

- **GitHub Issues**: Use for bug reports and feature requests
- **Documentation**: Comprehensive inline code documentation available
- **API Docs**: Interactive Swagger UI at `/docs` endpoint

---

## Quick Reference

### Common Commands

```bash
# Backend setup
cd "market-score/backend"
python -m venv .venv
.venv\Scripts\Activate.ps1  # Windows
pip install -r requirements.txt

# Run full pipeline (dry-run)
python scripts/run_all.py

# Run with OpenAI (live mode)
python scripts/run_all.py --live

# Run immediate analysis (no batch)
python scripts/run_all.py --live-no-batch --symbols AAPL,MSFT

# Monitor batch jobs
python scripts/sync_openai_batches.py

# Start API server
python scripts/run_api.py --host 0.0.0.0 --port 8000 --reload

# Frontend setup
cd "market-score/webapp"
npm install
npm run dev

# Run tests
cd "market-score/backend"
pytest -q
```

### Key Files

- **Configuration**: `backend/config/tickers.json`, `backend/config/pipeline_config.json`
- **Environment**: `.env` (local, not committed), `.env.example` (template)
- **Schemas**: `backend/config/schemas/*.schema.json`
- **Outputs**: `backend/data/outputs/YYYY-MM-DD/*.json`
- **Batch Registry**: `backend/data/processed/openai_batches_registry.json`

---

**Built with precision. Powered by AI. Designed for production.**
