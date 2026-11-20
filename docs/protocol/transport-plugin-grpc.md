<!-- 出处: docs/PROJECT_INIT-templates-research.md §R-protocol -->
# 出站传输插件 gRPC

> 链路：Sub2API 宿主进程 ↔ 插件独立进程；规格状态：实现（proto 与宿主运行时已对上，无抓包）；最后核对 2026-11-20。仅写已核对内容，推断项标「未核实」。

## 1. 物理层与链路

- 用途：把上游出站请求的传输交给插件实现，宿主只负责编排、计费与审计；不经过本链路做管理面通信。
- 两端：宿主（Sub2API 后端）是 gRPC 客户端与生命周期管理者；插件是独立进程，实现 `TransportPlugin` 服务，并可反向调用宿主的 `HostService`。
- 传输：进程间 gRPC。宿主用 hashicorp/go-plugin（`backend/go.mod`：`github.com/hashicorp/go-plugin v1.8.0`）拉起插件可执行文件，`AllowedProtocols` 只允许 gRPC；可用 Unix socket（`UnixSocketConfig`）。
- 进程与包：插件以 `.s2plugin` 包分发，含独立进程与静态 UI；宿主启动前用二进制 SHA256 做 `SecureConfig` 校验（`plugin_runtime.go:startPluginRuntime`）。
- 端点与实现入口：`backend/internal/service/plugin_runtime.go:47`（`hcplugin.NewClient`）、`backend/internal/service/plugin_host_services.go:138`（宿主 `HostService` 服务端）。
- 契约来源：`backend/pkg/pluginapi/v1/plugin.proto`，生成物 `plugin.pb.go`、`plugin_grpc.pb.go`。

## 2. 帧格式

- 帧由 gRPC/protobuf 编码，本文件不重抄字段；以 proto 为权威。

| 消息 | 方向 | 关键字段 |
|---|---|---|
| `ForwardRequest` | 宿主 → 插件 | `oneof frame`: `start`（`request_id`、`method`、`url`、`host`、`headers`、`proxy_url`、账号与平台信息、`content_length`、`has_body`）/ `body_chunk`（bytes）/ `body_end`（bool） |
| `ForwardResponse` | 插件 → 宿主 | `oneof frame`: `start`（状态码、协议版本、响应头、`content_length`）/ `body_chunk` / `end`（`bytes_received`、`duration_ms`）/ `error`（`code`、`message`、`request_sent`） |
| `InitHostServicesRequest` | 宿主 → 插件 | `host_service_id`（broker 流 id）、`host_service_api_version` |
| `InitHostServicesResponse` | 插件 → 宿主 | `ready`、`message` |

- `Forward` 是双向流：请求体按 chunk 流式送，响应按 chunk 流式回，结束用 `body_end` / `end`，失败用 `error`。
- 字节序与长度由 protobuf/gRPC 处理，无自定义帧头。

## 3. 校验算法与测试向量

- 本条不适用 CRC：gRPC 基于 HTTP/2 + TLS/本地 socket，完整性由传输层保证。
- 校验点：宿主校验插件二进制 SHA256（`SecureConfig`）；go-plugin 握手用 magic cookie 防误启动（值不在此记录）。
- 传输契约版本：`TransportAPIVersion = 1`；宿主服务契约版本：`HostServiceAPIVersion = 2`（v2 纯加字段，v1 插件可忽略）。
- 测试入口：`backend/internal/service/plugin_host_services_broker_test.go`（broker 拨号、broker id 缺失、HostService 契约）、插件相关 service 测试。

## 4. 命令表或寄存器表

本条不适用寄存器表；gRPC 方法目录如下。

| 服务 | 方法 | 方向 | 说明 |
|---|---|---|---|
| `TransportPlugin` | `GetInfo` | 宿主 → 插件 | 插件身份与能力声明 |
| `TransportPlugin` | `Health` | 宿主 → 插件 | 健康检查 |
| `TransportPlugin` | `ValidateConfig` | 宿主 → 插件 | 校验配置（不生效） |
| `TransportPlugin` | `ApplyConfig` | 宿主 → 插件 | 应用配置 |
| `TransportPlugin` | `TestConfig` | 宿主 → 插件 | 用配置做连通性测试 |
| `TransportPlugin` | `Forward` | 双向流 | 出站请求/响应流 |
| `TransportPlugin` | `InitHostServices` | 宿主 → 插件 | 下发 broker id，插件拨回宿主 |
| `HostService` | `KVGet` / `KVSet` / `KVDelete` / `KVList` | 插件 → 宿主 | 按插件命名空间隔离的持久 KV |
| `HostService` | `ListAccounts` | 插件 → 宿主 | 读账号元数据（v2 增补字段） |
| `HostService` | `ResolveOutboundIdentity` | 插件 → 宿主 | 解析出站身份 |

- proto 定义位置：`backend/pkg/pluginapi/v1/plugin.proto:7`（`TransportPlugin`）、`:25`（`HostService`）、`:13`（`Forward` 流）。

## 5. 时序与状态机

