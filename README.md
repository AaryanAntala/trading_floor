#  Trading Floor

An autonomous, multi-agent AI trading system where four AI-powered traders independently research markets, make investment decisions, and execute simulated trades — all orchestrated via the **Model Context Protocol (MCP)**.

Each trader runs on a configurable LLM (GPT, Gemini, DeepSeek, Grok) and alternates between **active trading** and **portfolio rebalancing** on a configurable schedule.

---

##  Agentic Architecture

The system uses a **hierarchical multi-agent design**. Each Trader agent has a Researcher sub-agent available as a tool. The Trader delegates research tasks downward, then acts on the findings independently.

```mermaid
graph TD
    subgraph TradingFloor ["🏛️ Trading Floor (Scheduler)"]
        TF["trading_floor.py\n run every N minutes"]
    end

    subgraph Traders ["👔 Trader Agents  (one per persona)"]
        W["Warren Patience\n(GPT-5.5)"]
        G["George Bold\n(DeepSeek)"]
        R["Ray Systematic\n(Gemini)"]
        C["Cathie Crypto\n(Grok)"]
    end

    subgraph TraderTools ["🔧 Trader MCP Servers"]
        AS["📒 Accounts Server\nRead balance, holdings,\ntransactions. Buy & Sell stocks."]
        PS["🔔 Push Server\nSend push notifications\nto the user."]
        MS["📈 Market Server\nGet live or simulated\nshare prices."]
    end

    subgraph ResearcherAgent ["🔬 Researcher Sub-Agent (tool)"]
        RA["Researcher\n(same model as Trader)"]
    end

    subgraph ResearcherTools ["🔧 Researcher MCP Servers"]
        FE["🌐 Fetch Server\nRead full content\nof a specific URL."]
        SE["🔍 Search Server\n(Tavily)\nSearch the web for\nfinancial news."]
        ME["🧠 Memory Server\n(libsql per trader)\nPersistent knowledge graph\nstored in SQLite."]
    end

    TF -->|"asyncio.gather()"| W & G & R & C

    W & G & R & C -->|"MCP stdio"| AS
    W & G & R & C -->|"MCP stdio"| PS
    W & G & R & C -->|"MCP stdio"| MS

    W & G & R & C -->|"agent.as_tool()"| RA

    RA -->|"MCP stdio"| FE
    RA -->|"MCP stdio"| SE
    RA -->|"MCP stdio"| ME
```

---

##  Trading Workflow

Every N minutes, the scheduler wakes up each trader and runs them concurrently. Each trader alternates between two modes: **Trade** (look for new opportunities) and **Rebalance** (review and optimise existing holdings).

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant T as Trader Agent
    participant R as Researcher (Tool)
    participant MKT as Market Server
    participant ACC as Accounts Server
    participant PUSH as Push Server
    participant DB as accounts.db

    S->>S: Wake up every N minutes
    S->>S: Check is_market_open()
    S->>T: Run all 4 traders (concurrently)

    T->>ACC: Read account balance & holdings
    T->>ACC: Read investment strategy

    alt Trade Mode (find new opportunities)
        T->>R: "Research stocks matching my strategy"
        R->>R: tavily_search("latest financial news")
        R->>R: fetch(article_url)
        R->>R: Store findings in memory graph
        R-->>T: Return research summary
        T->>MKT: get_share_price(symbol)
        T->>ACC: buy(symbol, quantity)
    else Rebalance Mode (review existing portfolio)
        T->>R: "Research news on my current holdings"
        R->>R: tavily_search("AAPL earnings Q3 2026")
        R-->>T: Return research summary
        T->>MKT: get_share_price(symbol)
        T->>ACC: sell(symbol, quantity)
        T->>ACC: update_strategy("lessons learned...")
    end

    T->>PUSH: Send push notification (trade summary)
    ACC->>DB: Write transactions & time series
    T->>T: Flip do_trade toggle for next run
```

---

##  Project Structure

```
trading_floor/
│
├── backend/
│   ├── trading_floor.py     # Scheduler: wakes up traders every N minutes
│   ├── traders.py           # Trader class: creates agents, runs trading loop
│   ├── mcp_servers.py       # MCP server configs for Trader & Researcher
│   ├── templates.py         # System prompts for Trader & Researcher agents
│   ├── tracers.py           # Custom trace processor: writes agent logs to DB
│   │
│   ├── accounts.py          # Account model: balance, holdings, transactions
│   ├── accounts_server.py   # MCP server: exposes accounts as tools & resources
│   ├── accounts_client.py   # MCP client: reads account/strategy from server
│   ├── database.py          # SQLite interface: accounts.db read/write
│   │
│   ├── market.py            # Price router: Massive API → simulated fallback
│   ├── market_server.py     # MCP server: exposes get_share_price as a tool
│   ├── market_simulator.py  # Deterministic fake price generator
│   │
│   ├── push_server.py       # MCP server: send push notifications
│   ├── api.py               # FastAPI: read-only JSON API for the frontend
│   └── reset.py             # Utility to reset all trader accounts
│
├── demo/
│   ├── ui.py                # Gradio dashboard (reads accounts.db live)
│   ├── app.py               # Entry point for the Gradio demo
│   └── util.py              # Color enums for the log panel
│
├── frontend/                # Decoupled web frontend (consumes /api endpoints)
│
├── requirements.txt         # Python dependencies
├── .env.example             # Template for your environment variables
└── README.md
```

---

## ⚡ Quick Start

### 1. Clone and set up the environment

```bash
git clone <your-repo-url>
cd trading_floor

