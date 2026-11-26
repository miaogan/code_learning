# r155 验收记录（2026-11-26）

## 实现清单

- 新增 `backend/qbank_mcp/`：`__init__.py`、`tools.py`、`server.py`、`__main__.py`。
- 新增 `backend/requirements-mcp.txt`（`mcp>=2.3,<3`），`.github/workflows/ci.yml` 的 pip-audit 同时扫两份清单。
- 新增 `backend/tests/test_r155_qbank_mcp.py`（8 条）。
- 新增 `docs/question-bank-staging/inbox/README.md` 与候选 inbox 目录。
- 任务夹 `docs/teamflow/20261126-r155-question-bank-mcp/`（PRD / TECH / 本文件），AGENTS.md 变更记录追加。

## 验证结果

| 检查 | 命令 | 结果 |
|---|---|---|
| 代码规范 | `.venv/Scripts/python.exe -m ruff check qbank_mcp tests/test_r155_qbank_mcp.py` | `All checks passed!` |
| 工具逻辑 | 先直接调用 8 个 `test_*` 函数；Docker 启动后补跑全量 pytest | **8/8 passed**；全量 **1362 collected / 1 skipped / exit 0** |
| 端到端协议 | `.venv/Scripts/python.exe .tmp/mcp_smoke.py`（官方 MCP 客户端走 stdio） | server `skillcoach-question-bank 1.0.0`；11 tools / 2 resources / 1 prompt；`question_stats` 返回 total=1634；`check_gate` ok=true；`rebuild_seed(dry_run=true)` changed=false |
| 双清单审计 | `pip-audit -r requirements.txt -r requirements-mcp.txt --progress-spinner off` | `No known vulnerabilities found`，exit 0 |
| 题库字节门禁（经工具） | `check_gate()` | `question_merge_check=true`、`question_shuffle_check=true` |

端到端调用到的工具与返回摘要：

- `question_stats`：`total=1634`、`seed_bytes=1563826`、`seed_sha256=bb9cccd…85bdfe`；
- `check_gate`：`ok=true`、`usable_questions=1634`；
- `rebuild_seed(dry_run=true)`：`changed=false`、`would_write_bytes=1563826`、`current_bytes=1563826`。

## 未做 / 边界

- 未向 inbox 写入任何真实候选，也未改权威 seed；题库内容与门禁常量零变化。
- 未做 HTTP / SSE transport；只支持本地 stdio。
- 未自动把 inbox 候选提升为正式 staging source，这是刻意保留的人工评审闸门。
- 本机 pytest 全量已补跑：Docker 的 `code_learning-postgres-1`（5433）就绪后，`TMP/TEMP/TMPDIR` 指到 `backend/.tmp/pytest-tmp` 绕开 Windows 系统临时目录的安全守卫噪声，**1362 collected / 1 skipped / exit 0**。首次直跑时用例已到 100%，但收尾清理触发 `safe-delete` EPERM 把退出码带成 1，非用例失败；指定项目内临时目录后消失。
