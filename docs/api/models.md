# Sub2API 数据模型与错误体

> 端点清单见 [README.md](README.md)。这里写跨端点共用的数据模型与错误响应格式；事实来自 `backend/ent/schema/*.go`（Ent 实体定义）与 `backend/internal/pkg/{response,errors}`。

## 1 数据模型

核心实体定义在 `backend/ent/schema/`（Ent ORM 的 schema，40 个文件）。下表列主要实体与关键字段，字段口径以对应 `Fields()` 为准。

| 实体 | schema 文件 | 关键字段 |
|---|---|---|
| User（用户） | `backend/ent/schema/user.go` | email、password_hash、role、balance、frozen_balance、concurrency、status、username、totp_enabled、last_login_at、rpm_limit |
| APIKey（API 密钥） | `backend/ent/schema/api_key.go` | user_id、key、name、group_id、status、quota、quota_used、expires_at、ip_whitelist/ip_blacklist、rate_limit_5h/1d/7d |
| Group（分组） | `backend/ent/schema/group.go` | name、rate_multiplier、platform、subscription_type、daily/weekly/monthly_limit_usd、image_price_1k/2k/4k、allow_image_generation |
| Account（上游账号/渠道） | `backend/ent/schema/account.go` | name、platform、type、credentials（JSON，加密）、proxy_id、concurrency、priority、status、expires_at、rate_limited_at |
| SubscriptionPlan / UserSubscription | `backend/ent/schema/subscription_plan.go`、`user_subscription.go` | 套餐与用户订阅 |
| RedeemCode（卡密） | `backend/ent/schema/redeem_code.go` | 兑换码与额度 |
| PaymentOrder（支付订单） | `backend/ent/schema/payment_order.go` | 订单、状态、金额 |
| UsageLog（用量记录） | `backend/ent/schema/usage_log.go` | 模型、token、费用、时间 |
| Proxy（代理） | `backend/ent/schema/proxy.go` | 代理地址与凭据 |
| Announcement（公告） | `backend/ent/schema/announcement.go` | 公告内容与可见范围 |
| Setting（设置） | `backend/ent/schema/setting.go` | 系统设置键值 |

说明：代码里另有一组「传输 DTO」用于 API 出入参，位于 `backend/internal/handler/dto/`（如 `types.go` 中的 `User`、`APIKey`、`Group`、`Account`、`Proxy`、`UsageLog`），以及请求解析 `backend/internal/pkg/requestmodel/requestmodel.go`；`backend/internal/model/` 下仅有 `error_passthrough_rule.go`、`tls_fingerprint_profile.go` 两个实体。领域常量与平台枚举见 `backend/internal/domain/platforms.go`。

## 2 错误体

项目不使用 RFC 9457 Problem Details，而是统一包裹在 `{code, message, reason?, metadata?, data?}` 信封里。

- 响应封装：`backend/internal/pkg/response/response.go` 的 `Response` 结构（`response.go:16`）：

```json
{ "code": 0, "message": "success", "reason": "", "metadata": {}, "data": {} }
```

- 成功时 `code=0, message="success"`（`response.go:34`）；失败时 `code` 即 HTTP 状态码（`response.go:61`）。
- 应用错误类型 `ApplicationError` 在 `backend/internal/pkg/errors/errors.go:25`，`ToHTTP`（`errors/http.go:9`）把 error 映射成 `{code, reason, message, metadata}`。

## 3 错误码表

状态码映射在 `backend/internal/pkg/errors/types.go`，每个都对应一个构造器（如 `errors.BadRequest`）。

| HTTP | 构造器 | 出处 | 含义 |
|---|---|---|---|
| 400 | `BadRequest` | errors/types.go:8 | 请求参数错误 |
| 401 | `Unauthorized` | errors/types.go:30 | 未认证 |
| 403 | `Forbidden` | errors/types.go:41 | 无权限 |
| 404 | `NotFound` | errors/types.go:52 | 资源不存在 |
| 409 | `Conflict` | errors/types.go:63 | 冲突 |
| 429 | `TooManyRequests` | errors/types.go:19 | 限流 |
| 499 | `ClientClosed` | errors/types.go:107 | 客户端断开 |
| 500 | `InternalServer` | errors/types.go:74 | 内部错误 |
| 503 | `ServiceUnavailable` | errors/types.go:85 | 服务不可用 |
| 504 | `GatewayTimeout` | errors/types.go:96 | 网关超时 |

网关协议面（OpenAI/Anthropic 兼容）另有独立的错误格式（如 `{"error": {"type": "not_found_error", "message": "..."}}`），用于对上游客户端透传协议错误，见 `backend/internal/server/routes/gateway.go`（例如 `gateway.go:84`、`:163`），与本节的内部信封是两套格式，接入方需按协议区分。