# Create a virtual environment with uv
uv venv .venv

# Install all dependencies
uv pip install -r requirements.txt
```

### 2. Configure environment variables

```bash
cp .env.example .env
# Edit .env and add your API keys
```

### 3. Run the Gradio dashboard (read-only demo)

```bash
.venv/bin/python -m demo.app
# Open http://127.0.0.1:7860
```

### 4. Run the trading engine (starts the AI agents)

Open a second terminal:

```bash
source .venv/bin/activate
python -m backend.trading_floor
```

### 5. (Optional) Run the JSON API for the web frontend

```bash
source .venv/bin/activate
uvicorn backend.api:app --port 8000
# API available at http://127.0.0.1:8000
```

---

##  Configuration (`.env`)

| Variable | Default | Description |
|---|---|---|
| `OPENROUTER_API_KEY` | — | API key for OpenRouter (routes to GPT, Claude, etc.) |
| `DEEPSEEK_API_KEY` | — | API key for DeepSeek models |
| `GOOGLE_API_KEY` | — | API key for Google Gemini models |
| `GROK_API_KEY` | — | API key for Grok (xAI) models |
| `TAVILY_API_KEY` | — | API key for Tavily web search (Researcher agent) |
| `MASSIVE_API_KEY` | — | API key for live market data. **Without it, simulated prices are used automatically.** |
| `RUN_EVERY_N_MINUTES` | `60` | How often (in minutes) the trading loop runs |
| `RUN_EVEN_WHEN_MARKET_IS_CLOSED` | `false` | Set to `true` to run on weekends/after hours (useful for testing) |
| `USE_MANY_MODELS` | `false` | Set to `true` to assign a different LLM to each trader |

---

##  The Traders

| Name | Persona | Model (`USE_MANY_MODELS=true`) |
|---|---|---|
| **Warren Patience** | Long-term value investing | GPT-5.5 |
| **George Bold** | High-conviction macro bets | DeepSeek V4 |
| **Ray Systematic** | Rules-based systematic trading | Gemini 3.5 Flash |
| **Cathie Crypto** | High-growth / disruptive tech | Grok 4.3 |

> When `USE_MANY_MODELS=false` (the default), all four traders use `gpt-5.4-mini`.

---

##  API Endpoints

The `backend/api.py` FastAPI server exposes these read-only endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/traders` | List all 4 traders (name, model) |
| `GET` | `/api/market` | Market open status and price source |
| `GET` | `/api/traders/{name}` | Full trader state: balance, holdings, P&L, transactions, chart data |
| `GET` | `/api/traders/{name}/logs` | Recent agent activity logs with color codes |

---

##  How It Works: MCP Architecture

All inter-process communication uses the **Model Context Protocol (MCP)** over `stdio`. Each "server" is a separate Python process that the agent starts, communicates with, and shuts down on demand. The `AsyncExitStack` in `run_with_mcp_servers()` guarantees all processes are cleaned up even if the agent crashes mid-run.

```
Trader Agent
    │
    ├── [MCP stdio] ──► accounts_server.py   (buy, sell, read balance)
    ├── [MCP stdio] ──► push_server.py       (send notifications)
    ├── [MCP stdio] ──► market_server.py     (get share prices)
    │
    └── [as_tool()] ──► Researcher Agent
                            │
                            ├── [MCP stdio] ──► mcp-server-fetch   (read URLs)
                            ├── [MCP stdio] ──► tavily-mcp         (web search)
                            └── [MCP stdio] ──► mcp-memory-libsql  (memory DB)
```

---

##  Observability

Every agent action (thinking, tool calls, responses) is captured by a custom `LogTracer` and written to `accounts.db` in the `logs` table. The Gradio dashboard polls this table every 0.5 seconds to display a real-time activity feed for each trader, colour-coded by action type.

| Log Type | Color | Meaning |
|---|---|---|
| `trace` | Sky Blue | General trace events |
| `agent` | Cyan | Agent thinking / decision |
| `function` | Green | Tool / MCP function called |
| `generation` | Yellow | LLM text generation |
| `response` | Magenta | Final agent response |
| `account` | Red | Account balance change (buy/sell) |
