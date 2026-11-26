# r155 技术方案

## 落点与依赖

- 服务包：`backend/qbank_mcp/`（`__init__.py` / `tools.py` / `server.py` / `__main__.py`）。
- SDK：MCP Python 2.x，用 `mcp.server.mcpserver.MCPServer`（v2 已把 FastMCP 改名），stdio transport。
- 依赖隔离：`backend/requirements-mcp.txt` 单独声明 `mcp>=2.3,<3`，**不进** `requirements.txt`；CI 的 `pip-audit` 同时扫两份清单。
- `tools.py` 不 import MCP SDK，只依赖题库既有模块；因此可以在没装 SDK 的 CI 环境直接跑 pytest。

## 工具面（11 个）

| 工具 | 语义 | 写副作用 |
|---|---|---|
| `question_stats` | 权威 seed 题量、来源/方向/子方向/题型/难度/必备度/语言分布 + 字节与 SHA | 无 |
| `list_closed_sets` | 方向/子方向/难度/必备度/题型/语言/来源/ID 前缀闭集 | 无 |
| `search_questions` | 多维筛选 + 关键词；`limit≤100`、`offset≥0`；默认不带答案/解析 | 无 |
| `get_question` | 按 ID 取单题；默认不带答案/解析 | 无 |
| `duplicate_scan` | 复用 `normalize_prompt` + 2-gram Jaccard 阈值查字面/近重复 | 无 |
| `validate_candidate` | 复用 `question_merge.normalize_record()` 校验候选，返回归一化结果但不给 ID | 无 |
| `format_candidate_for_staging` | 把已校验候选转成 staging 素材形状（answer 回到字符串） | 无 |
| `submit_candidate` | 校验 + 查重后追加到 inbox；重复默认拒绝，`force=true` 带标记收录 | 仅写 inbox |
| `list_candidates` | 倒序读 inbox 候选 | 无 |
| `check_gate` | 调用 `question_merge.check()` 与 `question_shuffle.check()`，返回字节门禁结论 | 无 |
| `rebuild_seed` | 默认 dry-run 预览；`dry_run=false & confirm=true` 才委托 `question_merge.write()` | 显式写 seed |

资源：`qbank://schema`（候选字段格式）、`qbank://workflow`（投稿到入库四步）；提示词：`contribute_question`。

## 复用与不复制

- 闭集只取 `app/services/report/rules.py` 与 `question_merge.SOURCES/ID_PREFIX`；
- 校验借用 `question_merge.normalize_record(candidate, "kb-expand", 1)`，丢弃生成的 ID——这样不登记新来源、不触发门禁常量漂移；
- 查重阈值直接取 `question_merge.NEAR_DUP_JACCARD`，不另写一份；
- 读操作只走 `question_bank.load_seed()`，不连库、不写库；`tools.py` 中没有任何 SQL。

## 安全边界

- 只有 `rebuild_seed` 能改权威 seed，且必须双重显式确认；默认 dry-run。
- `submit_candidate` 的路径是代码内的固定常量 `docs/question-bank-staging/inbox/mcp-candidates.jsonl`，调用方不能指定文件路径，避免任意写。
- `submitted_by` 截断 80 字符并去掉换行，防止 JSONL 注入换行。
- 服务进程零出网：没有 httpx/requests 调用，没有遥测；stdio 只与父进程通信。
- 候选入库仍保留人工闸门：MCP 不自动改 SOURCES / STAGING_FILES / ID_PREFIX 与测试常量。

## 接入配置（WorkBuddy / 通用 MCP 客户端）

```json
{
  "mcpServers": {
    "skillcoach-question-bank": {
      "command": "D:/work_space/code_learning/backend/.venv/Scripts/python.exe",
      "args": ["-m", "qbank_mcp"],
      "cwd": "D:/work_space/code_learning/backend",
      "env": {
        "PYTHONPATH": "D:/work_space/code_learning/backend",
        "PYTHONUTF8": "1"
      }
    }
  }
}
```
