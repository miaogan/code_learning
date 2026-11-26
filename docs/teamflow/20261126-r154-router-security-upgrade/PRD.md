# r154：升级 react-router 消除安全审计告警

## 背景

`npm audit` 报告 `react-router` / `react-router-dom` 两条 moderate 漏洞，影响范围 `6.0.0 – 7.17.0`：

1. **开放重定向**：`<Link>` / `useNavigate` 对反斜杠路径处理不当，可绕过 CVE-2025-68470 的修复（GHSA 对应 `>=6.0.0 <7.18.0`）。
2. **任意构造器注入**：SSR hydration 的 `deserializeErrors()` 可注入构造器（`>=6.4.0 <7.18.0`）。本项目是纯浏览器端 `BrowserRouter`，第二条不在实际调用路径上，但依赖扫描不区分调用路径。

修复版本：`react-router-dom` / `react-router` **7.18.7**。

CI 的 `npm audit --omit=dev --audit-level=high` 只卡 high 及以上，这两条 moderate 原本不会让流水线变红；本次按「消除审计告警」的要求主动清零生产依赖告警。

## 目标 / 非目标

- **目标**：把 `frontend/package.json` 与 `package-lock.json` 中的 `react-router-dom` 升到 `^7.18.7`，连带 `react-router@7.18.7`，使生产依赖审计归零。
- **非目标**：不改路由结构、页面行为、HTTP 契约；不迁移到 data router / `RouterProvider`；不顺带升级 devDependencies（vite / vitest / typescript-eslint 等另行评估）。

## 兼容性与方案

- React Router v7 的 `react-router-dom` 是对 `react-router` 的再导出，v6 的声明式 API（`BrowserRouter` / `Routes` / `Route` / `Link` / `NavLink` / `Navigate` / `useNavigate` / `useLocation` / `useSearchParams` / `useParams` / `state`）保持可用，源码无需改写。
- v7 要求 Node `>=20`、React `>=18`：CI 用 Node 22，项目用 React 18.3.1，均满足。
- 变更仅两处：`frontend/package.json` 的版本范围、`frontend/package-lock.json` 的依赖树（移除 `@remix-run/router`，新增 `react-router@7.18.7` 与 `cookie@1.1.1`）。

## 残留风险

- 这是跨大版本升级，类型检查与构建无法覆盖全部运行时行为；验收以全量单测 + 生产构建为准，页面行为回归需在部署后按常规走查确认。
- 全量 `npm audit` 仍有 13 条 **dev-only** 告警（vite / vitest / esbuild / tinypool / @typescript-eslint/*），不进构建产物，也不在 CI 生产依赖审计门禁内；本次不动。
