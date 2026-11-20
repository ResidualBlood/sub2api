<!-- 出处: docs/PROJECT_INIT-templates-research.md §R-protocol -->
# Sub2API 通讯协议

> 本目录是各条通讯链路的规格入口：每条实际链路一个文件，只写用途、两端角色、链路参数、帧/消息要点、实现与验证入口，细节链到已有文档，不重抄。生成于 2026-11-20，之后由项目自己维护。
> 事实来源是代码与 `docs/` 下已有文档：本目录说法与代码冲突时，以代码为准。

## 链路总表

每条实际链路一行；状态只填三档：`规格`（已写清）、`实现`（代码已对上）、`验证`（有抓包或 HIL 证据）。

| 链路 | 两端 | 传输类型（物理层/传输） | 规格文件 | 状态 |
|---|---|---|---|---|
| 管理端 Ops 实时 QPS | 浏览器（管理端）↔ Sub2API 后端 | WebSocket over HTTP/1.1 | [admin-ops-ws.md](admin-ops-ws.md) | 实现 |
| 出站传输插件 | Sub2API 宿主进程 ↔ 插件进程 | 进程间 gRPC（hashicorp/go-plugin） | [transport-plugin-grpc.md](transport-plugin-grpc.md) | 实现 |

- 纯 HTTP/REST 不建链路文件：管理端与 OpenAI 兼容接口的路径、字段归代码与 `docs/` 下对应文档（如 [ADMIN_PAYMENT_INTEGRATION_API.md](../ADMIN_PAYMENT_INTEGRATION_API.md)、[admin-api-keys.md](../admin-api-keys.md)），本目录不重抄。
- 边界按「有没有自定义帧/非 HTTP 传输」判断：WebSocket 与进程间 gRPC 入本目录，常规 JSON over HTTP 不入。

## 约定

- 新链路用 `project_docs.py new protocol-link --root . --slug <短名>` 建文件，再填必填节；不预建空链路文件。
- 链路、端点、消息字段或默认值变更必须写决策记录（`docs/decisions/`）与开发记录（`docs/devlog/`），不能只改代码。
- 每个链路文件都写「实现入口」「验证方式」「未核实项」；查不到就写未核实，不编造。
- 插件包的构建、发布与示例见 [PLUGIN_DEVELOPMENT.md](../PLUGIN_DEVELOPMENT.md)，本目录只写通讯契约。

## 参数与机读表

- 暂无 `registers.yaml` 这类机读寄存器/消息表：当前两条链路的端点、超时与消息字段以链路文件与代码为准（`backend/internal/handler/admin/ops_ws_handler.go`、`backend/pkg/pluginapi/v1/plugin.proto`）。
- 建立机读表时先改链路规格，再建表，最后让代码与测试带 `--check`。

## 验证与缺口

- 每条链路在自身文件里列验证方式与测试入口；没有抓包或 HIL 证据的项标「未核实」。
- 对外发布前核对各文件的「未核实项」，不能把推断值写成已验证事实。
