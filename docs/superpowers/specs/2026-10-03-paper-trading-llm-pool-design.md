# Paper trading on NSE with a free-tier LLM pool — design

Date: 2026-10-03 · Status: draft, awaiting owner review · Branch: `feature/paper-trading-llm-pool`

## Goal

Run TradingAgents every NSE trading day over a personal watchlist, turn each
rating into a **simulated** trade at real market prices with real Indian costs
and taxes, and keep it running on free LLM credits by failing over between
providers and waking up when a provider's quota resets. No real orders are
placed anywhere; there is no broker integration in this scope.

Non-goals: live trading (Zerodha Kite or otherwise), F&O/intraday, shorting,
using the owner's work Anthropic account.

## Background (verified in the code, v0.5.2)

- The graph builds two LangChain chat models at one seam,
  `tradingagents/graph/trading_graph.py:83-97` (`deep_thinking_llm`,
  `quick_thinking_llm`). Analysts call `llm.bind_tools(tools)`
  (`tradingagents/agents/analysts/turn.py:26`).
- OpenAI-compatible providers are a registry in
  `tradingagents/llm_clients/openai_client.py:213-231` (groq, openrouter,
  mistral, nvidia, deepseek, ...); Google is native (`google_client.py`).
- Each run ends in a five-tier rating (Buy / Overweight / Hold / Underweight /
  Sell, `tradingagents/agents/rating.py`).
- `.NS` tickers are served by Yahoo and benchmarked against `^NSEI`
  (`tradingagents/default_config.py:171`).
- Graph checkpointing per ticker exists (`tradingagents/graph/checkpointer.py`),
  so a run interrupted mid-graph can resume.

## Components

Five units, built in this order. Each has one job and a small interface.

### 1. Provider pool — `tradingagents/llm_pool/pool.py`

`PooledChatModel(BaseChatModel)` holding an ordered list of
`(provider, model)` entries and a `QuotaStore`.

- On each call: skip entries the store says are exhausted; call the first
  available one; on success return its result, tagged with the entry that
  produced it (`response_metadata["pool_entry"]`).
- `bind_tools(tools, **kw)` returns a new `PooledChatModel` whose entries are
  each bound with the same tools, so analyst tool calls work on any entry.
- Failure classification (`classify(exc) -> Outcome`):
  - **rate-limited** (429 with `Retry-After` ≤ 120 s, or a per-minute limit
    message): sleep and retry the same entry, at most 3 times.
  - **exhausted** (402, or 429 whose body/headers say daily/monthly quota, or a
    `Retry-After` > 120 s): record `exhausted_until` in the store, move to the
    next entry.
  - **misconfigured** (401/403, unknown model, model without tool support):
    disable the entry for the rest of the process, log it, move on.
  - anything else: re-raise (a real bug or outage, not a quota event).
- If every entry is exhausted or disabled: raise
  `AllProvidersExhausted(earliest_reset: datetime | None)`.
- Wired in at the seam above when config `llm_provider == "pool"`; the existing
  single-provider path is unchanged.

### 2. Quota store and reset rules — `tradingagents/llm_pool/quota.py`

