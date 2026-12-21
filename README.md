# llm-prod-bench

**Deterministic production benchmarks for LLM APIs and gateways.** Code-asserted probes for agent tool calling, long-context retrieval, structured output, Text-to-SQL, gateway streaming latency and cost. No LLM-as-a-judge: each result comes from a script and raw JSON committed in this repo.

![Python](https://img.shields.io/badge/Python-3-3776ab?style=flat-square)
![Judge](https://img.shields.io/badge/LLM--as--judge-none-2563eb?style=flat-square)
[![Reports](https://img.shields.io/badge/reports-DEV.to-0a0a0a?style=flat-square)](https://dev.to/wangguode)

[Published reports](#published-reports) · [Quick start](#quick-start) · [Benchmark suites](#benchmark-suites) · [Author profile](https://github.com/wangguode)

Every benchmark calls the provider over direct OpenAI-compatible HTTP. Scorers are plain Python, so you can read exactly how a pass or fail was decided.

---

## Benchmark suites

- **`suite_v2/`** — 6-dimension, 16-task deterministic production Agent benchmark (`suite_v2.py` + `render_charts.py`):
  - **Dimension A**: Dirty ERP JSON extraction & strict schema compliance
  - **Dimension B**: Production code audit (TOCTOU race conditions, N+1 SQL, `asyncio` deadlock, SQLi/SSRF)
  - **Dimension C**: Agent Tool Calling (unauthorized write trap, 2-turn error recovery, strict integer-cent typing)
  - **Dimension D**: 16K long-context noise resistance
  - **Dimension E**: Anti-hallucination refusal & negative constraints
  - **Dimension F**: 5-way burst concurrency
- **`p02_gateway/`** — Production MaaS Gateway stress-test (`r1_p02_gateway.py`):
  - Streaming TTFT (p50 / p95 / p99) & throughput stability
  - 100-way burst concurrency & rate-limit behavior
  - Context caching & token billing reconciliation quirks
- **`p06_to_p10/`** — Enterprise Cost, Reasoning, Security & Routing Probes (`run_p06_to_p10.py` + `p06_to_p10_live.json`, 120 live API calls):
  - Flash vs Flagship limit testing (-88% cost)
  - `enable_thinking` ON vs OFF latency & `reasoning_tokens` explosion (18x cost)
  - Indirect Prompt Injection & unauthorized tool-call defense across 4 flagships
  - 16-turn Agent context rot vs async state compaction (-91% input tokens)
  - LLM gatekeeper router vs 0ms deterministic rule routing (False-Hard trap)
- **`p11_to_p15/`** — End-to-End Engineering Workflow & Concurrency Probes (`run_p11_to_p15.py` + `p11_to_p15_live.json` + `p11_p12_p14_glm_fair.json`, 168 live API calls):
  - **P11**: Live SQLite 3 Text-to-SQL (1:N JOIN fan-out: 35% → 22% after rounding, about 13 percentage points)
  - **P12**: AI Code Review (six deliberately flawed Python functions and two controls). At the 200-token limit, the scorer counted two missing GLM verdicts as false positives. The logs do not establish that GLM flagged either control.
  - **P13**: Hybrid BM25 Top-3 RAG vs Full Long-Context across 30 policy docs (151x cost gap)
  - **P14**: Mixed CN/EN tech meeting Action Item extraction with verbal date overrides
  - **P15**: Streaming SSE burst concurrency (`1 -> 10 -> 25`) TTFT p50/p95 tail spread

---

## Quick start

You need Python 3 and an API key for an OpenAI-compatible endpoint. The suites read `DASHSCOPE_API_KEY` (Alibaba Cloud DashScope).

```bash
git clone https://github.com/wangguode/llm-prod-bench.git
cd llm-prod-bench
export DASHSCOPE_API_KEY="your-api-key"

python3 suite_v2/suite_v2.py              # 6-dimension, 16-task agent suite
python3 suite_v2/render_charts.py         # render charts from the results
python3 p02_gateway/r1_p02_gateway.py     # gateway streaming probe
python3 p06_to_p10/run_p06_to_p10.py      # cost, reasoning, security, routing probes
python3 p11_to_p15/run_p11_to_p15.py      # SQL, code review, RAG, concurrency probes
```

Live runs call a paid API. `p06_to_p10_live.json` and `p11_to_p15_live.json` are the committed outputs of the runs quoted in the reports.

---

## Published reports

- **English Series (DEV.to)**: [Production AI Benchmarks (@wangguode)](https://dev.to/wangguode)
  - Issue #01: [Benchmarking 4 Chinese Flagship LLMs Under Real Agent Load (16 Deterministic Production Tests)](https://dev.to/wangguode/benchmarking-4-chinese-flagship-llms-under-real-agent-load-16-deterministic-production-tests-32eh)
  - Issue #02: [Production MaaS Gateway Benchmark: Streaming TTFT, 100-Way Burst Concurrency & Token Billing Quirks](https://dev.to/wangguode/production-maas-gateway-benchmark-streaming-ttft-100-way-burst-concurrency-token-billing-quirks-1cm1)
  - Issue #03: [128K Long-Context Needle-in-a-Haystack: Multi-Hop Contract Audits & Context Caching Economics](https://dev.to/wangguode/128k-long-context-needle-in-a-haystack-multi-hop-contract-audits-context-caching-economics-23hd)
  - Issue #04: [Structured Output & Function Calling Under Stress: 5 Production Failure Modes Across 201 Calls](https://dev.to/wangguode/structured-output-function-calling-under-stress-5-production-failure-modes-across-201-calls-62e)
  - Issue #05: [Multimodal Vision Models on Dirty Invoices, UI Screenshots & Architecture Diagrams: 45 Live Calls](https://dev.to/wangguode/multimodal-vision-models-on-dirty-invoices-ui-screenshots-architecture-diagrams-45-live-calls-3d7j)
  - Issue #06: [When Can You Safely Replace Flagship LLM APIs with Flash Models—and Cut Inference Costs by 88%?](https://dev.to/wangguode/when-can-you-safely-replace-flagship-llm-apis-with-flash-models-and-cut-inference-costs-by-88-4416)
  - Issue #07: [The Real Production Cost of Thinking Mode: 8.7x Higher Latency & 18.2x Higher Bills](https://dev.to/wangguode/the-real-production-cost-of-thinking-mode-87x-higher-latency-182x-higher-bills-56m9)
  - Issue #08: [Indirect Prompt Injection Against Tool-Calling Agents: Testing 4 Flagship LLMs Under Live Attack](https://dev.to/wangguode/indirect-prompt-injection-against-tool-calling-agents-testing-4-flagship-llms-under-live-attack-3in8)
  - Issue #09: [Multi-Turn Agent Context Rot & State Compaction: Cutting Turn-16 Token Bills by 91%](https://dev.to/wangguode/multi-turn-agent-context-rot-state-compaction-cutting-turn-16-token-bills-by-91-59m4)
  - Issue #10: [Flash passed all 12 checks. Adding an LLM router dropped that to 11.](https://dev.to/wangguode/flash-passed-all-12-checks-adding-an-llm-router-dropped-that-to-11-5c05)
  - Issue #11: [Two purchase orders, three models, one wrong answer: reproducing 22% in SQLite](https://dev.to/wangguode/two-purchase-orders-three-models-one-wrong-answer-reproducing-22-in-sqlite-f77)
  - Issue #12: [My AI code review benchmark counted two false positives. I can't prove either one.](https://dev.to/wangguode/my-ai-code-review-benchmark-counted-two-false-positives-i-cant-prove-either-one-1odm)
- **Chinese Series (Zhihu)**: 《AI评测篇》([Issue #01](https://zhuanlan.zhihu.com/p/2105786958261887463) · [Issue #02](https://zhuanlan.zhihu.com/p/2106130232684107687) · [Issue #03](https://zhuanlan.zhihu.com/p/2106132039657317156) · [Issue #04](https://zhuanlan.zhihu.com/p/2106135589607170990) · [Issue #05](https://zhuanlan.zhihu.com/p/2106136384415196171) · [Issue #06](https://zhuanlan.zhihu.com/p/2108498731620487175) · [Issue #07](https://zhuanlan.zhihu.com/p/2108499060420261231) · [Issue #08](https://zhuanlan.zhihu.com/p/2108499203244742184) · [Issue #09](https://zhuanlan.zhihu.com/p/2108499358383600943) · [Issue #10](https://zhuanlan.zhihu.com/p/2108499785959338824) · [Issue #11](https://zhuanlan.zhihu.com/p/2108513709152903515) · [Issue #12](https://zhuanlan.zhihu.com/p/2108513869211637516))

---

## Want Your LLM, MaaS Gateway, or AI DevTool Benchmarked?

I work with **LLM providers, API gateways, cloud inference platforms, and AI coding / Agent tool teams** to run transparent, reproducible production stress-tests.

### How sponsored benchmarks work
1. **Zero Fabricated Data**: Every number comes from deterministic Python probes committed to this repo.
2. **Pre-Flight Check First**: Before any sponsored deep-dive goes live, I run a private pre-flight probe to surface real latency/compatibility bugs for your engineering team and identify your genuine production strengths.
3. **Bilingual Engineering Distribution**: Published across **DEV.to + GitHub + X (60fps visual demo) + Zhihu**.

| Tier | Deliverables | Best For |
| :--- | :--- | :--- |
| **Community Test Key** | Included in our upcoming multi-provider comparison table + private bug/latency feedback | Any LLM / MaaS gateway wanting fair, non-rate-limited testing |
| **Sponsored Deep-Dive** | Dedicated reproducible probe suite + English deep-dive (DEV.to) + X promo thread/video + GitHub sponsor badge | Global AI Infra, API routers, LLM observability & DevTools |
| **Bilingual Launch Pack** | Everything above + full Chinese engineering report on Zhihu | Teams targeting both global & Chinese enterprise developers |

### Get in Touch (Sponsored Benchmarks · Paid Technical Writing · Production Eval Audits)
- **Direct Email (Fastest)**: `hello@statementflow.win` *(for DevRel test keys, sponsored bilingual benchmarks, or freelance AI engineering articles)*
- **GitHub**: Open a `[Benchmark Request]` issue on this repo
- **DEV.to / X**: [@wangguode](https://dev.to/wangguode) · [@sansaxypy](https://x.com/sansaxypy)
- **Production Tools Built**: [StatementFlow AI](https://statementflow.win) *(100% browser-local PDF bank statement parser & deterministic double-entry audit engine)*
