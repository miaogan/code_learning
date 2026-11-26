# r156：token 用量采集与 TTFT 分位

## 背景

r51 的模型调用看板只记录端到端 `elapsed_ms`，给出成功率与 p50/p95；r153 的额度按「调用次数」计。两者都无法回答两个实际问题：

1. 窗口内到底消耗了多少 input/output token？平均每次调用多少？
2. 流式回答的**首字延迟**（TTFT）分布如何？p95/p99 是否恶化？

`AIClient.stream_chat()` 里 TTFT 其实已经算出来并打进日志，但没有落库；上游响应里的 `usage` 字段则被完全丢弃。仓库没有外部遥测，数据只能落在本地。

## 目标

- 在**唯一出网层**被动采集 token 与 TTFT，不新增任何 LLM 调用；
- 复用 `ai_call_logs` 表，新增 4 列（首包耗时 + 三种 token 数），存量库幂等补列；
- 新增独立只读端点 `GET /api/eval/token-usage`，给出窗口内总量、均值、TTFT p50/p95/p99、按模型与按日聚合；
- 评鉴页新增对应区块，沿用既有「不做二次统计、后端固定口径」的约定。

## 非目标

- 不改 r51 `GET /api/eval/summary` 的字段集合（其测试精确钉住 9 个键）；
- 不改 `ai_usage` 的「每日调用次数」额度语义，不做按 token 计费；
- 不接 Prometheus / 外部告警，不产生任何出网遥测；
- 不记录 Prompt、Key、简历正文或图片内容，只记计数与耗时。

## 口径

- **token**：上游 `usage.prompt_tokens` / `completion_tokens` / `total_tokens`；缺 `total` 时用前两项之和兜底；上游不回 `usage` 时记 0，绝不猜。
- **TTFT**：`stream_chat()` 中从发请求到首个非空 `delta.content` 的耗时；非流式整包调用与老数据记 `-1`，**不进分位**。
- **分位**：沿用 repository 的 nearest-rank `_percentile()`，与 r51 的 p50/p95 同算法。
- **隔离**：按当前登录用户的 `user_id` 聚合，窗口 `days` 夹紧到 [1, 90]。
