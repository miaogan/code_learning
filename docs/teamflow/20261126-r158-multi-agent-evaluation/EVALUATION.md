# 当前项目改为 multi-agent 是否合理

日期：2026-11-26。本文只做架构评估，不含实现代码。

## 1. 结论

**整体改为 multi-agent 不合理；外围任务可以独立 agent 化，核心问答链路应保持单 agent。**

当前项目里没有任何“真正的多 agent”：

- `taifu/graph.py` 是**多工具单 agent**（ReAct 式 tool loop）：一个 `State`、一个 `AIClient`、一个 `ToolContext`，最多 3 轮工具 + 1 轮封顶 + 1 轮强制作答。
- `coach/agent.py` 是**多阶段单 agent**（`plan → act → reflect → final`）：planner/reflector 只是同一 agent 的不同系统提示词，共享 `steps/catalog/executed` 与同一客户端。
- 其余模块（JD 匹配、nl2sql、雷达、面试、题库 MCP）是线性管线或工具服务，不是 agent。

把核心链路改成多 agent，会用“更多锁竞争、更弱可观测性、更脆测试契约”去换“目前只在外围任务上才存在的并行收益”。

## 2. 现状事实

| Agent | 位置 | 形态 | 终止条件 | LLM 调用 | 共享状态 |
|---|---|---|---|---|---|
| 太傅 | `backend/app/services/taifu/graph.py` | 单 agent + 6 工具 | `MAX_TOOL_ROUNDS=3`，无 tool_calls 即结束 | 1–5 次 `stream_chat` + 0–1 次摘要 | `dialogue`/`citations`/`ToolContext`/`memories` |
| 教练 | `backend/app/services/coach/agent.py` | 单 agent + 5 工具 | `MAX_ACT_ROUNDS=2`，无 pending 即 final | 3–4 次 `complete_model` | `steps`/`catalog`/`executed` |
| 雷达采集 | `backend/app/services/radar/sources.py` | 确定性并行采集器 | `asyncio.gather` 收敛 | 每批固定次数 | `_TASKS`/`_scheduler` 进程级 |
| nl2sql | `backend/app/services/nl2sql.py` | 线性管线 | 五道闸门 | 1 次 | 只读连接，审计表 |
| 题库 MCP | `backend/qbank_mcp/` | 给外部 agent 的工具服务 | 工具调用结束 | 0 次 | 只写 inbox，不共享用户会话 |

两套 `StateGraph` 都没有 checkpointer；跨请求状态全在 repository（太傅消息/摘要/记忆、教练 run 轨迹），不是 agent 间消息。

## 3. 收益与代价逐项评估

| 维度 | 改成 multi-agent 的“收益” | 实际代价 | 判断 |
|---|---|---|---|
| 任务并行 | 理论上 planner / researcher / critic 可并行 | 核心链路各工具结果互为前提；写侧被 `_WRITER_LOCK` 串行化，并行退化为排队 | **负收益** |
| 响应速度 | 可将独立子任务并发 | 多 agent 增加模型调用与交接轮次；上一份 r157 语音面试分析显示热路径延迟预算只有 4–11s，多 agent 会直接恶化 | **负收益** |
| token 成本 | 可让小模型做子任务 | 每次 agent 交接都要重复系统提示与上下文；现有太傅单次问答已最多 5 次出网，教练 3–4 次；翻倍会显著增加成本 | **负收益** |
| 状态一致性 | 各 agent 独立状态更清晰 | 现有 `ToolContext`、`citations` 去重、`steps` 审计都假设单写者；拆分要重做合并与去重 | **高成本** |
| 可观测性 | 理论上可按 agent 归因 | r156 的 `ai_call_logs` 只有 `request_id` 和 `logger` 名，没有 `agent/node` 列；拆完无法回答“哪个 agent 烧了多少 token / 慢在哪” | **先补基建** |
| 安全边界 | 各 agent 最小权限 | r115 出网登记是集合相等断言；新 agent 若自己写 httpx 就红，必须走注入的 `AIClient`；r122 护栏目前只在路由层，agent 间交接默认绕过 | **高成本** |
| 测试稳定性 | 各 agent 可单测 | `test_r83_taifu_agent.py` / `test_coach_agent.py` 把 `client.calls`、`plan/tool/reflect` 顺序、`capped/done` 先后钉成契约；拆分要重写断言或保留兼容层 | **高成本** |
| 产品表达力 | 可引入“多角色讨论” | 产品是证据型工作台，明确不产出匹配分/百分比；多角色辩论容易生成无法回溯的“观点”，与“可回溯证据”口径冲突 | **负收益** |

