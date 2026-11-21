# Sub2API 接口总览

> 本文件是 HTTP 接口的人读索引，事实来自 `backend/internal/server/routes/*.go` 的路由注册代码，每个端点可定位到 `文件:行`。项目没有 OpenAPI 导出，这里手写端点表，不声称存在 swagger/yaml。已有接口规格类文档（支付、异步图片、Seedance 等）只摘要 + 链接，不重抄。

## 1 鉴权方式

| 鉴权 | 载体 | 中间件出处 | 用于哪些面 |
|---|---|---|---|
| API Key | `Authorization: Bearer sk-…` | `backend/internal/server/middleware/api_key_auth.go` | 网关 `/v1`、`/v1beta`、根别名、Codex、Antigravity |
| JWT（用户） | `Authorization: Bearer <jwt>` | `backend/internal/server/middleware/jwt_auth.go` | 面板用户面（`/user`、`/keys`、`/payment` 等） |
| 管理员 JWT | `Authorization: Bearer <jwt>`（管理员角色） | `backend/internal/server/middleware/admin_auth.go` | `/admin/*` 管理面 |
| Admin API Key | `x-api-key: <admin-api-key>` | `backend/internal/server/middleware/admin_auth.go` | `/admin/*`（与管理员 JWT 二选一） |
| 可选 JWT | 无 header 放行匿名，有 header 走严格 JWT | `backend/internal/server/middleware/optional_jwt_auth.go` | `/model-plaza` |
| step-up 2FA | 已启用 TOTP 且本会话已通过 step-up | `backend/internal/server/middleware/step_up.go` | 敏感管理写操作（如代理导出、备份、插件上传） |

后端模式开关（`BackendModeUserGuard`）在开启时拦截非管理员的用户面访问，见 `backend/internal/server/middleware/backend_mode_guard.go`。错误体统一为 `{code, message, reason?, metadata?}`，详见 [models.md](models.md)。

## 2 通用端点

`backend/internal/server/routes/common.go`

| 方法 | 路径 | 用途 | 鉴权 | 出处 |
|---|---|---|---|---|
| GET | `/health` | 健康检查，返回 `{"status":"ok"}` | 无 | common.go:12 |
| POST | `/api/event_logging/batch` | Claude Code 遥测日志，直接 200 忽略 | 无 | common.go:17 |
| GET | `/setup/status` | 前端检测服务是否已完成 setup | 无 | common.go:23 |

## 3 认证与 OAuth（`/api/auth`、`/api/settings`）

`backend/internal/server/routes/auth.go`（`RegisterAuthRoutes` :16）。以下路径前缀为 `/api`（见第 9 节路由组挂载）。

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| POST | `/auth/register` | 注册（限流 5/min，Redis 故障 fail-close） | auth.go:35 |
| POST | `/auth/login` | 登录 | auth.go:38 |
| POST | `/auth/login/2fa` | 2FA 登录 | auth.go:41 |
| POST | `/auth/passkey/login/begin` / `finish` | Passkey 登录 | auth.go:44,47 |
| POST | `/auth/send-verify-code` | 发送验证码 | auth.go:50 |
| POST | `/auth/refresh` | 刷新 Token | auth.go:54 |
| POST | `/auth/logout` | 登出（公开，可撤销 Refresh Token） | auth.go:58 |
| POST | `/auth/validate-promo-code` | 校验优惠码 | auth.go:60 |
| POST | `/auth/validate-invitation-code` | 校验邀请码 | auth.go:64 |
| POST | `/auth/forgot-password` / `reset-password` | 忘记/重置密码 | auth.go:68,72 |

OAuth 登录（start/callback/complete-registration/bind-login/create-account）：LinuxDo（auth.go:75-162）、GitHub（:79-100）、Google（:90-100）、WeChat（:108-180）、OIDC（:181-209）、DingTalk（:210-238）；`/oauth/pending/*` 为待完成账户补齐流程（:121-144）。

| 方法 | 路径 | 用途 | 鉴权 | 出处 |
|---|---|---|---|---|
| GET | `/settings/public` | 公开设置（按 IP 限流） | 无 | auth.go:246 |
| GET | `/settings/email-unsubscribe` | 退订通知邮件 | 无 | auth.go:247 |
| GET | `/auth/me` | 当前用户信息 | JWT | auth.go:257 |
| POST | `/auth/revoke-all-sessions` | 撤销所有会话 | JWT | auth.go:259 |
| POST | `/auth/oauth/bind-token` | 准备 OAuth 绑定 Cookie | JWT | auth.go:260 |

