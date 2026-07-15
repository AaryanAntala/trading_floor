# Backend Code Preparation Guide

This guide outlines the sequential order in which to study the backend files of the `6_mcp` codebase to quickly understand the architecture for interviews or resume preparation.

---

## 📂 Sequential Reading order

1. **[database.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/database.py)** (Persistence Layer)
   * *Purpose:* Configures the SQLite database structure containing the `accounts` and `logs` tables. Provides simple data-access functions (`write_account`, `read_log`, etc.).

2. **[market_simulator.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/market_simulator.py)** & **[market.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/market.py)** (Data & Price Feeds)
   * *Purpose:* Handles retrieving stock prices. If `MASSIVE_API_KEY` is not present, it dynamically generates realistic, deterministic price trends using smooth multi-octave noise.

3. **[accounts.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/accounts.py)** (Core Domain Logic)
   * *Purpose:* Defines `Account` and `Transaction` models using Pydantic. Implements rules for trading, bid-ask spreads, and calculating portfolio value / profit-and-loss.

4. **[accounts_server.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/accounts_server.py)** & **[market_server.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/market_server.py)** (MCP Server Layer)
   * *Purpose:* Wraps the methods in `accounts.py` and `market.py` into Model Context Protocol (MCP) servers, exposing database operations and stock pricing endpoints as standard tools and resources.

5. **[mcp_servers.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/mcp_servers.py)** (Server Registry Configuration)
   * *Purpose:* Registers command-line parameters and environment variables required to run each MCP server as standard input/output subprocesses.

6. **[traders.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/traders.py)** (Agent Client Orchestrator)
   * *Purpose:* Orchestrates the main `Trader` agents and nested `Researcher` agents. Spins up the background MCP processes, connects the LLM client, and controls the multi-turn conversational loop.

7. **[trading_floor.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/trading_floor.py)** (Application Entrypoint)
   * *Purpose:* Configures the trader roster (Warren, George, Ray, Cathie) and maps their strategies. Runs a scheduled async loop to execute trades at set intervals.

8. **[api.py](file:///Users/aaryan/Desktop/projects/agents/6_mcp/backend/api.py)** (FastAPI API Boundary)
   * *Purpose:* Exposes a read-only REST API wrapping the SQLite database, permitting decoupled web clients to query trade histories, portfolio timelines, and execution logs.

---

## ⚙️ Backend Execution Flow

```mermaid
sequenceDiagram
    participant Floor as trading_floor.py (Scheduler)
    participant Trader as traders.py (Trader Agent)
    participant Res as traders.py (Researcher Agent)
    participant Server as accounts_server.py / market_server.py (MCP Servers)
    participant DB as database.py (SQLite)

    Floor->>Trader: 1. Trigger Scheduled run()
    Note over Trader: Spins up MCP servers in background (stdio subprocesses)
    Trader->>Res: 2. Invoke researcher tool (system prompts + query)
    Note over Res: Conducts web search & updates memory
    Res-->>Trader: 3. Return consolidated market news report
    Note over Trader: LLM makes investment decision (Buy/Sell/Hold)
    Trader->>Server: 4. Invoke tool call (e.g., buy_shares) via JSON-RPC
    Server->>DB: 5. Write updated balance, transactions, and trade logs
    Note over Trader: Closes background MCP server processes
```
