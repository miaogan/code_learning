# r156 技术方案

## 唯一插桩点

所有 LLM 出网都收口在 `app/services/ai/ai.py` 的 `AIClient`：

- 非流式：`_request()`（`complete_model` / `complete_vision` / `ping` 都走这里）；
- 流式：`stream_chat()`（太傅 SSE）。

业务模块（profile / interview / rag / taifu / radar / coach / nl2sql 等）与两条 Key 路径（服务端档 / 用户自带 Key）全部在 `AIClient` 合流，**业务代码零改动**。

## 改动清单

| 文件 | 改动 |
|---|---|
| `app/core/db.py` | `R51_SCHEMA` 建表加 4 列；新增 `_R156_ADDED_COLUMNS`，PG 与 SQLite 副本两处 `init` 都幂等补列 |
| `app/core/repository.py` | `_AI_LOG_INSERT` / `insert_ai_call_log()` 扩 4 参；新增 `ai_usage_summary()`，不动原 `ai_call_log_summary()` |
| `app/services/ai/ai.py` | 新增 `_usage_of()`；`_persist_call_log()` 扩 4 参仍 best-effort；`_request()` 解析一次响应体取 usage；`stream_chat()` 加 `stream_options.include_usage`、收取流尾 usage、把已有 `first_at` 落库 |
| `app/schemas.py` | 新增 `TokenUsageModelStat` / `TokenUsageTrendPoint` / `TokenUsageSummary` |
| `app/routers/eval.py` | 新增 `GET /api/eval/token-usage` |
| 前端 `types.ts` / `client.ts` / `EvalPage.tsx` | 镜像契约 + 新增 API 方法 + 评鉴页只读区块 |

## 数据形态

`ai_call_logs` 新增列均为 `INTEGER NOT NULL DEFAULT`：`first_ms DEFAULT -1` 表示没有首包概念（非流式/老数据），三个 token 列默认 `0`。

`GET /api/eval/token-usage?days=7` 返回：

- `total_calls` / `success_calls` / `prompt_tokens` / `completion_tokens` / `total_tokens` / `avg_tokens_per_call`
- `ttft_samples` / `ttft_p50_ms` / `ttft_p95_ms` / `ttft_p99_ms`
- `by_model`：每模型 `calls`、三种 token、`ttft_samples`、TTFT p50/p95
- `trend`：按 UTC 日期的 `calls`、`total_tokens`、`ttft_samples`、TTFT p50
- `notice`：空窗口给中文提示

## 兼容性处理

- 只给**流式**请求体加 `stream_options: {"include_usage": true}`，非流式 payload 形态零变化（既有测试精确断言 `response_format` 的有无）。
- 所有 usage 读取都经 `_usage_of()`：`dict` / `bytes` / `str` / 脏值 / 缺字段一律容错返回 `(0,0,0)`，不新增异常出口。
- 非流式响应体只 `response.json()` 一次，先解析内容再取 usage；解析失败仍按 `malformed` 记一条，不改变错误文案与重试语义。
- 未把 `EvalSummary` 扩字段，`/api/eval/summary` 契约逐字不变。
- 不会触发额外 LLM 调用，所有既有的 `len(calls)` 断言保持成立。

## 隐私与气隙

- 只存计数和毫秒数；Key、请求头、Prompt、简历片段、图片 data URL 一律不入库。
- 所有聚合在本地进程完成，无 httpx 出网、无遥测；沿用 `user_id` 行级隔离与 `created_at` UTC 窗口。
- 保留期仍由 `prune_ai_call_logs()`（90 天）收口，新列不单独设保留期。
