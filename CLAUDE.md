# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Install dependencies:**
```bash
pip install -r requirements.txt
# or with uv:
uv sync
```

**Run the interactive CLI:**
```bash
python -m cli.main
```

**Run programmatically (see `main.py` for an example):**
```bash
python main.py
```

**Required environment variables:**
```bash
export OPENAI_API_KEY=...        # Required for OpenAI provider and for memory embeddings
export FINNHUB_API_KEY=...       # Required for offline Finnhub data tools
export ANTHROPIC_API_KEY=...     # If using Anthropic provider
export GOOGLE_API_KEY=...        # If using Google provider
```

There is no test suite and no linter configuration in this repo.

## Architecture

TradingAgents is a multi-agent LLM trading framework built with **LangGraph**. The central entry point is `TradingAgentsGraph` (`tradingagents/graph/trading_graph.py`), which orchestrates a directed state graph of specialized agent teams.

### Execution pipeline

Agents execute in this strict order, each writing into a shared `AgentState`:

1. **Analyst Team** — runs sequentially through the selected subset of `[market, social, news, fundamentals]`. Each analyst is a ReAct-style LangGraph node: it calls tools to gather data, then writes a structured report into the state (`market_report`, `sentiment_report`, `news_report`, `fundamentals_report`). A message-clearing node runs after each analyst to prevent context overflow before the next one starts.

2. **Research Team** — Bull Researcher and Bear Researcher debate back and forth for `max_debate_rounds` rounds, then Research Manager adjudicates using the deep-thinking LLM. State is tracked in `investment_debate_state` (`InvestDebateState`).

3. **Trader** — produces `trader_investment_plan` from the Research Manager's decision.

4. **Risk Management Team** — three-way debate between Risky, Safe, and Neutral analysts for `max_risk_discuss_rounds` rounds, adjudicated by Risk Judge. State is tracked in `risk_debate_state` (`RiskDebateState`).

5. **Final decision** — `final_trade_decision` from the Risk Judge is parsed to BUY/SELL/HOLD by `SignalProcessor`.

### Graph construction

`GraphSetup.setup_graph()` (`tradingagents/graph/setup.py`) wires the LangGraph `StateGraph`. Analysts are connected in sequence dynamically based on the `selected_analysts` list. `ConditionalLogic` (`tradingagents/graph/conditional_logic.py`) implements the routing: analysts loop back to their own `ToolNode` while they have pending tool calls, then transition to the next stage; debate agents loop until their round counts are exhausted.

### Agent factory pattern

Every agent is implemented as a factory function (e.g., `create_market_analyst(llm, toolkit)`) returning a plain node function. This is the consistent pattern throughout `tradingagents/agents/`. Analysts use `ChatPromptTemplate` + `llm.bind_tools(tools)`; researchers and risk agents invoke the LLM directly with a prompt string.

- `quick_thinking_llm` is used for all analysts, researchers, and risk agents.
- `deep_thinking_llm` is used only for Research Manager and Risk Judge (the decision-makers).

### Data layer

`tradingagents/dataflows/interface.py` is the unified data access layer called by all tool methods on `Toolkit` (`tradingagents/agents/utils/agent_utils.py`). Every tool has an online and offline variant:

- **Online**: live Yahoo Finance, OpenAI web-search API, Google News, stockstats
- **Offline**: pre-cached CSV/JSON data from `config["data_dir"]` (Tauric TradingDB, not publicly released)

Toggle via `config["online_tools"] = True/False`. The `data_dir` in `DEFAULT_CONFIG` points to a hardcoded local path; override it in your config when using offline tools.

`tradingagents/dataflows/config.py` is a module-level singleton — call `set_config(config)` to propagate config to the dataflow layer (done automatically by `TradingAgentsGraph.__init__`).

### Memory system

`FinancialSituationMemory` (`tradingagents/agents/utils/memory.py`) uses **ChromaDB** (in-memory) with **OpenAI embeddings** (`text-embedding-3-small`) to store past situation→recommendation pairs. There are five separate memory stores: `bull_memory`, `bear_memory`, `trader_memory`, `invest_judge_memory`, `risk_manager_memory`.

Agents query memories before generating their output. After a trade resolves, call `ta.reflect_and_remember(returns_losses)` to analyze the decisions with hindsight and store lessons in the appropriate memories. Memory is not persisted between Python process restarts (in-memory ChromaDB).

### Configuration

`DEFAULT_CONFIG` is defined in `tradingagents/default_config.py`. Key fields:

| Key | Default | Purpose |
|-----|---------|---------|
| `llm_provider` | `"openai"` | `openai`, `anthropic`, `google`, `openrouter`, or `ollama` |
| `deep_think_llm` | `"o4-mini"` | Model name for Research Manager and Risk Judge |
| `quick_think_llm` | `"gpt-4o-mini"` | Model name for all other agents |
| `backend_url` | OpenAI API URL | Override for Ollama, OpenRouter, etc. |
| `max_debate_rounds` | `1` | Research team debate rounds (cost scales linearly) |
| `max_risk_discuss_rounds` | `1` | Risk team debate rounds |
| `online_tools` | `True` | Use live data vs. cached TradingDB |
| `data_dir` | hardcoded path | Root path for offline cached data |
| `results_dir` | `"./results"` | CLI output directory |

### Supported LLM providers

The `llm_provider` config key maps to the LangChain client initialized in `TradingAgentsGraph.__init__`:
- `"openai"` / `"ollama"` / `"openrouter"` → `ChatOpenAI` (with custom `base_url`)
- `"anthropic"` → `ChatAnthropic`
- `"google"` → `ChatGoogleGenerativeAI`

Note: `FinancialSituationMemory` always uses `OpenAI(base_url=config["backend_url"])` for embeddings, even when using a non-OpenAI provider. For Ollama, it switches to `nomic-embed-text`.

### Output files

- **Programmatic API**: logs to `eval_results/{ticker}/TradingAgentsStrategy_logs/full_states_log_{date}.json`
- **CLI**: saves per-section markdown reports and a message log to `results/{ticker}/{date}/`

### CLI

`cli/main.py` implements a full-screen Rich TUI (Live layout with panels). The interactive setup at startup collects: ticker, date, analyst selection, research depth (maps to `max_debate_rounds`/`max_risk_discuss_rounds`), LLM provider, and model choices for quick-thinking and deep-thinking roles. `cli/utils.py` contains the Questionary prompts; `cli/models.py` defines the `AnalystType` enum.
