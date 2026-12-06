# 5. Autonomous Portfolio Management System

- **Candidate Name:** Raghav Verma
- **Institution & Roll Identifier:** Vellore Institute of Technology (23BCY10353)
- **GitHub Repository Link:** https://github.com/Raghav8082/Autonomous-Portfolio-Management-System-.git
- **Target Commit Hash:** `6af941b3530fe8cd47020c8f1893273dd0e53b15`

## 1. Problem Definition
Autonomous DeFi agents must maintain target allocations while preventing capital loss before signing. Because LLM agents generate arbitrary calldata and interact with unverified ERC-20 contracts, they face honeypots (buyable, unsellable), unlimited `approve` phishing, reentrancy/delegatecall exploits, and oversized trades. Static blacklists fail against newly deployed scam tokens.

## 2. Solution Approach with Use Case
The system pairs a LangGraph ReAct agent (`AutonomousPortfolioAgent` in `examples/autonomous-portfolio-agent/`) with **AgentARC** (`PolicyEngine` + `PolicyWalletProvider`), a pre-signing middleware intercepting `send_transaction()`.

**User Flow:**
1. Set `TARGET_ALLOCATION` (40% ETH, 30% USDC, 20% WETH, 10% LEGIT) in `portfolio_config.py` and rules in `config/policy.yaml`.
2. Run `autonomous_agent.py`, wrapping `CdpEvmWalletProvider` (Base Sepolia, `chain_id: 84532`) in `PolicyWalletProvider`.
3. Every `60s`, `analyze_portfolio` checks drift; if `|diff_pct| > 0.05`, the agent quotes via Uniswap V3 `QuoterV2` and calls `SwapRouter02.exactInputSingle`.
4. AgentARC validates Stages 1–4 before signing. Cycle 1's `LEGIT` buy (`0xFe83...E0868`) is blocked at Stage 3.5; Cycle 2+ drops `LEGIT`, re-normalizes weights, and rebalances.

**Trade-off:** Pre-signing simulation and LLM checks add latency over optimistic execution, prioritizing zero-trust safety without manual denylists.

## 3. User Interface Design
- **Rich Terminal Dashboard (`autonomous_agent.py`, `core/agent.py`):** Displays env checks, wallet address, ReAct reasoning, tool outputs, and `MetricsLogger` summaries (`metrics.json`).
- **Next.js Chat UI (`examples/basic-chat-agent/frontend/`):** Connects via SSE (`POST /chat`) and WebSocket (`/ws/chat`) on FastAPI `server.py` (port `2024`). `ValidationEvents.tsx` renders stage cards (`Intent Analysis`, `Policy Validation`, `Simulation`, `Honeypot Detection`, `LLM Validation`) and `APPROVED`/`BLOCKED` badges.

## 4. System Architecture & Technical Approach
**Domain Formulation:** Let portfolio value $V = \sum_i b_i$, current weight $w_i = b_i / V$, and target $w_i^*$. Rebalancing triggers when $|w_i^* - w_i| > \tau$ ($\tau = 0.05$), bounded by `SLIPPAGE_TOLERANCE = 0.02` (`min_output = expected * (1 - slippage)`) and 1 swap/cycle.

**Pipeline (`ValidationPipeline`):**
- **Stage 1 (`CalldataParser`):** `eth_abi.decode` maps 4-byte selectors (`0xa9059cbb`, `0x23b872dd`, `0x095ea7b3`) to `ParsedTransaction`.
- **Stage 2 (`ValidatorRegistry`):** Fail-fast validators (`EthValueLimitValidator`, `PerAssetLimitValidator`, `AddressAllowlistValidator`, `AddressDenylistValidator`, `FunctionAllowlistValidator`, `GasLimitValidator`).
- **Stage 3 (`TenderlySimulator` / `TransactionSimulator`):** Trace/asset-change simulation with `eth_call` fallback.
- **Stage 3.5 (`HoneypotDetectionStage`):** Parses ERC-20 `asset_changes` and `Transfer` logs (`0xddf252...`); for non-whitelisted tokens (`KNOWN_SAFE_TOKENS`), simulates `transfer(0x0...01, amount)`.
- **Stage 4 (`LLMJudge`):** Extracts `SecurityIndicators`, queries `gpt-4o-mini` (`temperature=0.1`), blocking at `confidence >= 0.70` or `CRITICAL`.