- 拉起：宿主校验安装记录与二进制哈希 → `exec` 插件进程 → go-plugin 握手 + gRPC → `Dispense("oauth_transport")` 取 `TransportPluginClient`。
- 反向服务：宿主在 go-plugin broker 上起 `HostService`，由 `InitHostServices` 下发 `host_service_id`；插件拨号成功后回 `ready=true`。
- 转发：`Forward` 中先发 `start`，再按块发 `body_chunk`，最后 `body_end`；响应侧对应 `start` → `body_chunk`* → `end`，异常走 `error`。
- 超时/生命周期：启动超时由宿主传入的 `startTimeout` 控制；stream 的 context 取消会终止 DNS、连接、上传与响应读取（见 `docs/PLUGIN_DEVELOPMENT.md`）。
- 排空与退出：runtime 有 `inFlight` 计数与 `draining` 标记，进程退出路径见 `plugin_runtime.go`。

## 6. 错误码与异常处理

- 传输层：gRPC status（codes）。插件未就绪/未实现 `TransportPlugin` → 宿主启动失败并 `Kill` 进程。
- 业务层：`ForwardResponseError{code,message,request_sent}`；`request_sent=false` 表示可安全重试上游请求（由调用方决定）。
- 校验失败：安装记录/哈希无效 → 拒绝启动；`Dispense` 类型不符 → 报「插件未实现传输 gRPC 客户端」。
- 反向服务：`InitHostServices` 未 ready 或 broker id 不可用 → 插件侧拿不到宿主能力；宿主侧不实现 `HostBrokerReceiver`。
- 日志不得包含 Token、代理凭据、完整请求体或敏感响应头（`docs/PLUGIN_DEVELOPMENT.md` 已约定）。

## 7. 版本与兼容

- go-plugin 握手 `ProtocolVersion = 1`；`TransportAPIVersion = 1`；`HostServiceAPIVersion = 2`（独立演进，纯加法，v1 插件忽略新字段即可）。
- proto package `sub2api.plugin.v1`，Go 包 `github.com/Wei-Shaw/sub2api/pkg/pluginapi/v1`。
- 兼容策略：新增宿主能力走 `HostService` 版本协商，不强制既有插件升级；破坏性变更需同时升 `TransportAPIVersion` 并更新文档。

## 8. 真实抓包示例

- 本仓无 gRPC 抓包，标「未核实」。
- 可核对的最小形状：`ForwardRequest{start:{method:"POST",url:"…",headers:{…}}}` → `{body_chunk}` → `{body_end:true}`；响应 `ForwardResponse{start:{status_code:200,…}}` → `{body_chunk}` → `{end:{bytes_received,duration_ms}}`。

## 9. 验证方式

- 宿主侧：`go test ./backend/internal/service`（插件运行时与 broker 测试）。
- 契约：`plugin.proto` 改动后重新生成 `plugin.pb.go`/`plugin_grpc.pb.go`，并跑上述测试。
- 端到端：用示例插件包（`docs/PLUGIN_DEVELOPMENT.md` 的构建流程）安装后走一次 `Forward`，未入库，标「未核实」。
- 验收断言：未授权/哈希不符的包不能启动；`Forward` 能流式回传；`HostService` 只访问本插件命名空间。

## 10. 规范依据与引用

| 编号 | 名称与版本 | 位置 | 用于本文哪一节 | 核对状态 |
|---|---|---|---|---|
| S1 | Protocol Buffers / gRPC 官方文档 | 公开规范 | 2、4、6 | 未核实（按生成物与代码描述） |
| S2 | hashicorp/go-plugin v1.8.0 | `backend/go.mod`、依赖源码 | 1、5、6 | 已按依赖版本核对 |
| S3 | 本仓插件开发说明 | `docs/PLUGIN_DEVELOPMENT.md` | 1、5、6、9 | 已核对 |

- 说明文档不重抄：包结构、构建命令、发布与测试细节见 [`docs/PLUGIN_DEVELOPMENT.md`](../PLUGIN_DEVELOPMENT.md)。

## 11. 实现入口

- proto 与生成物：`backend/pkg/pluginapi/v1/plugin.proto`、`plugin.pb.go`、`plugin_grpc.pb.go`、`runtime.go`（握手与版本常量）。
- 宿主运行时：`backend/internal/service/plugin_runtime.go:startPluginRuntime`（`NewClient`、`Dispense`）、`offerPluginHostServices`（broker）。
- 宿主反向服务：`backend/internal/service/plugin_host_services.go:138`（`HostService` 实现）。
- 包与安装：`backend/internal/service/plugin_package.go`（`.s2plugin` 校验与落盘）、`backend/internal/handler/admin/plugin_handler.go`（上传入口）。

## 12. 未核实项

- 真实 gRPC 抓包与插件进程通信时延：未核实。
- 多插件并发时的连接/流上限与排空细节：未核实（未读到明确上限配置）。
- 插件静态 UI 与本链路的关系（UI bridge 协议版本 1）未在本文展开：未核实，见 `docs/PLUGIN_DEVELOPMENT.md`。
