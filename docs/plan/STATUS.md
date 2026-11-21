# 当前状态

> 每批合入后由主控更新；只写当前事实。时间只写日期。

- 更新日期：2026-11-21
- 当前版本：`0.2.19-patch1`（`backend/cmd/server/VERSION`）
- 上游同步点：`v0.2.19`（`git log`：`chore: sync upstream v0.2.19 (a3298b46e) and bump to 0.2.19-patch1`）
- v4 迁移：已完成（提交 `docs: v4 项目初始化迁移`），模块 records,dev,frontend,api,ops,protocol；协议链路 ws/grpc
- 已完成：v4 迁移 + 脱敏 + 决策索引重建
- 进行中：填充 v4 文档骨架（api/dev/ops/plan/ui 共 21 个内容文档）
- 阻塞：无
- 下一步：文档骨架填充完成后由主控合入

## 在飞与阻塞

| 项 | 谁在做 | 开始日期 | 当前进展 | 解除条件 |
|---|---|---|---|---|
| 填充 v4 文档骨架 | 文档填充会话 | 2026-11-21 | 21 个内容文档填实 | 通过 skeleton-scan / 链接检查 / --check / 隐私扫描 |

## 协同

- 本轮总协调：主控会话
- 并发上限：本仓同一时刻只一方改 `docs/`
- 冻结文件：`AGENTS.md` 受控块、`decisions/README.md`、`dev/workflow.md`、`devlog/README.md`（流程文档本轮不改）
- 互斥区：`docs/`（本任务 scope）

## 缺口

| 缺口 | 影响 | 何时补 | 记录位置 |
|---|---|---|---|
| 无 OpenAPI 机读导出 | 接口只能手写端点表 | 视需要再引入 | [api/README.md](../api/README.md) |
| 部分运维口径无固定跨环境约定（备份保留策略等） | 部署时需现场确定 | 落地时定 | [ops/backup.md](../ops/backup.md) |
