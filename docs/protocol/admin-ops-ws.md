<!-- 出处: docs/PROJECT_INIT-templates-research.md §R-protocol -->
# 管理端 Ops 实时 QPS WebSocket

> 链路：浏览器（管理端）↔ Sub2API 后端；规格状态：实现（代码已对上，无浏览器抓包）；最后核对 2026-11-20。仅写已核对内容，推断项标「未核实」。

## 1. 物理层与链路

- 用途：管理端实时看 Ops 的 QPS/TPS 与窗口请求量，不用于业务转发。
- 两端：浏览器管理端是客户端；Sub2API 后端 `GET /api/v1/admin/ops/ws/qps` 是 WebSocket 服务端。
- 传输：WebSocket over HTTP/1.1 升级（gorilla/websocket `Upgrader`）；同域部署，通常经反向代理。
- 鉴权：管理端中间件。浏览器不能给 WS 升级请求设 `Authorization`，因此 JWT 通过子协议列表传递：`Sec-WebSocket-Protocol: sub2api-admin, jwt.<token>`；服务端固定只回选 `sub2api-admin`，token 不回显。也接受管理端 `x-api-key` 等既有管理端认证。
- 端点与实现入口：`backend/internal/handler/admin/ops_ws_handler.go:315`（`(*OpsHandler).QPSWSHandler`）。

## 2. 帧格式

- 每条服务端推送是一个 WebSocket 文本帧，内容是 JSON 对象：

| 字段 | 类型 | 说明 |
|---|---|---|
| `type` | string | 固定 `qps_update` |
| `timestamp` | string | RFC3339，生成时的 UTC 时间 |
| `data.qps` | number | 最近 1 分钟窗口的每秒请求数，保留 1 位小数 |
| `data.tps` | number | 同窗口的每秒 Token 数，保留 1 位小数 |
| `data.request_count` | number | 窗口内成功 + 失败请求数 |

- 客户端不发送应用层消息；服务端只读控制帧（Pong/Close），读上限 1024 字节（`qpsWSMaxReadBytes`）。
- 代码位置：payload 组装见 `ops_ws_handler.go`（`"type": "qps_update"`，约 272 行）。

## 3. 校验算法与测试向量

- 本条不适用 CRC/校验字节：WebSocket 由 TCP 保证完整性，消息是 JSON。
- 握手校验：子协议协商（服务端只回 `sub2api-admin`）与 Origin 校验（见 §6）。
- 测试入口：`go test ./backend/internal/handler/admin`（WS 升级、子协议、payload、连接上限），以及管理端中间件测试 `backend/internal/server/middleware/admin_auth_test.go`（从子协议提取 JWT）。
- 本仓无独立测试向量；JSON 形状可用 §8 示例核对。

## 4. 命令表或寄存器表

本条不适用寄存器表；消息目录如下（只有服务端 → 客户端一类）。

| 消息 `type` | 方向 | 字段 | 生成位置 |
|---|---|---|---|
| `qps_update` | 服务端 → 客户端 | `timestamp`、`data.{qps,tps,request_count}` | `ops_ws_handler.go` 的 `refresh` |

- 实时监控关闭时不下发业务消息，改为升级成功后以关闭码 `4001`（`realtime_disabled`）关闭。

## 5. 时序与状态机

- 建链：HTTP 请求 → 鉴权中间件 → 连接数配额（全局 / 单 IP）→ WebSocket 升级 → 进入读循环。
- 刷新：后台缓存每 5 s（`qpsWSRefreshInterval`）拉一次窗口统计；向客户端每 2 s（`qpsWSPushInterval`）推一次当前缓存。
- 统计窗口：1 min（`qpsWSRequestCountWindow`）；统计查询超时 10 s。
- 活性：服务端每 30 s 发 Ping（`qpsWSInterval`），Pong 等待 60 s（`qpsWSPongWait`）；写超时 10 s（`qpsWSWriteTimeout`）。
- 空闲停机：无连接后延迟 30 s（`qpsWSIdleStopDelay`）停止后台刷新，避免空转。
- 无重试与补发：断线由前端重连，服务端不重放历史点。

## 6. 错误码与异常处理

- 升级前：
  - 实时监控关闭 → 仍升级，然后以关闭码 `4001`（`realtime_disabled`）干净关闭，避免客户端在 404/1006 上反复重连。
  - 连接数超限（`OPS_WS_MAX_CONNS` 默认 100；`OPS_WS_MAX_CONNS_PER_IP` 默认 20）→ HTTP 503 `{"error":"too many connections"}`。
  - 鉴权失败 → 管理端中间件的 401/403（未登录/权限不足）。
  - Origin 不允许 → 升级被拒（握手失败）。
- 升级后：读超时/Pong 超时 → 关闭连接；payload 组装失败只记日志、不推送。
- Origin 策略：`OPS_WS_ORIGIN_POLICY` 取 `strict` / `permissive`，默认 `permissive`。`permissive` 下无 `Origin`（非浏览器客户端）放行；有 `Origin` 时必须与请求 Host 同主机（经 `OPS_WS_TRUST_PROXY`/`OPS_WS_TRUSTED_PROXIES` 认可时看 `X-Forwarded-Host`）。`strict` 下无 `Origin` 直接拒绝。
- 日志不得记录 Token 或授权标头。

## 7. 版本与兼容

- 消息无版本协商字段，`type` 与 `data` 形状是前后端共同约定；改字段要两端同批发布。
- 前端消费入口：`frontend/src/api/admin/ops.ts`（子协议常量为 `sub2api-admin`，JWT 以 `jwt.<token>` 追加）。
- 旧客户端若不支持子协议鉴权，需改用管理端 API Key 等方式；无单独兼容层。

## 8. 真实抓包示例

- 本仓无浏览器 WS 抓包，标「未核实」。
- 构造示例（依据 §2 字段）：

```json
{"type":"qps_update","timestamp":"2026-11-20T09:00:00Z","data":{"qps":12.3,"tps":4567.8,"request_count":738}}
```

## 9. 验证方式

- 单元/协议层：`go test ./backend/internal/handler/admin`、`go test ./backend/internal/server/middleware`。
- 前端：`frontend/src/api/admin/ops.ts` 相关测试（若有）；真实浏览器联调未入库，标「未核实」。
- 验收断言：子协议只回 `sub2api-admin`；推送间隔 2 s；连接超限返回 503；关闭实时监控返回 4001。
- 未验证项见 §11。

## 10. 规范依据与引用

| 编号 | 名称与版本 | 位置 | 用于本文哪一节 | 核对状态 |
|---|---|---|---|---|
| S1 | RFC 6455（The WebSocket Protocol） | 公开规范 | 1、2、5、6 | 未核实（仅按实现行为描述） |
| S2 | gorilla/websocket 文档 | 依赖库 | 1、2、5 | 已按代码行为核对 |

- 代码依据：`backend/internal/handler/admin/ops_ws_handler.go`、`backend/internal/server/middleware/admin_auth.go`、`frontend/src/api/admin/ops.ts`。

## 11. 未核实项

- 真实浏览器/反向代理下的 WS 重连、半开连接与代理超时表现：未核实。
- `OPS_WS_ORIGIN_POLICY=strict` 在现有部署（是否带 `Origin`）下的实际影响：未核实。
- 多实例部署时连接计数只在单进程内生效（`wsConnCount` 为进程级原子量）：跨实例总连接上限未核实。
