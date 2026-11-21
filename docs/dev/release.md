# 构建与发布

> 事实来自根 `Makefile`、`backend/Makefile`、`.goreleaser.yaml`、`Dockerfile`、`deploy/`、`.github/workflows/`。版本号以 `backend/cmd/server/VERSION` 与 tag 为准。

## 1 版本号

- 版本号文件：`backend/cmd/server/VERSION`（当前值 `0.2.19-patch1`）。
- 解析脚本 `backend/scripts/resolve-version.sh`：优先取当前 checkout 的 release tag（`vX.Y.Z`），否则读 VERSION 文件。
- 构建时注入：`backend/Makefile` 用 `-X main.Version=$(VERSION)`（`backend/Makefile:3-4`）；goreleaser 注入 `main.Commit` / `main.Date` / `main.BuildType`（`.goreleaser.yaml:28-32`）。
- 版本演进以 `git log` 为准：最近一次上游同步 `chore: sync upstream v0.2.19 … bump to 0.2.19-patch1`。

## 2 本地构建

```bash
# 一键编译前后端（根目录）
make build                       # = build-backend + build-frontend
# 后端（不嵌入前端）
make -C backend build            # 产物 backend/bin/server
# 后端（嵌入前端，发行用）
make -C backend build-embed      # go build -tags embed
# 前端
pnpm --dir frontend run build    # vue-tsc + vite build
```

测试：

```bash
make test                        # 后端 go test ./... + golangci-lint + 前端 lint/typecheck/vitest
make -C backend test-unit        # go test -tags=unit ./...
make -C backend test-integration # go test -tags=integration ./...
make -C backend test-e2e         # ./scripts/e2e-test.sh
```

## 3 发布（goreleaser + Docker）

- goreleaser 配置 `.goreleaser.yaml`：`project_name: sub2api`，构建目标 linux/windows/darwin × amd64/arm64（`:9-26`）。
- Docker 镜像：DockerHub + GHCR，amd64/arm64 双架构，manifest 合并（`.goreleaser.yaml:56-169`）；`skip_push` 受环境变量 `DOCKERHUB_USERNAME` 控制。
- 发布说明完全用 tag 消息（`changelog.disable: true`，`.goreleaser.yaml:51-53`），发布元数据见 `.github/workflows/release.yml`。
- 本地镜像构建脚本：`deploy/build_image.sh`；一键部署 `deploy/docker-deploy.sh`、`deploy/install.sh`。

## 4 CI

`.github/workflows/`：`backend-ci.yml`（后端 CI）、`release.yml`（goreleaser 发布）、`security-scan.yml`、`cla.yml`。CI 要求前端用 pnpm 且 `pnpm-lock.yaml` 同步提交（见 [DEV_GUIDE.md](../../DEV_GUIDE.md)）。

## 5 产物与校验

| 产物 | 命名 | 校验 |
|---|---|---|
| 二进制归档 | `{{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}`（windows 为 `.zip`） | `.goreleaser.yaml:34-43` |
| 校验和 | `checksums.txt`（SHA256） | `.goreleaser.yaml:47-49` |
| Docker 镜像 | `{{ .Env.DOCKERHUB_USERNAME }}/sub2api:{{ .Version }}`、`:latest`、`:{{ .Major }}.{{ .Minor }}`、`:{{ .Major }}`（GHCR 同理） | `.goreleaser.yaml:126-169` |

## 6 回滚

管理面提供 `GET /admin/system/rollback-versions`、`POST /admin/system/rollback`、`POST /admin/system/restart`（`backend/internal/server/routes/admin.go:677-680`），升级/回滚操作步骤见 [ops/upgrade.md](../ops/upgrade.md)。
