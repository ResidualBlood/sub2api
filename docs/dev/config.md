# 配置项与默认值出处

> 配置由 `backend/internal/config/config.go` 统一加载：`Config` 结构体（`config.go:68`）定义全部配置段，`setDefaults()`（`config.go:2041`）集中写默认值，`Load()`（`config.go:1825`）负责读配置文件 + 环境变量（viper `AutomaticEnv`）。分层优先级：代码默认值 < 配置文件 < 环境变量。

## 1 配置段总览

| 配置段 | 结构体 | 默认值出处（config.go 行号） | 作用 |
|---|---|---|---|
| `server` | `ServerConfig` | 2048-2063 | 监听地址/端口、超时、H2C、请求体上限 |
| `log` | `LogConfig` | 2066-2082 | 日志级别/格式/输出/轮转/采样 |
| `cors` | `CORSConfig` | 2085-2086 | 跨域允许源与凭据 |
| `webauthn` | `WebAuthnConfig` | 2090-2093 | Passkey 依赖方配置（默认关闭） |
| `security` | `SecurityConfig` | 2096-2127 | 上游 URL 白名单、响应头、CSP、代理探针 |
| `billing` | `BillingConfig` | 2130-2143 | 熔断、余额预留、在途额度预留 |
| `turnstile` | `TurnstileConfig` | 2146 | Cloudflare Turnstile 验证 |
| `linuxdo_connect` / `wechat_connect` / `oidc_connect` / `dingtalk_connect` | OAuth 配置 | 2149-2217 | 各 OAuth 登录源 |
| `github_oauth` / `google_oauth` | OAuth | 见 `Config` 字段 | GitHub/Google 邮箱 OAuth |
| `database` | `DatabaseConfig` | 2220-2232 | PostgreSQL 连接与连接池 |
| `redis` | `RedisConfig` | 2235-2245 | Redis 连接与连接池 |
| `batch_image` | `BatchImageConfig` | 2248-2292 | 批量生图队列/上限/Vertex |
| `image_storage` | `ImageStorageConfig` | 2295-2309 | 异步生图结果卸到 S3 兼容对象存储 |
| `ops` | `OpsConfig` | 2312-2324 | 运维监控、聚合、清理保留期 |
| `jwt` | `JWTConfig` | 2327-2331 | JWT 密钥与有效期 |
| `totp` | `TotpConfig` | 2334 | TOTP 加密密钥 |
| `default` | `DefaultConfig` | 2339-2344 | 新用户默认并发/余额/Key 前缀/倍率 |
| `rate_limit` | `RateLimitConfig` | 2347-2348 | 过载/OAuth 401 冷却 |
| `pricing` | `PricingConfig` | 2351-2357 | 模型定价远程同步源与本地回退 |
| `plugins` | `PluginConfig` | 2360-2365 | 本地进程插件 |
| `timezone` | — | 2368 | 时区（默认 Asia/Shanghai） |
| `api_key_auth_cache` / `api_key_create` | 缓存/创建限制 | 2371-2384 | API Key 鉴权缓存与创建配额 |
| `subscription_cache` | 缓存 | 2387-2389 | 订阅鉴权缓存 |
| `dashboard_cache` / `dashboard_aggregation` | 缓存/聚合 | 2392-2408 | 仪表盘缓存与聚合保留 |
| `usage_cleanup` | 清理任务 | 2411-2415 | 用量清理 |
| `idempotency` | 幂等 | 2418-2425 | 写接口幂等记录 |
| `gateway` | `GatewayConfig` | 2428-2578 | 网关超时、WS、HTTP/2、调度、连接池、用量记录 |
| `run_mode` / `simple_mode` | 运行模式 | 2042-2045 | standard/simple 模式 |

## 2 关键默认值

| 键 | 默认值 | 出处 | 说明 |
|---|---|---|---|
| `server.host` / `server.port` | `0.0.0.0` / `8080` | config.go:2048-2049 | 监听地址与端口 |
| `server.mode` | `release` | config.go:2050 | Gin 运行模式 |
| `server.max_request_body_size` | 256 MiB | config.go:2056 | 请求体上限 |
| `log.level` / `log.format` | `info` / `console` | config.go:2066-2067 | 日志级别与格式 |
| `database.host` / `port` | `localhost` / `5432` | config.go:2220-2221 | 默认数据库地址 |
| `redis.host` / `port` | `localhost` / `6379` | config.go:2235-2236 | 默认 Redis 地址 |
| `jwt.expire_hour` | 24 | config.go:2328 | Access Token 有效期（小时） |
| `jwt.refresh_token_expire_days` | 30 | config.go:2330 | Refresh Token 有效期（天） |
| `default.api_key_prefix` | `sk-` | config.go:2343 | API Key 前缀 |
| `default.user_concurrency` | 5 | config.go:2341 | 新用户默认并发 |
| `timezone` | `Asia/Shanghai` | config.go:2368 | 时区 |
| `gateway.connection_pool_isolation` | `account_proxy` | config.go:2541 | 连接池隔离粒度 |
| `gateway.max_upstream_clients` | 5000 | config.go:2547 | 上游客户端数 |
| `gateway.upstream_response_read_max_bytes` | 128 MiB | config.go:2536（常量 62） | 上游非流式响应读取上限 |

## 3 凭据只登记位置

凭据类配置一律不给默认值（`config.go:2336-2340` 注释明确「不 ship 固定默认，避免生产已知凭据」），只登记存放位置，不写值：

| 项 | 存放位置 |
|---|---|
| 数据库口令 | 环境变量 `DATABASE_*` 或配置文件 `database.password` |
| Redis 口令 | 环境变量 `REDIS_*` 或配置文件 `redis.password` |
| JWT 密钥 | 环境变量 `JWT_*` 或配置文件 `jwt.secret`（弱密钥会在校验时拒绝，`config.go:3813 isWeakJWTSecret`） |
| TOTP 加密密钥 | 环境变量 `TOTP_*` 或配置文件 `totp.encryption_key` |
| 管理员账号/密码 | 通过 setup 向导 / CLI / AUTO_SETUP 创建，不设固定默认（`config.go:2337-2340`） |
| OAuth client_id/client_secret（各源） | 环境变量或配置文件对应 `*_connect.client_id` / `client_secret` |
| 图片对象存储 access_key/secret | `image_storage.access_key_id` / `secret_access_key`（`config.go:2307-2308`） |

上游账号与代理的凭据存数据库（`account.credentials`、`proxy` 表），加密存储，见 [architecture.md](architecture.md) 与 `backend/internal/service/account_credentials_persistence.go`。