## 4 用户面（`/user`、`/keys`、`/groups`、`/channels`、`/usage` 等）

`backend/internal/server/routes/user.go`（`RegisterUserRoutes` :12），均需 JWT。

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| GET/PUT | `/user/profile`、`/user` | 读取/更新资料 | user.go:31,33 |
| PUT | `/user/password` | 改密码 | user.go:32 |
| GET | `/user/aff`、POST `/user/aff/transfer` | 返利与转入余额 | user.go:34,35 |
| POST | `/user/account-bindings/email/send-code`、`/email` | 绑定邮箱身份 | user.go:36,37 |
| DELETE | `/user/account-bindings/:provider` | 解绑身份 | user.go:38 |
| GET | `/user/api-keys/:id/usage/daily` | 单个 Key 每日用量 | user.go:40 |
| GET | `/user/platform-quotas` | 平台配额 | user.go:41 |
| POST | `/user/notify-email/{send-code,verify}`、PUT `/toggle`、DELETE | 通知邮箱管理 | user.go:46-49 |
| GET/POST | `/user/totp/*` | TOTP 2FA 状态/设置/启用/停用/step-up | user.go:55-62 |
| GET/POST/PATCH/DELETE | `/user/passkeys*` | Passkey 管理 | user.go:67-71 |
| GET/POST/PUT/DELETE | `/keys`、`/keys/:id` | API Key 管理 | user.go:78-82 |
| GET | `/groups/available`、`/groups/rates` | 可用分组与倍率 | user.go:88,89 |
| GET | `/channels/available` | 可用渠道 | user.go:95 |
| GET | `/usage`、`/usage/errors`、`/usage/stats`、`/usage/dashboard/*` | 用量与仪表盘 | user.go:102-112 |
| GET/POST | `/announcements`、`/announcements/:id/read` | 公告 | user.go:118,119 |
| POST | `/redeem`、GET `/redeem/history` | 卡密兑换 | user.go:125,126 |
| GET | `/subscriptions`、`/active`、`/progress`、`/summary` | 订阅 | user.go:132-135 |
| GET | `/channel-monitors`、`/:id/status` | 渠道监控（只读） | user.go:141,142 |
| GET | `/channel-monitor-v2/{dimensions,snapshot,models,matrix,errors,users}` | 渠道监控 V2（需 feature on + mode=v2） | user.go:150-155 |

## 5 管理面（`/admin/*`）

`backend/internal/server/routes/admin.go`（`RegisterAdminRoutes` :14），约 468 条路由。全部经管理员鉴权 + 审计 + 合规守卫，敏感写操作再叠加 step-up 2FA。按资源分组如下（每组给出代表端点，完整清单见各 `register*Routes` 函数）。

