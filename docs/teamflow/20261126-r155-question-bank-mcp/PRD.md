# r155：题库 MCP 服务

## 背景

题库已有完整的离线合并链（`question_merge` / `question_shuffle`）和门禁常量，但这些能力只以 CLI 形式存在；其他 Agent 想查询题目、判断题目是否重复、补充题目时，只能读仓库文件或自己复刻校验逻辑，容易绕开闭集与门禁。仓库内此前没有任何 MCP 服务端实现。

## 目标

把题库能力封装成一个本地 stdio MCP 服务，供其他 Agent：

1. **查**：统计分布、按闭集/关键词检索、按 ID 取题；
2. **补**：校验候选、查重、生成 staging 格式、投稿到 inbox；
3. **验**：只读复核字节门禁、显式 dry-run 预览重算结果。

## 非目标

- 不让 Agent 直接改权威 `backend/app/seed/questions.json`，也不自动改测试里的门禁常量；
- 不做 HTTP / SSE transport，只做 stdio（本地进程，符合气隙零遥测约束）;
- 不把 MCP SDK 塞进生产 `requirements.txt`，避免污染生产镜像；
- 不新增题库来源或题目，本轮不改动 seed 内容。

## 使用方与场景

- **其他 Agent 出题**：先 `list_closed_sets` 取闭集 → `question_stats` 看缺口 → `validate_candidate` + `duplicate_scan` → `submit_candidate` 投稿；
- **维护者合并**：评审 inbox → 把候选登记为新 staging source 并刷新门禁常量 → `rebuild_seed(dry_run=true)` 预览 → `rebuild_seed(false, true)` 落盘 → `check_gate` 复核；
- **问答/诊断 Agent**：只读调用 `search_questions` / `get_question`，默认拿不到答案与解析，需显式 `include_answer=true`。
