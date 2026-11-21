# Sub2API 备份与恢复

> 备份价值在恢复那一刻体现。本项目备份能力在管理面 `/admin/backups` 与 `/admin/data-management`（端点见 [api/README.md](../api/README.md)），底层实现见 `backend/internal/repository/backup_pg_dumper.go`、`backup_s3_store.go`。

## 1 备什么

| 对象 | 为什么备 | 出处/说明 |
|---|---|---|
| PostgreSQL 业务数据 | 不可重建的事实（用户/账号/分组/订单/用量） | `/admin/backups` 走 pg_dump 备份 |
| 系统设置与配置 | 恢复后行为一致 | 数据库 `setting` 表 + `config.yaml` |
| 图片/异步任务产物 | 异步生图结果（S3 兼容对象存储） | `/admin/backups/image-storage` 配置（见 [BATCH_IMAGE_MVP.md](../BATCH_IMAGE_MVP.md)） |
| 程序与版本 | 能装回同一版本 | `backend/cmd/server/VERSION` + 发布归档 |

不备：可再生成的缓存、临时文件、日志原件。

## 2 存哪与保留

- 备份存储为 S3 兼容对象存储，配置在 `/admin/backups/s3-config`（含 `s3-config/test` 连通性测试）。
- 调度：`/admin/backups/schedule`（GET/PUT）。
- 命名/保留策略以现场配置为准；未核实有固定跨环境约定，落地时按 `deploy/.env.example` 与对象存储生命周期策略配置。

## 3 备份步骤（管理面）

| 步 | 动作 | 通过标准 |
|---|---|---|
| 1 | 配置 S3 存储并测通（`POST /admin/backups/s3-config/test`） | 连接成功 |
| 2 | 设置调度（`PUT /admin/backups/schedule`） | 计划生效 |
| 3 | 手动建一次（`POST /admin/backups`） | 任务创建成功 |
| 4 | 校验（`GET /admin/backups/:id` 与 `/:id/download-url`） | 文件存在、校验值一致 |

## 4 恢复步骤

| 步 | 动作 | 验证点 |
|---|---|---|
| 1 | 确认要回到的时间点与版本 | 有人批准并记录 |
| 2 | 停服务，保留现场（先备份当前状态） | 当前状态可取回 |
| 3 | `POST /admin/backups/:id/restore` 还原 | 任务完成 |
| 4 | 启动并自检 | 能登录、数据条数符合预期 |
| 5 | 抽样核对关键记录 | 关键记录可打开 |

恢复会覆盖当前数据：先备份当前状态再还原。

## 5 怎么验证备份可用

- 定期把最近一份备份恢复到临时环境，跑一遍登录与关键查询。
- 验证项：能还原、条数一致、关键记录可读。
- 验证失败的备份按「无备份」处理并立即重做。
