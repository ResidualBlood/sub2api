# Sub2API 安装手册

> 从空环境装到可验收。安装资产在 `deploy/`，完整说明见 [deploy/README.md](../../deploy/README.md) 与 [deploy/DOCKER.md](../../deploy/DOCKER.md)。

## 1 前置

| 项 | 要求 |
|---|---|
| 版本 | 与发布资产一致（当前 `0.2.19-patch1`，见 [release.md](../dev/release.md)） |
| 环境变量 | 参照 `deploy/.env.example`、`deploy/config.example.yaml` 逐项配置 |
| 端口 | `<端口>` 未被占用（服务默认 8080，见 [config.md](../dev/config.md)） |
| 依赖 | PostgreSQL + Redis（Compose 内含；二进制安装需自备） |
| 回滚 | 旧版本、旧配置、旧数据备份可取回（见 [backup.md](backup.md)） |

## 2 Docker Compose（推荐）

1. 参照 `deploy/.env.example` 写好环境变量。
2. 用 `deploy/docker-compose.yml`（named volumes）或 `docker-compose.local.yml`（本地目录）。
3. 一键脚本：`deploy/docker-deploy.sh`。

## 3 二进制安装（systemd）

1. `deploy/install.sh` 一键安装。
2. systemd 单元：`deploy/sub2api.service`（数据守护进程另有 `sub2api-datamanagementd.service` + `install-datamanagementd.sh`）。

## 4 Apple container

Apple 芯片 Mac 用 `deploy/apple-container.sh init/up/status`，说明见 [deploy/APPLE_CONTAINER.md](../../deploy/APPLE_CONTAINER.md)。

## 5 反向代理与加固

- Caddy 配置 `deploy/Caddyfile`；边缘安全（反代/CDN/WAF/可信代理）见 [deploy/EDGE_SECURITY.md](../../deploy/EDGE_SECURITY.md)。

## 6 安装后自检

| 检查 | 期望 | 出处 |
|---|---|---|
| 服务状态 | 运行中且自启 | systemd/compose 状态 |
| 版本 | 目标版本 | `GET /admin/system/version` 或登录后关于页 |
| 健康检查 | `{"status":"ok"}` | `GET /health`（`backend/internal/server/routes/common.go:12`） |
| setup 状态 | `needs_setup=false` | `GET /setup/status`（`common.go:23`） |
| 页面 | 能登录、关键页可打开 | Web UI |
| 首次备份 | 成功且可读 | 见 [backup.md](backup.md) |

任一项不通过：按 [troubleshoot.md](troubleshoot.md) 对应现象处理，全部通过再进入验收。

## 7 卸载与空间回收

1. 停服务并取消自启。
2. 导出配置与数据，记下存放位置。
3. 删除程序与临时文件；数据目录先确认再删。
4. 删账号与授权，回收端口与证书。
