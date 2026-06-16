# 开发与发布 / Development and Release

本页覆盖本地开发、测试、性能 profile、CI 和 release 流程。

This page covers local development, tests, profiling, CI, and release flow.

## 环境 / Environment

主要技术栈：

- Go `1.26.3`
- Fiber v3
- `dix` for dependency injection and lifecycle
- `collectionx`, `lo`, `mo` for collection and option-style helpers
- `gocron` for internal scheduled tasks
- `observabilityx` for metrics integration
- GoReleaser for GitHub Release, GHCR images, and Docker Hub images

Main stack:

- Go `1.26.3`
- Fiber v3
- `dix` for dependency injection and lifecycle
- `collectionx`, `lo`, `mo` for collection and option-style helpers
- `gocron` for internal scheduled tasks
- `observabilityx` for metrics integration
- GoReleaser for GitHub Release, GHCR images, and Docker Hub images

## 常用开发命令 / Common Development Commands

```powershell
task test
task lint
task check
task build
```

说明：

- `task test`: `go test ./...`
- `task lint`: golangci-lint
- `task check`: staticcheck
- `task build`: 构建当前平台 binary

Description:

- `task test`: `go test ./...`
- `task lint`: golangci-lint
- `task check`: staticcheck
- `task build`: build current-platform binary

## SPA Fixture

```powershell
pnpm -C test build
$env:SPACK_ASSETS_ROOT = (Resolve-Path .\test\build\dist).Path
go run .
```

或：

```powershell
pnpm -C test build
go run . --assets.root=./test/build/dist --assets.path=/ --assets.entry=index.html
```

This fixture validates:

- static asset serving
- SPA fallback
- runtime compression generation
- catalog route

## Benchmark and Profiling

```powershell
task perf:bench
task perf:bench:static
task perf:k6
task perf:k6:frontend
task perf:k6:split
```

Profile：

```powershell
task perf:profile:resolver
task perf:profile:cache
task perf:profile:pipeline
task perf:profile:http
go tool pprof .\tmp\perf\http.cpu.pprof
```

中文：k6 系列任务需要 Docker，会构建本地 `spack-k6-bench:local` 镜像，然后运行 SPACK、SPACK prefork、Nginx 和 k6 容器。

English: The k6 tasks require Docker. They build a local `spack-k6-bench:local` image, then run SPACK, SPACK prefork, Nginx, and k6 containers.

## CI

GitHub Actions `CI` workflow 在 push 和 pull request 时运行：

The GitHub Actions `CI` workflow runs on push and pull request:

- Go setup from `go.mod`
- install Task
- `task lint`
- `task check`
- `task test`
- `task build`

CI 覆盖：

- `ubuntu-latest`
- `windows-latest`

CI platforms:

- `ubuntu-latest`
- `windows-latest`

## Release

发布由 tag 触发：

Release is tag-driven:

```powershell
task release VERSION=1.1.8
```

或自动递增：

```powershell
task release:bump:patch
task release:bump:minor
task release:bump:major
```

Tag 格式：

```text
v1.1.8
```

## 发布产物 / Release Artifacts

GoReleaser 发布：

- GitHub Release archives
- checksums
- GHCR container images
- Docker Hub container images

GoReleaser publishes:

- GitHub Release archives
- checksums
- GHCR container images
- Docker Hub container images

镜像仓库：

```text
ghcr.io/lyonbrown4d/spack
lyonbrown4d/spack
```

Tags：

| Tag | 说明 / Description |
| --- | --- |
| `latest` | Alpine runtime latest |
| `<version>` | Alpine runtime version |
| `alpine` | Alpine runtime latest |
| `alpine-<version>` | Alpine runtime version |
| `debian` | Debian slim runtime latest |
| `debian-<version>` | Debian slim runtime version |

## 发布流程图 / Release Flow

```mermaid
flowchart LR
    Commit["main branch commit"] --> Tag["push v* tag"]
    Tag --> Action["GitHub Actions Release workflow"]
    Action --> GoReleaser["GoReleaser"]
    GoReleaser --> Archives["GitHub Release archives"]
    GoReleaser --> Checksums["checksums.txt"]
    GoReleaser --> GHCR["ghcr.io/lyonbrown4d/spack"]
    GoReleaser --> DockerHub["lyonbrown4d/spack"]
```

## Docker Hub Credentials

Release workflow 需要两个 repository secrets：

- `DOCKERHUB_USERNAME`: Docker Hub username, currently `lyonbrown4d`
- `DOCKERHUB_TOKEN`: Docker Hub Access Token with image push permission

The Release workflow logs in to both GHCR and Docker Hub before running GoReleaser.

## 本地发布校验 / Local Release Validation

```powershell
task release:goreleaser:check
task release:goreleaser:snapshot
```

中文：正式发布前应先跑 `release:goreleaser:check`。如果改动涉及 Dockerfile、GoReleaser 或平台矩阵，建议跑 snapshot release。

English: Run `release:goreleaser:check` before publishing. If Dockerfile, GoReleaser, or platform matrix changes, run a snapshot release locally.

## 贡献约定 / Contribution Notes

- 优先通过 `dix` module/lifecycle 装配依赖。
- 面向 collection 的简化优先考虑 `collectionx`, `lo`, `mo`。
- 不通过 `nolint` 或调整 lint 配置绕过问题。
- 避免在配置层暴露内部 scheduler 细节。
- 性能改动应补 benchmark 或至少跑相关 profile。

Contribution conventions:

- Prefer `dix` module/lifecycle for dependency wiring.
- Prefer `collectionx`, `lo`, and `mo` for collection-oriented simplification.
- Do not bypass lint issues with `nolint` or lint config changes.
- Do not expose internal scheduler details as user configuration.
- Performance changes should add benchmarks or at least run relevant profiles.
