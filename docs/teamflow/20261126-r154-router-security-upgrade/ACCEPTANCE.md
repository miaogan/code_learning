# r154 验收记录（2026-11-26）

## 依赖与审计

| 检查 | 命令 | 结果 |
|---|---|---|
| 解析版本 | `npm ls react-router react-router-dom` | `react-router-dom@7.18.7` → `react-router@7.18.7` |
| 生产依赖审计（CI 门禁） | `npm audit --omit=dev --audit-level=high` | `found 0 vulnerabilities`，exit 0 |
| 全量审计 | `npm audit --json` | 13 条，全部为 devDependencies（vite / vitest / esbuild / tinypool / @typescript-eslint/*）；react-router 相关已消失 |

## 前端门禁

| 检查 | 命令 | 结果 |
|---|---|---|
| 类型检查 | `npm run typecheck` | exit 0 |
| Lint | `npm run lint`（`--max-warnings 0`） | exit 0 |
| 单元测试 | `npm test` | **57 files / 729 tests passed**，exit 0（本机 `TMP/TEMP` 指向 `frontend/.tmp/test`） |
| 生产构建 | `npm run build` | exit 0，`✓ built in 3.02s`；`index-*.js` 573.14 kB 的 chunk size 提示为存量状态，非本次引入 |

## 结论

- 生产依赖审计告警已消除，路由相关源码零改动，前端四项门禁全绿。
- 未验证项：浏览器端路由交互的手工走查（升级后由部署后常规走查覆盖）；dev-only 告警不在本次范围。