## 4. 哪些可以独立，哪些不该拆

### 适合独立 agent / 工具化（外围、无强共享状态）

1. **题库投稿**：`backend/qbank_mcp/` 已经是独立 stdio 服务、零网络、只写 inbox，不与用户会话共享状态。它就是“外部 agent 可调用的能力”，不需要再包一层多 agent。
2. **JD 分析**：`backend/app/services/jd_match.py::match_jd` 是零 AI 纯函数，输入只有 `jd_text` 与岗位模型。工具化即可，不需要自己的 LLM 循环。
3. **报告两段 AI 补文案**：`report/diagnosis.py` 的 476/615 两处彼此独立且失败降级；可以做成同一 agent 内并行工具调用，但不该变成两个各自持有用户快照的 agent。
4. **雷达采集器**：已经是 `asyncio.gather` 并行，且没有模型自主决策。拆成“每个源一个 agent”只增加出网点与调度状态，没有收益。

### 不适合拆（核心、单写者强耦合）

1. **太傅问答**：`ToolContext` 的懒加载简历、`memories` 去重与 `MEMORY_ITEMS_PER_TURN=2`、`CITATION_LIMIT=5` 都在一个节点里顺序维护。
2. **教练编排**：`steps` 是有序审计轨迹并落库回放，引用白名单 `w*/t*/q*/p*/l*` 由工具结果产生；并行分支会让轨迹与引用双重漂移。
3. **面试追问**：按 `turn/follow_up_count` 推进，低分强制换题；用户驱动的多轮状态机，天然顺序。
4. **简历润色/画像生成**：版本链与异步任务幂等依赖单一写者。

## 5. 如果坚持要上，必须先补三件基建

1. **可观测维度**：给 `ai_call_logs` 增加 `agent` / `node` / `stage` 字段，并同步 `insert_ai_call_log()`、`ai_usage_summary()`、r156 测试；否则成本与延迟无法归因。
2. **共享状态协议**：明确单写者、预算与终止判据。现在只有 `MAX_TOOL_ROUNDS=3` 与 `MAX_ACT_ROUNDS=2` 这种单层上限；多 agent 需要全局预算、去重合并与引用白名单合并规则。
3. **安全与测试迁移**：更新 r115 出网登记与 r122 护栏覆盖面；保留现有单 agent 路径作为兼容层，再逐步迁移 `test_r83_taifu_agent.py` / `test_coach_agent.py` 的轮次与顺序断言。

## 6. 建议路径

- **P0（推荐立即做）**：保持太傅、教练单 agent 不变；把 r156 的 token/TTFT 按模块拆分观测先补上（至少用 logger 名 + request_id 做粗粒度报表），让“是否值得拆”变成数据问题。
- **P1（低风险收益）**：JD 分析纯函数工具化；报告两段补文案改为同一 agent 内的并行工具调用；题库 MCP 作为独立 agent 能力继续完善。
- **P2（仅在数据支持时）**：若观测显示某节点长期占用 >50% 延迟或 token，再针对该节点做“子 agent”实验，并要求保留单 agent 回退开关与现有测试契约。

## 7. 一句话判断

这不是“agent 太少所以能力不足”的项目，而是“单 agent + 闭集工具 + 单一出网口”刻意收敛了安全与审计边界；在没有可观测维度证明瓶颈在编排层之前，改成 multi-agent 主要是增加复杂度，不是增加能力。
