# r156 验收记录（2026-11-26）

## 实现清单

- 出网层 `app/services/ai/ai.py`：新增 `_usage_of()`；`_persist_call_log()` 扩 4 个可选字段并保持 best-effort；非流式响应解析一次同时取内容与 usage；流式请求加 `stream_options.include_usage`、收取流尾 usage、把已有 `first_at` 落为 `first_ms`。
- 数据层 `app/core/db.py`：`R51_SCHEMA` 建表加 4 列；`_R156_ADDED_COLUMNS` 在 PG 与 SQLite 副本两处初始化幂等补列。
- `app/core/repository.py`：插入签名扩 4 参；新增 `ai_usage_summary()`，`ai_call_log_summary()` 九键契约零变化。
- 契约层：`schemas.py` 新增三个模型；`routers/eval.py` 新增 `GET /api/eval/token-usage`；前端 `types.ts` / `client.ts` / `EvalPage.tsx` 镜像与展示。
- 新增 `backend/tests/test_r156_token_usage.py`（5 条）。

## 验证结果

| 检查 | 命令 | 结果 |
|---|---|---|
| 后端规范 | `python -m ruff check app tests` | `All checks passed!` |
| 专项测试 | `pytest -q tests/test_r156_token_usage.py` | **5 passed**，exit 0 |
| AI/门禁回归 | `pytest -q tests/test_ai_provider.py tests/test_ai_timeout_retry.py tests/test_r83_taifu_agent.py tests/test_r51_eval_harness.py tests/test_r53_concurrency.py tests/test_engineering_gates.py` | **104 collected / 1 skipped / exit 0** |
| 后端全量 | `pytest -q`（`TMP/TEMP/TMPDIR` 指 `backend/.tmp/pytest-tmp`） | **1367 collected / 1 skipped / exit 0**（约 10 分钟） |
| 前端类型 | `npm run typecheck` | exit 0 |
| 前端规范 | `npm run lint` | exit 0 |
| 前端测试 | `npm test` | **57 files / 729 tests passed** |
| 前端构建 | `npm run build` | exit 0；主包 573.22 kB 的 chunk 提示为存量 |

专项断言覆盖：

- `_usage_of()` 对 dict / bytes / 脏值 / 非 JSON / None 的容错；
- 非流式调用把 `(11, 5, 16)` token 记入日志且 `first_ms=-1`；
- 流式请求确实带 `stream_options.include_usage`，流尾 usage `(7, 3, 10)` 与 `first_ms>=0` 落库；
- `ai_usage_summary()` 的 nearest-rank 分位（样本 `[100,300]` → p50=100、p95=300）、three-token 合计、按模型/按日聚合；
- `get_token_usage()` 返回 `TokenUsageSummary`，空窗口给中文 notice。

## 未做 / 边界

- 上游不回 `usage` 时记 0，不用字符数估算 token；因此只看得到「上游愿意报的用量」。
- 兼容实现若不认识 `stream_options`，该键通常被忽略；若某端点因此拒绝请求，需要单独处理，本轮未做降级重试（不额外增加出网）。
- TTFT 只覆盖成功的流式调用（太傅 SSE）；非流式整包返回与失败调用不进分位。
- 未接 Prometheus / 外部告警，全部数据留在本地库与登录态只读接口。
