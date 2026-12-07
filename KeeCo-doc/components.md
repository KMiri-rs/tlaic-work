# KeeCo 技术结构

> 整理日期：2026-11-11（基于 dev 分支 9f671f6）

一句话定位（来自 README）：**个人 Agent 应用**——Web 与原生客户端共享同一套会话组件，Node.js 后端提供身份、授权、执行、存储和应用能力。功能是否可用取决于所配置的后端与可信宿主。

## 总体形态

npm workspaces monorepo，全栈 TypeScript（ESM），`tsc -b` 项目引用分层编译。Node 24 + npm 11 用 `engines` + `engine-strict` 锁死。工作区：`apps/*`、`packages/*`（40+）、`src/client`、`packages/plugins/src/builtin/*/*`（内置插件）。

## 四个端 + 文档站

| 部分 | 位置 | 说明 |
|---|---|---|
| **Web 前端** | `src/client` (@keeco/client) | React 19 + antd 6 + Tailwind 4 + React Router 7 + TanStack Query，Vite 8。开发时 9901 端口，生产由网关单端口代理 |
| **桌面端** | `apps/desktop` | Electron，且不只是壳：作为**可信宿主**创建本地 owner、管理 SQLite、读写 OS keychain、companion 窗口、系统日历、通知。桌面模式下整个后端跑在 Electron 主进程里 |
| **Web 后端** | `apps/api` | 独立 Node 服务（`npm start`），PostgreSQL 部署用；路由层非常庞大（a2a、admin、agent-attachments……） |
| **移动端** | `apps/mobile` (@keeco/mobile) | Capacitor 构建 |
| **CLI** | `apps/cli` | 运维命令，如 `db migrate` |
| **文档站** | `src/documentation` | Docusaurus，构建产物经鉴权 API 提供（所以 dev 流水线里会看到它） |

## 数据与身份

- 双数据库方言：SQLite（个人本地）+ PostgreSQL（Web 部署），对应 `migrations/` 与 `migrations-sqlite/` 两套迁移，追加式。
- 实体 ID 统一由后端/可信宿主经 `@keeco/ids` 下发小写 UUID v7。
- `identity`、`secrets`（keychain）、`storage`、`quota`、审计贯穿各层——数据所有权、资源授权是硬约束。

## Agent 能力群（产品核心）

- **模型接入**：`model-gateway`（统一网关）+ `model-adapters`（真实 provider 适配；测试才用确定性 adapter，无模拟模型）
- **Agent 执行**：`agent-runtime` / `agent-protocol` / `agent-context`、`execution-plane`
- **外部协议**：`protocol-mcp`（MCP）、`protocol-a2a`（Agent-to-Agent）、`protocol-acp`
- **交互组件**：`interaction-*` 系列——Web/桌面共享的会话组件层
- **周边**：`asr`（语音）、`channels`、`automation`（自带 React 界面和 skills）、`evaluation` + `bench-skillsbench` + `traces`/`monitor`（评测与观测）

## 插件系统

基于 **Cordis**（Koishi 生态的 Node 插件框架），仓库 vendor 了 `cordis`、`cordis-plugin-loader/include`、`cosmokit`、`schemastery`，上层有 `plugins`（内置插件，含 authoring skills）、`plugin-platform`、`plugin-metadata`。dev 脚本会专门监听技能文件变更并热重启 API。

## 开发与质量工具链

- `npm run dev` = `build:server` + `scripts/dev.ts` 编排器：tsc watch → 编译完成门控（build gate）→ 启动 Electron（或 Node API）；同时管 Vite、Docusaurus 增量构建、资产监听
- 三种 dev 形态：`dev`（桌面）、`dev web`（纯浏览器，共享同一 SQLite）、`dev both`（桌面窗口 + 浏览器共用一套后端）
- `npm run check`：ESLint flat config + 自定义边界检查（`check-boundaries`、`check-public-source`、`check-style-tokens`）+ tsc + Vitest + 全量构建 + Prettier
- `allowScripts` 白名单控制哪些依赖能跑安装脚本；`vendor/` 存放打过补丁的依赖（如 zod fork），配合根 `overrides` 大量锁定传递依赖版本
- `deploy/compose.yaml` 提供 PostgreSQL 容器

## 端口速查

- `9900`：API 网关（浏览器访问 `keeco-9900.localhost:9900`，这是预留的鉴权 origin）
- `9901`：Vite 开发服务器；PostgreSQL Web dev 时 Vite 走 `5173`
