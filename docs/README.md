# Sub2API 文档总目录

> 本文件是 `docs/` 的入口：先按读者找入口，再按模块查应有文档。已有文档只做摘要与链接，不重抄内容；事实以代码与根 [`AGENTS.md`](../AGENTS.md) 为准。生成于 2026-11-20，之后由项目自己维护。

## 1 按读者找入口

| 读者 | 先读 | 再读 |
|---|---|---|
| 新接手开发 | [开发指南](../DEV_GUIDE.md) | [docs/dev/](dev/README.md)、[根 README](../README.md) |
| 部署与运维 | [根 README](../README.md)、[docs/ops/](ops/README.md) | [支付配置](PAYMENT_CN.md)、[管理员密钥](admin-api-keys.md) |
| 集成方（模型/支付/图片/视频） | [出站传输插件](PLUGIN_DEVELOPMENT.md)、[接口入口](api/README.md) | [支付对接](ADMIN_PAYMENT_INTEGRATION_API.md)、[异步图片任务](ASYNC_IMAGE_TASKS.md)、[Seedance](seedance-api.md) |
| 前端与设计 | [页面与样式入口](ui/README.md) | [design-system](ui/design-system.md) |
| 通讯/固件/插件开发 | [协议链路总表](protocol/README.md) | [管理端 WS](protocol/admin-ops-ws.md)、[插件 gRPC](protocol/transport-plugin-grpc.md)、[插件开发](PLUGIN_DEVELOPMENT.md) |
| 主控与验收 | [当前状态](plan/STATUS.md)、[路线](plan/ROADMAP.md) | [决策记录](decisions/README.md)、[开发记录](devlog/README.md) |

## 2 已有文档（迁移前既有，保持原样）

### 2.1 仓库根

| 文件 | 内容 |
|---|---|
| [README.md](../README.md) | 项目介绍、功能与快速开始（英文主入口） |
| [README_CN.md](../README_CN.md) | 中文版项目介绍 |
| [README_JA.md](../README_JA.md) | 日文版项目介绍 |
| [DEV_GUIDE.md](../DEV_GUIDE.md) | 开发环境、常见坑点与注意事项 |
| [AGENTS.md](../AGENTS.md) | 工程规范、业务要求与 v4 受控块（项目事实正文） |

### 2.2 `docs/` 既有文档

| 文件 | 内容 |
|---|---|
| [admin-api-keys.md](admin-api-keys.md) | 受限管理员 API 密钥：创建、权限规则、IP 限制与使用方式 |
| [ADMIN_PAYMENT_INTEGRATION_API.md](ADMIN_PAYMENT_INTEGRATION_API.md) | 外部支付系统对接 Admin API（中英双语） |
| [PAYMENT.md](PAYMENT.md) | 内置支付系统配置指南（英文） |
| [PAYMENT_CN.md](PAYMENT_CN.md) | 内置支付系统配置指南（中文） |
| [ASYNC_IMAGE_TASKS.md](ASYNC_IMAGE_TASKS.md) | OpenAI 兼容异步图片任务端点与行为 |
| [BATCH_IMAGE_MVP.md](BATCH_IMAGE_MVP.md) | 批量图片生成 MVP（Gemini/Vertex） |
| [COMPOSITE_GROUPS.md](COMPOSITE_GROUPS.md) | 复合分组的模型路由与账号平台 |
| [seedance-api.md](seedance-api.md) | Seedance 原生异步视频任务 API 与配置 |
| [PLUGIN_DEVELOPMENT.md](PLUGIN_DEVELOPMENT.md) | 插件开发、打包、发布与 gRPC 契约说明 |
| [channel-monitor-v2-safe-defaults.md](channel-monitor-v2-safe-defaults.md) | 渠道监控 V2 安全默认值与渐进回填方案 |
| [OPENAI_GPT55_RETIREMENT.md](OPENAI_GPT55_RETIREMENT.md) | GPT-5.5 在 Codex 账号上的退役处理 |
| [legal/admin-compliance.zh.md](legal/admin-compliance.zh.md) | 部署与运营合规承诺（中文） |
| [legal/admin-compliance.en.md](legal/admin-compliance.en.md) | 部署与运营合规承诺（英文） |

## 3 v4 骨架（本次迁移新增，按模块）

未到起写时机的文档只在表中登记，不预建空文件。

| 文档 | 读者 | 路径 | 状态 |
|---|---|---|---|
| 路线与里程碑 | 主控、全体 | [plan/ROADMAP.md](plan/ROADMAP.md) | 已建 |
| 当前状态 | 主控、全体 | [plan/STATUS.md](plan/STATUS.md) | 已建 |
| 待决问题 | 主控、全体 | [plan/OPEN-QUESTIONS.md](plan/OPEN-QUESTIONS.md) | 已建 |
| 会话提示词 | 主控、接手者 | [plan/SESSION-PROMPT.md](plan/SESSION-PROMPT.md) | 已建 |
| 决策记录 | 全体 | [decisions/README.md](decisions/README.md) | 已建 |
| 开发记录 | 执行者、主控 | [devlog/README.md](devlog/README.md) | 已建 |
| 开发文档 | 接手开发 | [dev/README.md](dev/README.md) | 已建 |
| 配置项规范 | 开发、运维 | [dev/config.md](dev/config.md) | 已建 |
| 测试数据规范 | 开发、测试 | [dev/testdata.md](dev/testdata.md) | 已建 |
| 发布与回滚 | 开发、运维 | [dev/release.md](dev/release.md) | 已建 |
| 页面清单与样式 | 前端、设计 | [ui/README.md](ui/README.md) | 已建 |
| 前端样式规范 | 前端、设计 | [ui/design-system.md](ui/design-system.md) | 已建 |
| 接口契约 | 集成方、开发 | [api/README.md](api/README.md) | 已建 |
| 通讯协议规格 | 固件、驱动、后端、集成方、测试 | [protocol/README.md](protocol/README.md) | 已建 |
| 安装、升级与排障 | 运维 | [ops/README.md](ops/README.md) | 已建 |

## 4 记录约定

- 决策一条一个文件，放在 `docs/decisions/`；根 `AGENTS.md` 只留摘要与链接。写法见 [decisions/README.md](decisions/README.md)。
- 开发记录一个任务一个文件，放在 `docs/devlog/`；写法见 [devlog/README.md](devlog/README.md)。
- 索引（`decisions/INDEX.md`、`devlog/INDEX.md`）只在主仓跑 `project_docs.py index` 重建，不在 worktree 手写。
- 文档断链检查：`python3 scripts/check_doc_links.py --root .`。

## 5 不适用与暂缺

- 「产品手册 / SOP / 交付验收 / 硬件 HIL / 调研专题」等模块本次未启用：不适用，需要时再开模块补文档。
- 机读寄存器表暂缺：当前两条链路（WebSocket、gRPC）没有寄存器口径，见 [protocol/README.md](protocol/README.md)「参数与机读表」。
