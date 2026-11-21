# 测试数据与执行纪律

> 事实来自后端测试分层（`backend/Makefile` 的 `test-unit`/`test-integration`/`test-e2e`）、前端 vitest、以及 `deploy/tests/` 下的 fixtures。

## 1 测试分层

| 层 | 命令 | 出处 | 说明 |
|---|---|---|---|
| 后端单测 | `go test -tags=unit ./...` | `backend/Makefile:17-18` | 无外部依赖 |
| 后端集成测试 | `go test -tags=integration ./...` | `backend/Makefile:20-21` | 需本地 PG/Redis（见 DEV_GUIDE.md 环境配置） |
| 后端 E2E | `./scripts/e2e-test.sh` 或 `go test -tags=e2e ./internal/integration/...` | `backend/Makefile:23-27` | 需本地服务器运行 |
| 前端单测 | `pnpm --dir frontend exec vitest run` | 根 `Makefile:57-58` | 关键用例清单在 `FRONTEND_CRITICAL_VITEST` |
| 前端 lint/类型 | `pnpm lint:check` + `pnpm typecheck` | 根 `Makefile:52-54` | `vue-tsc --noEmit` |

## 2 fixtures 与测试数据

- `deploy/tests/fixtures/bin/{container,curl}`：部署脚本测试用的可执行替身（`deploy/tests/`），供 compose/安全/简单模式等脚本测试使用。
- `deploy/tests/*.sh`：apple-container、docker-compose 环境、安全、运行时资源等部署级测试。
- 后端集成测试的测试数据以代码内构造 + 测试库为主，未设独立 `testdata/` 目录（未核实有统一 fixtures 目录；如需新增大文件 fixtures，参照 `deploy/tests/fixtures/` 的做法）。

## 3 执行纪律

- 日常只跑改动相关的定向测试，加契约 / 断链等快检；全量只在里程碑或明确要求时跑。
- 前端关键用例（`FRONTEND_CRITICAL_VITEST`，根 `Makefile:3-33`）覆盖 i18n、API client、token 刷新、密钥批量编辑、渠道监控 V2 等高风险模块。
- 时序敏感用例不加固定等待，用通道、条件轮询或假时钟；禁止靠拉长超时换绿。
- 测试明确失败时不 push、不打 tag、不发布。
- 后端接口改动的反向契约校验：断链检查 `python3 scripts/check_doc_links.py --root .`。

## 4 未覆盖清单

| 未覆盖项 | 原因 | 替代验证 |
|---|---|---|
| 真实上游供应商联调 | 需真实账号/额度 | 集成测试用 stub/录制的账号响应；上线前人工端到端验证（见 [decisions/](../decisions/INDEX.md) 跨渠道端到端决策） |
| 真机前端渲染 | 无固定真机环境 | vitest 组件测试 + 构建产物人工抽查 |
