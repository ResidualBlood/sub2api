# 约定

> 团队约定在根 [AGENTS.md](../../AGENTS.md)；本文件补充开发细节，冲突时以 AGENTS.md 为准。提交风格以 `git log` 的实际提交为准。

## 分支与提交

- 分支：主仓默认分支为唯一集成线；本任务在独立 worktree 分支（`worktree-flow/fill-skeleton`）上工作，合入由主控完成。
- 提交信息：沿用 Conventional Commits 风格，`git log` 里可见 `fix(...)`、`feat(...)`、`chore(...)`、`docs(...)`、`test(...)` 前缀（如 `fix(gemini): …`、`chore: sync upstream …`）。
- 一个提交只做一件事；代码与对应文档/开发记录同一提交。

## 目录职责

| 目录 | 放什么 |
|---|---|
| `backend/` | Go 服务（`cmd/server` 入口、`internal/` 分层、`ent/` 数据模型、`migrations/`） |
| `frontend/` | Vue 3 单页应用 |
| `deploy/` | Compose、Docker、systemd、安装脚本、部署文档 |
| `docs/` | 文档；运行态与生成物不进 Git |
| `.github/` | CI/发布/安全扫描工作流 |

## 代码风格与检查

- 后端：`gofmt`/`goimports` + `golangci-lint run ./...`（CI 用 v2.13，本地建议同版，见 [DEV_GUIDE.md](../../DEV_GUIDE.md)）。
- 前端：`eslint` + `vue-tsc --noEmit`，包管理必须用 pnpm（`pnpm-lock.yaml` 同步提交）。
- 数据模型变更：改 `backend/ent/schema/*.go` 后必须 `go generate ./ent` 再生成（DEV_GUIDE.md 坑 9）。
- 提交前通过 `make test`（后端 + 前端关键用例）。

## 共享文件写范围

多任务并行时，下列文件同一时刻只允许一方改，冲突就地按语义合入：

| 共享文件 | 谁改 |
|---|---|
| `backend/internal/server/` 路由装配（wire/注册入口） | 接线/集成任务 |
| `backend/ent/schema/` 与 `backend/ent/`（生成） | 模型任务，生成物同批提交 |
| `.github/workflows/` | CI 接线任务 |
| 根 `Makefile`、`Dockerfile`、`.goreleaser.yaml` | 发布/构建任务 |

功能任务在自己模块内实现，不为「让接口可达」改共享装配文件。

## 禁止提交项

- 本机配置、凭据、密钥、真实地址（`.env`、口令、Token）。
- 构建产物（`backend/bin/`、`frontend/dist/`）、依赖目录、运行态文件与日志。
- 生成物（索引、报告）只由主控在主干重建。
- 本机绝对路径、与本任务无关的格式化。