- `QuotaStore` persisted as `quota.json` in the state directory: per entry key
  `{exhausted_until, last_error, last_ok, calls_today}`. Writes are atomic
  (temp file + rename, the repo's existing `dataflows/files.py` writer).
- Reset time, first match wins:
  1. response headers when the provider sends them (e.g. `retry-after`,
     `x-ratelimit-reset-*`);
  2. the provider's documented reset rule from `reset_rules.py` (e.g. "daily at
     00:00 America/Los_Angeles");
  3. fallback: now + 24 h.
- Exact free-tier limits and reset rules for each provider are **researched and
  cited at implementation time** from the providers' current docs, not assumed.
  `reset_rules.py` cites its source URL per provider.

### 3. Provider config — `providers.yaml` (in the state repo)

```yaml
deep:   # used for research manager / portfolio manager
  - {provider: google,     model: <free-tier Gemini model>}
  - {provider: groq,       model: <tool-capable model>}
  - {provider: openrouter, model: <a ":free" tool-capable model>}
quick:  # analysts, debaters
  - {provider: groq,       model: ...}
  - {provider: google,     model: ...}
  - {provider: mistral,    model: ...}
  - {provider: nvidia,     model: ...}
```

The initial list is filled in at implementation time after checking which free
models support tool calling. API keys stay in `.env` (Mac) / repo secrets
(cloud), never in this file. Anthropic is not in the default list.

### 4. Paper ledger — `tradingagents/paper/`

SQLite `ledger.sqlite` in the state directory. Tables: `account` (cash),
`positions` (with buy lots for holding-period tax), `orders`, `fills`,
`charges`, `tax_events`, `snapshots` (daily value vs Nifty 50), `decisions`
(ticker, date, rating, pool entries that produced it, report path).

**Sizing.** Starting capital (default ₹10,00,000, configurable) split equally
across watchlist slots. A rating sets the target value of that slot as a share
of slot capital: Buy 100 %, Overweight 75 %, Hold no change, Underweight 25 %,
Sell 0 %. The order is the whole-share difference between target and current
holding. Long-only, cash (delivery) segment.

**Fills.** Orders created from day D's post-close analysis fill at the **open
of the next NSE trading day** (Yahoo daily bar). No data for that day: the
order stays pending, retried next tick; cancelled after 5 trading days.

**Per-trade charges** (`charges.py`, one rates table with source and
effective date for each line, rates verified at implementation time against
Zerodha's charges page and the relevant notifications):

| Charge | Applies on |
|---|---|
| Brokerage (Zerodha delivery: ₹0) | buy, sell |
| STT (delivery) | buy and sell |
| Exchange transaction charge (NSE) | buy, sell |
| SEBI turnover fee | buy, sell |
| Stamp duty | buy only |
| GST on brokerage + exchange + SEBI fees | buy, sell |
| DP charge, per scrip per sell day | sell only |

Charges are deducted from cash on the fill and stored per fill.

**Capital gains tax** (`tax.py`), applied on every sell, FIFO lots:

- Holding ≤ 12 months → STCG; > 12 months → LTCG (listed equity, STT paid).
- Gains and losses are netted within the Indian financial year (Apr–Mar):
  short-term losses can offset short-term or long-term gains, long-term losses
  only long-term gains; the LTCG yearly exemption is applied once per FY.
- On each sell the **incremental** FY tax liability is computed and moved from
  cash into a `tax_reserve` balance (a later loss can release some back), so
  reported cash and returns are always post-tax.
- Rates (currently understood as STCG 20 %, LTCG 12.5 % above ₹1.25 lakh per FY,
  plus applicable cess) are verified and cited at implementation time.
  Surcharge and the owner's slab are out of scope; the report states that.

**Report** — `tradingagents paper report`: equity curve, total and annualised
return pre- and post-tax, vs Nifty 50 over the same dates, total charges, tax
reserved, hit rate per rating, and a breakdown by which model produced the
decision.

### 5. Scheduler — `tradingagents daily` / `tick` / `schedule`

**State repo.** A new **private** GitHub repo (`tradingagents-state`) holds
`providers.yaml`, `watchlist.yaml`, `quota.json`, `ledger.sqlite`,
`run_state.json` (per day: status, tickers done, `resume_after`), `lock.json`,
and the per-run reports. The public fork never holds owner data.

**`tradingagents daily`**:
1. `git pull` the state repo; acquire `lock.json` (holder, host, expires in 3 h;
   a stale lock is taken over); commit + push the lock. Push rejected → another
   runner won; exit cleanly.
2. Fill pending orders whose fill day has a bar; snapshot the portfolio.
3. For each watchlist ticker not yet done today: run the graph with the pool
   and checkpointing on; record the decision and create the order.
   `AllProvidersExhausted` → set `resume_after = earliest_reset`, stop the loop.
4. Commit + push state, release the lock.

**`tradingagents tick [--fallback]`** decides whether to call `daily`. It acts
only when (a) today is an NSE trading day, it is after 15:45 IST and today is
not complete, or (b) `resume_after` has passed. `--fallback` (cloud)
additionally requires that it is after 20:00 IST and the Mac has not completed
today. The NSE holiday calendar is a dated data file with a source link,
updated yearly; when it is stale, tick warns and treats weekdays as trading days.

**Mac**: `tradingagents schedule install|uninstall|status` writes or removes
`~/Library/LaunchAgents/ai.tradingagents.tick.plist` (runs `tick` every 15 min,
logs to `~/.tradingagents/logs/`). If the Mac was asleep, the next tick after wake catches up (tick is idempotent, so a
missed interval costs nothing).

**Cloud**: a GitHub Actions workflow **in the state repo** checks out the fork
at a pinned commit plus the state repo, installs, runs `tick --fallback` hourly.
Provider keys are that repo's Actions secrets.

## Error handling

- No partial ledger writes: each decision + order is one SQLite transaction.
- A failed data fetch, git pull, or push leaves the state repo unchanged and the
  day incomplete; the next tick retries.
- `classify()` never swallows unknown errors.
- All timestamps are stored in UTC; scheduling logic uses `Asia/Kolkata`.

## Security

- Keys only in `.env` (mode 0600, existing writer) and Actions secrets; never in
  the state repo, logs or reports.
- Model output is untrusted: it only selects a rating from a fixed set. Sizing
  and order creation are deterministic code, so a poisoned news item can at
  worst skew one paper rating.
- The cloud workflow pins the fork commit it runs, so a later push to the
  public fork does not silently run with the owner's secrets.

## Testing

Unit tests with fake chat models and fake clocks: failover ordering, every
`classify()` branch, header parsing, each reset rule, `bind_tools` across
entries, all-exhausted → earliest reset, sizing math, next-open fills, each
charge line, FIFO tax lots, FY netting and exemption, tick decision table
(trading day / holiday / before close / resume / fallback), lock takeover.
Only the new test files are run, never the whole suite.

## Build order

1. Provider pool + quota store + reset rules (usable on its own for manual runs).
2. Paper ledger, charges, tax, report.
3. `daily`, `tick`, state repo sync, launchd.
4. Cloud fallback workflow.

## Owner inputs needed

- Free-tier API keys for each provider you want in the pool (put in `.env`
  yourself).
- Watchlist of NSE tickers and starting capital.
- Creating the private `tradingagents-state` repo and adding its Actions
  secrets (step 4).
