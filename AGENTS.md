# Sub2API 与 NewAPI 运维工程规范

## 核心环境与资产
- 部署主机：`<host>`（生产部署目标，具体地址放 `.opencode/local/`）
- 涉及服务：Sub2API、NewAPI
- 接口形式：OpenAI 兼容协议转发、反向代理与额度计费

## 业务要求

规则类要求已抽到 `docs/decisions/`，本节只留一句摘要；原话、理由与确认方式见各决策记录。

1. 模型费率调整先核对上游实际扣费规则，防定价倒挂或多倍扣除 → [2026-11-20-rate-change-verify-upstream-billing.md](docs/decisions/2026-11-20-rate-change-verify-upstream-billing.md)
2. 跨渠道转发需端到端联通与流式输出验证，响应头与前缀缓存要对上 → [2026-11-20-cross-channel-e2e-streaming.md](docs/decisions/2026-11-20-cross-channel-e2e-streaming.md)
3. 日志排查过滤敏感 Token 与授权标头，禁止泄露凭据 → [2026-11-20-log-secret-redaction.md](docs/decisions/2026-11-20-log-secret-redaction.md)
4. 涉及 upstream PR 合并先核查冲突与依赖版本再拉取 → [2026-11-20-upstream-merge-precheck.md](docs/decisions/2026-11-20-upstream-merge-precheck.md)

## 技术栈与目录

- 后端 Go（Gin/Gorm），前端 Vue 3 + Vite + TypeScript，PostgreSQL 15+ / Redis 7+。
- `backend/`、`frontend/`、`deploy/`（Compose 与部署模板）、`docs/`；后端 `go build`/`go test ./...`，前端 `npm run build`/`npm run test`。

<!-- opencode-bootstrap v4 preset=backend modules=records,dev,frontend,api,protocol,ops policy=local
运行态：`.opencode/{plans,state,local,tmp}`（本机，不进 Git，worktree 不可见）。
记录：决策 `docs/decisions/`，开发记录 `docs/devlog/`，计划与状态 `docs/plan/`；写法见 `docs/dev/workflow.md`。
项目事实以本文件正文为准，由 `/init` 维护；此块由 project-bootstrap 管理，勿手改。 -->