| 资源组 | 前缀 | 代表端点（方法 路径 → handler:行） | 注册函数 |
|---|---|---|---|
| 合规确认 | `/admin/compliance` | GET `""`、POST `/accept` | :165-169 |
| 仪表盘 | `/admin/dashboard` | GET `/stats`、`/realtime`、`/trend`、`/models` | :284-298 |
| 用户 | `/admin/users` | GET `""`、POST `""`、PUT/DELETE `/:id`、POST `/:id/balance`、`/batch-concurrency` | :303-321 |
| 分组 | `/admin/groups` | GET `""`、POST `""`、PUT/DELETE `/:id`、`/:id/rate-multipliers`、`/:id/composite-routes` | :329-357 |
| 账号（上游渠道） | `/admin/accounts` | GET `""`、POST `""`、PUT/DELETE `/:id`、POST `/:id/test`、`/:id/refresh`、`/batch` | :360-440 |
| 公告 | `/admin/announcements` | GET/POST `""`、PUT/DELETE `/:id` | :445-452 |
| OpenAI/Gemini/Antigravity/Grok/国产供应商 OAuth | `/admin/openai`、`/admin/gemini`、`/admin/antigravity`、`/admin/grok`、`/admin/cn-providers` | POST `/generate-auth-url`、`/exchange-code`、GET `/accounts/:id/quota` | :457-518 |
| 代理 | `/admin/proxies` | GET/POST `""`、PUT/DELETE `/:id`、POST `/:id/test`、GET `/data`（step-up） | :521-539 |
| 卡密 | `/admin/redeem-codes` | GET `""`、POST `/generate`、`/export` | :543-554 |
| 优惠码 | `/admin/promo-codes` | GET/POST `""`、PUT/DELETE `/:id` | :559-566 |
| 系统设置 | `/admin/settings` | GET/PUT `""`、`/admin-api-key`、`/test-smtp`、`/email-templates/*`、`/panel-rate-limit` | :571-612 |
| 数据管理 | `/admin/data-management` | GET `/config`、`/s3/profiles`、`/sources/:source_type/profiles`、`/backups` | :617-637 |
| 备份 | `/admin/backups` | GET/POST `""`、`/:id/restore`、`/:id/download-url`、`/s3-config`、`/image-storage` | :641-668 |
| 运维监控 Ops | `/admin/ops` | GET `/concurrency`、`/alert-rules`、`/errors`、`/dashboard/*`、WS `/ws/qps` | :194-282 |
| 系统管理 | `/admin/system` | GET `/version`、`/check-updates`、POST `/update`、`/rollback`、`/restart` | :673-680 |
| 订阅 | `/admin/subscriptions` | GET `""`、POST `/assign`、`/bulk-assign`、`/:id/reset-quota` | :685-697 |
| 使用记录 | `/admin/usage` | GET `""`、`/stats`、`/cleanup-tasks` | :708-716 |
| 用户属性 | `/admin/user-attributes` | GET/POST `""`、PUT/DELETE `/:id` | :721-728 |
| 定时测试计划 | `/admin/scheduled-test-plans` | POST `""`、GET `/:id/results` | :733-738 |
| 错误透传规则 | `/admin/error-passthrough-rules` | GET/POST `""`、PUT/DELETE `/:id` | :745-751 |
| TLS 指纹模板 | `/admin/tls-fingerprint-profiles` | GET/POST `""`、PUT/DELETE `/:id` | :756-762 |
| 插件 | `/admin/plugins` | GET `""`、POST `/upload`、`/:id/enable`、`/config` | :767-779 |
| 渠道 | `/admin/channels` | GET/POST `""`、PUT/DELETE `/:id`、`/pricing/sync-models` | :784-792 |
| 渠道监控 | `/admin/channel-monitors`、`-templates`、`-v2` | GET/POST `""`、POST `/:id/run`、`/:id/history` | :798-867 |
| 风控中心 | `/admin/risk-control` | GET/PUT `/config`、POST `/api-keys/test`、`/logs` | :173-182 |
| 提示词审计 | `/admin/prompt-audit` | GET/PUT `/config`、GET `/events`、POST `/events/batch-delete` | :138-151 |
| 邀请返利 | `/admin/affiliates` | GET `/invites`、`/rebates`、`/users` | :826-840 |
| 操作审计日志 | `/admin/audit-logs` | GET `""`、`/:id`、POST `/clear` | :155-160 |

## 6 受限管理员密钥（`/admin/admin-api-keys`）

`backend/internal/server/routes/custom_admin_keys.go`（`registerScopedAdminKeyRoutes` :10）。管理员会话 + 写操作二次验证。

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| GET | `/admin/admin-api-keys` | 列出受限密钥 | custom_admin_keys.go:12 |
| POST | `/admin/admin-api-keys` | 创建（step-up） | :13 |
| PUT | `/admin/admin-api-keys/:id` | 更新（step-up） | :14 |
| POST | `/admin/admin-api-keys/:id/rotate` | 轮换（step-up） | :15 |
| DELETE | `/admin/admin-api-keys/:id` | 撤销（step-up） | :16 |
| DELETE | `/admin/admin-api-keys/:id/record` | 删除记录（step-up） | :17 |

使用方式见 [admin-api-keys.md](../admin-api-keys.md)。

## 7 支付（`/payment`）

`backend/internal/server/routes/payment.go`（`RegisterPaymentRoutes` :27）。

| 方法 | 路径 | 用途 | 鉴权 | 出处 |
|---|---|---|---|---|
| GET | `/payment/config`、`/plans`、`/limits`、`/checkout-info` | 支付配置与套餐 | JWT | payment.go:46-49 |
| POST | `/payment/orders`、`/orders/verify` | 创建/校验订单 | JWT | :53,54 |
| GET | `/payment/orders/my`、`/:id` | 我的订单/订单详情 | JWT | :55,56 |
| POST | `/payment/orders/:id/cancel`、`/refund-request` | 取消/申请退款 | JWT | :57,58 |
| POST | `/payment/public/orders/verify`、`/resolve` | 公开查询（IP 限流/签名 token） | 无 | :73,76 |
| GET/POST | `/payment/webhook/{easypay,alipay,wxpay,stripe,airwallex}` | 支付回调 | 无（回调） | :83-88 |
| GET/PUT | `/admin/payment/config`、`/dashboard` | 支付配置/看板 | admin | :99-103 |
| GET/POST/PUT/DELETE | `/admin/payment/orders`、`/plans`、`/providers` | 订单/套餐/供应商管理 | admin | :106-132 |

