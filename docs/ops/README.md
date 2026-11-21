# Sub2API 运维手册

> 首次部署前先读本文件，再按需进入分册：安装、升级与回滚、备份、排障。部署资产在 `deploy/`（Compose、Docker、systemd、安装脚本），具体说明见 [deploy/README.md](../../deploy/README.md) 与 [deploy/DOCKER.md](../../deploy/DOCKER.md)。

## 1 怎么用

| 你要做的事 | 先读 | 再读 |
|---|---|---|
| 首次部署 | 本文件 §2 + §3 | [install.md](install.md) |
| 升级或回退 | 本文件 §5 | [upgrade.md](upgrade.md) |
| 备份或恢复 | 本文件 §4 | [backup.md](backup.md) |
| 出故障 | 本文件 §7 | [troubleshoot.md](troubleshoot.md) |

## 2 部署方式总览

| 方式 | 入口 | 适用 |
|---|---|---|
| Docker Compose | `deploy/docker-compose.yml`（named volumes）/ `docker-compose.local.yml`（本地目录） | 快速起整套（含 PG/Redis） |
| 一键 Docker | `deploy/docker-deploy.sh` | 推荐 |
| 一键二进制 | `deploy/install.sh` + `deploy/sub2api.service`（systemd） | 生产服务器 |
| Apple container | `deploy/apple-container.sh` + `deploy/APPLE_CONTAINER.md` | Apple 芯片 Mac |
| datamanagementd 联动 | `deploy/install-datamanagementd.sh` + `deploy/DATAMANAGEMENTD_CN.md` | 数据管理守护进程 |

## 3 装机前准备

| 项 | 要求 | 出处 |
|---|---|---|
| 环境变量 | 参考 `deploy/.env.example`、`deploy/config.example.yaml` | 部署时逐项核对 |
| 端口 | 服务端口见 `config.example.yaml` 的 `server.port`（默认 8080），`<端口>` 按现场改 | 见 [config.md](../dev/config.md) |
| 依赖 | PostgreSQL + Redis（Compose 内含，二进制安装需自备） | `deploy/docker-compose.yml` |
| 反向代理 | `deploy/Caddyfile` + `deploy/EDGE_SECURITY.md` | 反代/证书/可信代理加固 |
| 回滚预案 | 旧版本、旧配置、旧数据备份可取回 | 见 [backup.md](backup.md) |

## 4 备份与恢复

- 管理面提供 `/admin/backups`、`/admin/data-management`（备份任务、S3 配置、图片对象存储），端点见 [api/README.md](../api/README.md)。
- 备什么、存哪、怎么验：见 [backup.md](backup.md)。

## 5 升级与回滚

- 管理面提供 `GET /admin/system/version`、`/check-updates`、`/rollback-versions`、`POST /update`、`/rollback`、`/restart`（`backend/internal/server/routes/admin.go:673-680`）。
- 升级事务步骤与回滚：见 [upgrade.md](upgrade.md)。

## 6 排障入口

- 先看 [troubleshoot.md](troubleshoot.md) 的现象索引；索引里没有的再新建。
- 排障时先记录现象、时间、版本、已做操作；改任何配置前先备份。
- 影响面扩大或 30 分钟无结论：按升级路径找人，不并行试错。

## 7 日志与运行态

- 日志输出位置由 `log.output.{to_stdout,to_file,file_path}` 控制，轮转由 `log.rotation.*`（见 [config.md](../dev/config.md)）。
- 运行态文件与日志不提交进仓库（见 [dev/conventions.md](../dev/conventions.md)「禁止提交项」）。