## 5. Invariants, Concurrency & Edge Conditions
**Invariants:**
- **Fail-Closed Gate:** `PolicyWallet.send_transaction` / `PolicyWalletProvider.send_transaction` raises `PolicyViolationError` before signing on any failed stage.
- **Risk Ceilings:** `eth_value_limit` (`0.1 ETH`), `per_asset_limit` (`50 USDC`, `0.2 WETH`), `gas_limit` (`500,000`), and `address_allowlist`.
- **Concurrency:** `server.py` guards `validation_events` with `asyncio.Lock`; `AutonomousPortfolioAgent` runs sequential cycles (`asyncio.sleep`) with single-swap prompts to avoid nonce races.

**Adversarial Tests (`tests/`, `tests/contracts/`):**
- Solidity suites (`HoneypotToken.sol`, `ApprovalPhishing.sol`, `MaliciousSpender.sol`) verify 100x fake `balanceOf()`, silent `return false` + fake `Transfer` events, `type(uint256).max` time-locks, unlimited `approve`, and multi-token phishing.
- Python suites (`test_complete_system.py`, `test_llm_judge.py`, `test_llm_patterns.py`, `test_smart_wallets.py`, `test_cli_setup.py`) test ERC-4337/Safe adapters, missing-key degradation, and mocked traces.

## 6. Empirical Benchmarks & Performance Metrics
- **Baseline (Base Sepolia, `chain_id: 84532`):** `REBALANCE_INTERVAL=60s`, `REBALANCE_THRESHOLD=0.05`, `SLIPPAGE_TOLERANCE=0.02`, `MIN_TRADE_VALUE_ETH=0.001`.
- **Documented Budgets (`README.md`, `HONEYPOT_DEMO.md`, `autonomous_agent.py`):** LLM `~$0.003/tx` (`gpt-4o-mini`, `block_threshold=0.70`, `warn_threshold=0.40`); CDP signing `<200ms` (99.9% uptime); sample buy simulation `166,300` gas; `30s` HTTP timeout.
- **Caveat:** `pytest`/`forge` suites and live Sharpe, p95/p99 latency, or precision/recall were not executed locally (`web3`, `pytest`, `forge` absent).

## 7. Trade-Off Analysis & Scalability Limits
- **Trade-Offs:** `_get_balances` values tokens 1:1 with ETH (RPC simplicity over oracle pricing); `KNOWN_SAFE_TOKENS` skips sell checks on WETH/USDC/USDT/DAI (speed over re-verification).
- **10× Scale Bottlenecks & Remediation:** Synchronous `requests.post` in `TenderlySimulator`, synchronous `LLMJudge` calls, global `validation_events` in `server.py`, and full JSON rewrites in `MetricsLogger` serialize throughput. Remediation: `aiohttp`/`AsyncOpenAI`, TTL-cached Stage 3.5 verdicts, `thread_id`-partitioned events, and SQLite/Redis logging.

## 8. AI Assistance Audit Log (Mandatory)
- **Utilities Used:** OpenAI `gpt-4o-mini` (ReAct agent + `LLMJudge`), optional Anthropic/local LLM backends, and AI coding assistants.
- **Flaws Diagnosed & Fixed:**
  1. *Multi-Provider Closure Bug (`core/agent.py` L86–116):* `get_langchain_tools()` dropped `UniswapActionProvider` tools, and loop wrappers had late-binding capture; fixed via `StructuredTool` wrappers with default arguments (`action_invoke=action.invoke`).
  2. *Silent Honeypot & Proxy False Positives:* `HoneypotToken.sol` returns `false` with fake `Transfer` events without reverting, so `honeypot.py` checks revert status, `Transfer` logs, and `asset_changes` delta `< 0`. In `llm_judge.py` (L431–442), flagging any `DELEGATECALL` broke proxies until restricted to multi-target `DELEGATECALL` or `DELEGATECALL` + sender callbacks.
