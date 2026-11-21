# 目标与设计意图

> 说明「要做成什么」与「为什么这样做」。事实来自根 README、DEV_GUIDE 与代码结构；具体行为以代码为准。

## 目标

- 把多家上游模型账号（OpenAI、Anthropic、Gemini、Grok、国产供应商等）统一成 OpenAI/Claude/Gemini 兼容协议对外分发（网关面 `backend/internal/server/routes/gateway.go`）。
- 在转发链路中做分组、倍率、配额、余额与订阅计费（`backend/internal/pkg/` + `service` 计费/用量）。
- 提供管理面板：账号/渠道/分组/密钥/支付/订阅/用量/监控/备份的全量管理（`/admin/*`，见 [api/README.md](../api/README.md)）。
- 用 Web UI 做可视化运营与自服务（87 个页面，见 [ui/README.md](../ui/README.md)）。

## 非目标

- 不训练模型、不托管模型权重：只做 API 转发与配额分发。
- 不在本项目内自建支付渠道：接入 EasyPay/Alipay/Wxpay/Stripe/Airwallex 回调（见 [PAYMENT.md](../PAYMENT.md)）。

## 原则与张力

| 原则 | 与什么冲突 | 取舍规则 |
|---|---|---|
| 兼容 OpenAI/Claude/Gemini 协议 | 上游各家协议差异 | 网关按分组平台自动路由，逐协议做适配层（`backend/internal/pkg/`） |
| 转发链路要计费与限流 | 转发吞吐 | 计费/限流中间件放鉴权之后、调度之前，只算一次 |
| 本地进程插件可扩展 | 安全 | 插件默认不打包、管理员手动上传、未签名默认拒绝（`plugins.allow_unsigned=false`，config.go:2361） |

## 已知约束

- 后端 Go 1.27 + Gin/Gorm/Ent；前端 Vue 3 + Vite + TypeScript + Tailwind（`frontend/package.json`、`frontend/tailwind.config.js`）。
- 数据库 PostgreSQL、缓存 Redis；迁移文件在 `backend/migrations/*.sql`。
- 上游服务不可用时的行为：账号调度退避、熔断、代理回退（`gateway.*` 与 `security.proxy_fallback` 配置）。