支付配置与对接见 [PAYMENT.md](../PAYMENT.md)、[PAYMENT_CN.md](../PAYMENT_CN.md)、[ADMIN_PAYMENT_INTEGRATION_API.md](../ADMIN_PAYMENT_INTEGRATION_API.md)。

## 8 模型广场（`/model-plaza`）

`backend/internal/server/routes/model_plaza.go`（`RegisterModelPlazaRoutes` :16）。可选 JWT：匿名可访问（开关由 handler fail-closed 判定），带 token 识别用户分组。

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| GET | `/model-plaza` | 模型广场列表 | model_plaza.go:28 |

## 9 网关（OpenAI/Claude/Gemini 兼容）

`backend/internal/server/routes/gateway.go`（`RegisterGatewayRoutes` :22）。以下路径前缀为 `/api`（`/v1` 组挂载见第 10 节路由装配）。网关统一走 API Key 鉴权 + 请求体上限 + 客户端请求 ID + 分组模型白名单 + 复合路由改写。

Claude / OpenAI 兼容（`/v1` 组，gateway.go:180）：

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| GET | `/v1/sub2api/billing` | 当前 Key 计费信息 | :186 |
| POST | `/v1/messages` | Claude Messages（按分组平台自动路由） | :192 |
| POST | `/v1/systemone` | System One（JSON 文本，text 上限） | :200 |
| POST | `/v1/messages/count_tokens` | Token 计数 | :203 |
| GET | `/v1/models`、`/v1/models/:model` | 模型列表/单模型 | :207,209 |
| GET | `/v1/usage` | 用量 | :210 |
| POST | `/v1/live`、GET `/v1/live/:call_id` | OpenAI Live 会话 | :211,212 |
| POST | `/v1/responses`、`/v1/responses/*subpath` | OpenAI Responses | :214,221 |
| POST | `/v1/chat/completions` | Chat Completions | :233 |
| POST | `/v1/embeddings` | Embeddings（仅 OpenAI 平台） | :240 |
| POST | `/v1/images/generations`、`/edits`、`/async` | 生图/异步生图 | :253-256 |
| GET | `/v1/images/tasks/:task_id` | 异步生图任务查询 | :257 |
| GET/POST | `/v1/images/batches*` | 批量生图 | :258-267 |
| POST/GET | `/v1/videos*` | 视频生成/查询（Grok 平台） | :270-281 |
| POST/GET | `/v1/{tts,stt,custom-voices,realtime,web_search,x_search}` | 语音/实时/搜索（Grok 平台） | :295-334 |

Gemini 原生（`/v1beta` 组，gateway.go:338）：

| 方法 | 路径 | 用途 | 出处 |
|---|---|---|---|
| GET | `/v1beta/models`、`/v1beta/models/:model` | 模型列表/详情 | :348,349 |
| POST | `/v1beta/models/*modelAction` | Gemini generateContent | :351 |
| POST/GET/PATCH/DELETE | `/v1beta/cachedContents*` | 上下文缓存 | :353-357 |

根路径别名（无 `/api` 前缀，gateway.go:373-488）：`/responses`、`/chat/completions`、`/models`、`/images/*`、`/videos/*` 等，以及 Seedance 原生任务 `/api/v3|/v3|/v1|/contents/generations/tasks`（:373-377）。Codex 专用 `/backend-api/codex/*`（:387-399）。Antigravity 专用 `/antigravity/v1`、`/antigravity/v1beta`（:494-523）。Seedance 规范见 [seedance-api.md](../seedance-api.md)，异步图片见 [ASYNC_IMAGE_TASKS.md](../ASYNC_IMAGE_TASKS.md)，批量图片见 [BATCH_IMAGE_MVP.md](../BATCH_IMAGE_MVP.md)，复合分组见 [COMPOSITE_GROUPS.md](../COMPOSITE_GROUPS.md)。

## 10 路由组前缀说明

各 `Register*Routes` 接收的 `v1 *gin.RouterGroup` 前缀由服务装配处决定；端点路径以 `v1.Group(...)` 内的相对路径为准。完整装配入口见 `backend/internal/server/` 下的路由汇总（`wire.go` / 路由注册调用），本表路径已按代码内相对路径标注。
