# Sub2API 开发文档

> 写给「刚接手、没读过代码」的人。事实以代码和根 [AGENTS.md](../../AGENTS.md) 为准；这里解释设计意图、约定与踩坑。

## 十分钟速览

- 项目做什么：AI API 网关，把上游多家模型账号统一成 OpenAI/Claude/Gemini 兼容协议对外分发，并在链路中做分组/倍率/配额/计费。
- 现在能跑什么：`make build` 一键编译前后端；`make test` 跑后端 + 前端关键用例；最小可运行入口 `make -C backend build`（产物 `backend/bin/server`）。
- 最近可用状态：见 [plan/STATUS.md](../plan/STATUS.md)（当前版本 `0.2.19-patch1`，上游同步点见该文件）。

## 读什么

| 文件 | 内容 |
|---|---|
| [goals.md](goals.md) | 目标、非目标、原则与张力、已知约束 |
| [architecture.md](architecture.md) | 上下文、策略、后端分层、前端结构、运行时数据流、部署、横切 |
| [conventions.md](conventions.md) | 分支提交、目录职责、共享文件写范围、代码风格、禁止提交项 |
| [pitfalls.md](pitfalls.md) | 已整理坑点（链接 DEV_GUIDE.md）与近期 git log 修复 |
| [config.md](config.md) | 配置段总览、关键默认值、凭据只登记位置 |
| [release.md](release.md) | 版本号、本地构建、goreleaser/Docker 发布、CI、回滚 |
| [testdata.md](testdata.md) | 测试分层、fixtures、执行纪律、未覆盖清单 |
| [workflow.md](workflow.md) | 执行纪律、决策/开发记录/计划状态的写法（通用流程文档） |
| [../api/README.md](../api/README.md) | HTTP 端点总表与鉴权 |
| [../ui/README.md](../ui/README.md) | 页面清单与设计系统入口 |

## 第一周

1. 读 [DEV_GUIDE.md](../../DEV_GUIDE.md) 配好本地环境（PostgreSQL 16、Redis、golangci-lint、pnpm）。
2. 跑通 `make -C backend test-unit` 与 `pnpm --dir frontend run test:run`，确认本机能跑测试。
3. 读 [goals.md](goals.md) 目标与非目标，再看 [architecture.md](architecture.md) 的运行时数据流。
4. 看 [api/README.md](../api/README.md) 端点表，挑一条网关请求跟踪代码（`gateway.go` → handler → service → repository）。
