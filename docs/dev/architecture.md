# Sub2API 架构

> 只写稳定的结构与边界；易变细节以代码为准。事实来自 `backend/`、`frontend/` 目录结构与关键文件的职责注释。

## 1 上下文

Sub2API 是一个 AI API 网关：把上游多家模型服务商（OpenAI、Anthropic/Claude、Gemini、Grok/xAI、国产供应商等）的账号统一成 OpenAI/Claude/Gemini 兼容协议转发给下游用户，并在转发链路中做分组、倍率、配额与计费。

| 外部方 | 交换什么 | 协议 |
|---|---|---|
| 下游客户端（SDK/CLI/App） | 模型调用（chat/messages/responses/images/videos 等） | OpenAI / Claude / Gemini 兼容 HTTP（见 [api/README.md](../api/README.md)） |
| 上游模型供应商 | 转发请求、读取模型列表/额度 | 各家原生 HTTP（`backend/internal/pkg/{openai,claude,gemini,anthropic,xai,...}`） |
| OAuth 身份源 | 登录与账号绑定（GitHub/Google/LinuxDo/WeChat/OIDC/DingTalk） | OAuth 2.0 |
| 支付渠道 | 充值回调（EasyPay/Alipay/Wxpay/Stripe/Airwallex） | Webhook（见 [PAYMENT.md](../PAYMENT.md)） |

## 2 策略

- 总体做法：单进程 Go 服务（Gin）做网关 + 面板，前端 Vue 3 单页应用在发行时嵌入后端（`go build -tags embed`）；PostgreSQL 存业务数据、Redis 存缓存/限流/队列。
- 关键取舍（如模型定价同步、上游计费核对、跨渠道端到端验证）见 [decisions/](../decisions/INDEX.md)。

## 3 构建块

### 3.1 后端分层

| 层 | 目录 | 职责 |
|---|---|---|
| 路由 | `backend/internal/server/routes/` | 注册 HTTP 端点，把请求交给 handler（auth.go / user.go / admin.go / gateway.go / payment.go / model_plaza.go / custom_admin_keys.go / common.go） |
| 中间件 | `backend/internal/server/middleware/` | 认证（jwt/admin/api_key/optional_jwt/step_up）、限流、审计、安全头、请求体上限 |
| 处理器 | `backend/internal/handler/` | 请求解析与响应编排（`admin/` 子包承载管理面） |
| 服务 | `backend/internal/service/` | 业务逻辑：账号调度、分组、计费、用量、支付、订阅 |
| 仓储 | `backend/internal/repository/` | 数据访问、缓存、备份、调度 outbox |
| 数据模型 | `backend/ent/schema/` | Ent ORM 实体定义（生成代码在 `backend/ent/`） |
| 配置 | `backend/internal/config/` | 配置加载、默认值、校验（`config.go`） |
| 领域 | `backend/internal/domain/` | 平台枚举、常量、领域类型 |
| 集成 | `backend/internal/pkg/` | 上游协议客户端（openai/claude/gemini/anthropic/oauth/httpclient 等）、错误/响应封装、工具 |
| 插件 | `backend/pkg/pluginapi/v1/plugin.proto` | 本地进程插件 gRPC 契约 |

### 3.2 前端结构

`frontend/src/`：`views/`（87 个 `.vue`，按 admin/auth/user/public/setup 分区）、`components/`（通用 + 业务组件）、`api/`（后端调用面，含 `admin/*.ts`）、`router/`、`stores/`、`i18n/`（en/zh）、`styles/`、`assets/icons/`。详见 [ui/README.md](../ui/README.md)。

### 3.3 外部依赖

| 依赖 | 用途 |
|---|---|
| PostgreSQL | 业务数据、迁移（`backend/migrations/*.sql`） |
| Redis | 缓存、限流、批量图片队列、调度状态 |
| 上游模型供应商 API | 模型推理、额度查询 |
| 支付渠道 Webhook | 充值确认 |

## 4 运行时（主数据流）

一条网关请求依次经过：

1. 入口路由（`/v1`、`/v1beta`、根别名）→ 请求体上限、客户端请求 ID、入站端点归一化中间件（`gateway.go`）。
2. API Key 鉴权（`api_key_auth.go`）→ 从 Key 解析所属分组与平台。
3. 分组模型白名单准入 + 复合路由改写（`group_model_allowlist.go`、`compositeTarget`）。
4. 调度：按分组平台与账号可用性选上游账号（`backend/internal/service/` 账号调度）。
5. 转发到上游并流式回传；计费/用量在 handler 层结算（倍率、配额、订阅、余额）。
6. 用量与错误经 outbox/worker 落库（`gateway.usage_record` 配置，见 [config.md](config.md)）。

## 5 部署

| 运行单元 | 启动方式 | 出处 |
|---|---|---|
| 单体服务（嵌入前端） | `backend/Makefile` 的 `build-embed` → `bin/server` | `backend/Makefile:14` |
| Docker 镜像 | 根 `Dockerfile` 多阶段构建（前端 → Go embed → 精简镜像） | `Dockerfile` |
| Compose 编排 | `deploy/docker-compose.yml`（含 PG/Redis） | `deploy/` |
| 一键脚本 | `deploy/install.sh`、`deploy/docker-deploy.sh`、`deploy/apple-container.sh` | `deploy/` |

## 6 横切概念

- 日志：`log.*` 配置控制级别/格式/轮转/采样（`backend/internal/config/config.go` setDefaults）。上游错误体日志有长度上限并脱敏（`logredact`）。
- 配置：见 [config.md](config.md)。
- 错误处理：内部错误统一信封，协议面错误按上游协议格式透传，见 [api/models.md](../api/models.md)。
- 安全与权限：JWT/Admin API Key/API Key/step-up 2FA 分层认证；凭据类配置只登记存放位置（见 [config.md](config.md)「凭据只登记位置」）。
