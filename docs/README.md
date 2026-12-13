---
status: draft
owner: Dev Team
---

# Docs Index

## Project

**new-api** 是由 QuantumNous 维护的自托管 Go AI API 网关，聚合 40+ 上游 AI 模型服务（OpenAI、Anthropic Claude、Google Gemini、Azure OpenAI、AWS Bedrock、Vertex AI 等），提供统一协议中继、用户与令牌管理、多维计费与订阅、限流、JavaScript 任务插件以及 React 控制台与 Electron 桌面端。

## Current Phase

- 当前阶段：文档体系初始化完成，技术事实已按当前代码库核对，产品规划与团队排期类字段待负责人补充（见 `50-planning/` 与各 `draft` 文档的待核实项）。
- 当前重点：保持多 Go 模块独立构建（主模块、`relaykit/`、`tokenkit/`、`pluginkit/`）、三库兼容（SQLite/MySQL/PostgreSQL + 可选 ClickHouse 日志库）、计费安全不变量与前端组件复用规范。
- 当前禁止：未获用户明确要求不得在 `docs/` 或 `plugins/` 新增文档；绝不修改或删除受保护项目标识（`new-api`、`QuantumNous`）；未经授权不得读取或修改受保护目录（`60-marketing/`、`70-research/`、`99-archive/`）。

## Read First（按任务读取）

每次先读根目录 [`AGENTS.md`](../AGENTS.md)、本索引与 [`00-context/硬约束.md`](./00-context/硬约束.md)。按任务选择相关资料，可组合，不重复加载。首次了解项目先读 [`00-context/项目简介.md`](./00-context/项目简介.md)。写文档前先读目标目录的 `README.md`。

| 任务 | 按需阅读 |
| --- | --- |
| 网关中继、协议转换与渠道适配 | [`架构概览`](./20-architecture/架构概览.md)、[`分层设计`](./20-architecture/分层设计.md)、[`网关中继模块`](./20-architecture/modules/网关中继模块.md)、[`中继请求与计费结算`](./20-architecture/flows/中继请求与计费结算.md)、[`docs/openapi/relay.json`](./openapi/relay.json) |
| 计费、额度、定价或用量提取（强制门禁） | 必先通读 [`.agents/rules/billing.md`](../.agents/rules/billing.md)，再查 [`计费与额度模块`](./20-architecture/modules/计费与额度模块.md)、[`pkg/billingexpr/expr.md`](../pkg/billingexpr/expr.md) |
| 认证、会话、OAuth、Passkey 或权限 | [`docs/authentication.md`](./authentication.md)、[`鉴权与权限模块`](./20-architecture/modules/鉴权与权限模块.md)，并核对 OWASP ASVS 要求（见 `AGENTS.md`） |
| JavaScript 任务插件与插件运行时 | 必先通读 [`pluginkit/v1.md`](../pluginkit/v1.md)（含 [`v1.schema.json`](../pluginkit/v1.schema.json) 与 [`v1.d.ts`](../pluginkit/v1.d.ts)），再查 [`任务插件模块`](./20-architecture/modules/任务插件模块.md)、[`异步任务插件执行`](./20-architecture/flows/异步任务插件执行.md) |
| 数据库模型、迁移与兼容性 | [`数据模型`](./20-architecture/数据模型.md)、[`硬约束`](./00-context/硬约束.md)（三库实测矩阵要求） |
| 前端界面、组件复用与 i18n | 必先通读 [`web/AGENTS.md`](../web/AGENTS.md)，再查 [`前端控制台模块`](./20-architecture/modules/前端控制台模块.md)、[`页面清单`](./90-ui-ux/页面清单.md)、[`交互模式`](./90-ui-ux/交互模式.md)、[`translation-glossary.md`](./translation-glossary.md) |
| 本地开发、测试命令与代码规范 | [`环境搭建`](./30-engineering/环境搭建.md)、[`命令清单`](./30-engineering/命令清单.md)、[`AI编码指南`](./30-engineering/AI编码指南.md) |
| 部署、多节点拓扑与运维排障 | [`部署架构`](./20-architecture/部署架构.md)、[`环境说明`](./40-operations/环境说明.md)、[`运维手册`](./40-operations/运维手册.md)、[`构建与发布`](./30-engineering/构建与发布.md) |
| 产品能力、业务流程与验收 | [`需求清单`](./00-context/需求清单.md)、[`业务流程`](./10-product/业务流程.md)、[`验收标准`](./10-product/验收标准.md) |

完成代码变更后按 diff 核对行为、命令、接口和路径引用。可用 `docs-check` 做只读评审，或按授权同步已验证事实。无影响无需修改文档。涉及 `50-planning/` / `80-dev/` 收敛归档须走确认清单。

## Directory Map

- 初次阅读：[`项目简介`](./00-context/项目简介.md) → [`架构概览`](./20-architecture/架构概览.md) → [`分层设计`](./20-architecture/分层设计.md) → 目标模块文档 → 关键流程。
- 状态约定：`draft` 只作线索（须核对代码或负责人）；`current` 可在声明范围内指导开发；`deprecated` 先查替代位置；`historical` 仅按授权追溯。
- 目录规范：创建或更新非保护目录文档前先读对应目录的 `README.md`（[`00-context`](./00-context/README.md)、[`10-product`](./10-product/README.md)、[`20-architecture`](./20-architecture/README.md)、[`30-engineering`](./30-engineering/README.md)、[`40-operations`](./40-operations/README.md)、[`50-planning`](./50-planning/README.md)、[`80-dev`](./80-dev/README.md)、[`90-ui-ux`](./90-ui-ux/README.md)）。
- 存量文档保留在原路径不改名，包括 [`authentication.md`](./authentication.md)、[`channel/other_setting.md`](./channel/other_setting.md)、[`installation/BT.md`](./installation/BT.md)、[`ionet-client.md`](./ionet-client.md)、[`openapi/api.json`](./openapi/api.json)、[`openapi/relay.json`](./openapi/relay.json)、[`plugin-api/README.md`](./plugin-api/README.md) 及 [`translation-glossary.md`](./translation-glossary.md) 等。

## 保护目录

- `60-marketing/`、`70-research/`、`99-archive/`：除非用户明确要求或授权，本仓库所有脚本、命令、AI 指令和自动检查都必须显式排除这些目录，不得主动读取其中任何文件内容；结构检查只允许确认约定路径存在。
- `60-marketing/`、`70-research/`：未经用户明确授权，不读取内容，不执行创建、修改、移动、重命名或删除。
- `99-archive/`：日常任务不读取、不处理；用户确认收敛清单后，仅授权读取本次移动所需的说明和目标位置并新增清单内归档，已有归档文件不得自动更新。
- 自动检查只确认上述路径是否存在，不打开文件内容。

## 开发、交付与归档

- 写作前读 [`文档编写规范`](./30-engineering/文档编写规范.md)，架构导航见 [`架构概览`](./20-architecture/架构概览.md)，打包入口与凭据见 [`构建与发布`](./30-engineering/构建与发布.md)。
- 临时实施计划、问题排查和验证统一放 `80-dev/`（`YYYY-MM-DD-中文主题.md`），结束时写状态（`completed` / `cancelled`）与 `completed-at`，满 7 个自然日进入归档候选；`50-planning/` 仅固定维护 [`路线图`](./50-planning/路线图.md) 与 [`变更记录`](./50-planning/变更记录.md)。
- 归档前列出完成证据、已同步与待修订章节、冲突、遗留项、源与归档路径；仅经用户确认后执行本批编辑、验证并移动源文件。
