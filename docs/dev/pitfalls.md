# 踩坑记录

> 只写能复用的排查路径，不贴长日志。本项目已整理的坑点集中在 [DEV_GUIDE.md](../../DEV_GUIDE.md) 的「常见坑点」；下表是摘要 + 链接，细节以原文为准。

## 已有坑点（见 DEV_GUIDE.md）

| 现象 | 根因 | 出处 |
|---|---|---|
| CI `pnpm install --frozen-lockfile` 失败 | `package.json` 新增依赖未同步 `pnpm-lock.yaml` | DEV_GUIDE.md「坑 1」 |
| pnpm 安装报 EPERM | 曾用 npm 装过 `node_modules`，目录冲突 | DEV_GUIDE.md「坑 2」 |
| bcrypt hash 丢失 | PowerShell 把 `$2a` 当变量转义 | DEV_GUIDE.md「坑 3」 |
| psql 找不到中文路径 | psql 不支持中文路径 | DEV_GUIDE.md「坑 4」 |
| 编译报 `does not implement interface` | Go interface 新增方法后 stub 未补全 | DEV_GUIDE.md「坑 6」 |
| psql 连 localhost 报错 | 先试 IPv6 (::1) 再回退 | DEV_GUIDE.md「坑 7」 |
| 本地 Windows 没有 make | CI 用 make，本地需用替代命令 | DEV_GUIDE.md「坑 8」 |
| 改 `ent/schema/*.go` 不生效 | 必须重跑 `go generate ./ent` 再生成 | DEV_GUIDE.md「坑 9」 |
| 前端测试过、后端调用失败 | 模型映射被批量误改 | DEV_GUIDE.md「坑 10」 |

## 近期 `git log` 里的修复（真实踩坑）

| 现象 | 修复提交（`git log --oneline`） |
|---|---|
| vue-i18n 版本与 CI Node 版本不兼容 | `fix(ci): use Node 22 for vue-i18n 11 compatibility` |
| vue-i18n 11.4.16 安全漏洞（GHSA-83rm-6c8r-g728） | `fix(frontend): upgrade vue-i18n to 11.4.16` |
| OAuth 透传非流式响应无 Content-Type 时解析失败 | `fix(openai): detect SSE body without Content-Type in OAuth passthrough non-stream` |
| `/v1beta/models` 列表/详情未按声明模型映射应答 | `fix(gemini): …按声明的模型应答` |
| 渠道更新丢失 web_search_emulation 平台维度 | `fix(channels): preserve web_search_emulation platform dimensions on update` |
| 分页 offset 溢出 | `fix(…): fix/pagination-offset-overflow` |
| 模型广场分组定价错乱 | `fix(model-plaza-group-pricing)` |
| 国产供应商 429 冷却过短 | `fix(cn-frequency-429-short-cooldown)` |

## 排查前置

- 后端日志位置由 `log.output.file_path` 决定；网关上游错误体日志受 `gateway.log_upstream_error_body_max_bytes` 限制并脱敏（见 [config.md](config.md)）。
- 无法复现时记录时间、版本、提交号，标「未复现」；不要靠拉长超时换绿（见 [testdata.md](testdata.md) 测试纪律）。

## 相关链接

- 架构与数据流见 [architecture.md](architecture.md)。
- 配置项与默认值见 [config.md](config.md)。
- 测试数据的构造与回放见 [testdata.md](testdata.md)。
