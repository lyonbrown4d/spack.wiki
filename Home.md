# SPACK Wiki

SPACK 是一个面向容器化前端应用的静态资源运行时。它不是通用 Web Server，也不是反向代理，而是把 SPA / frontend build output 当作运行时资产进行扫描、索引、优化和高性能分发。

SPACK is a container-first static asset runtime for SPA and frontend build outputs. It is not a general-purpose web server or reverse proxy. It focuses on scanning, indexing, optimizing, and serving frontend artifacts efficiently.

## 文档导航 / Documentation

| 页面 / Page | 内容 / Content |
| --- | --- |
| [快速开始 / Quick Start](Quick-Start) | 最小运行、Docker 用法、SPA fixture 验证 |
| [配置参考 / Configuration](Configuration) | 配置来源、环境变量、CLI flags、各模块配置 |
| [容器部署 / Container Deployment](Container-Deployment) | GHCR 镜像、Dockerfile 模板、运行建议 |
| [架构设计 / Architecture](Architecture) | 运行时模块、DI、事件、调度、数据平面图 |
| [请求生命周期 / Request Lifecycle](Request-Lifecycle) | 从 HTTP 请求到 prepared response 的完整流程 |
| [压缩与图片 / Compression and Images](Compression-and-Images) | gzip、brotli、zstd、sidecar、图片变体 |
| [缓存与性能 / Cache and Performance](Cache-and-Performance) | prepared snapshot、memory cache、cache policy、k6 对比 |
| [可观测性 / Observability](Observability) | Prometheus、Grafana、debug runtime、指标体系 |
| [开发与发布 / Development and Release](Development-and-Release) | 本地开发、测试、性能 profile、GitHub Release |
| [FAQ](FAQ) | 常见问题和运行行为解释 |

## 能力边界 / Scope

SPACK 当前聚焦以下能力：

- SPA/static asset serving
- `index.html` fallback for client-side routing
- static-file-first `robots.txt` serving with generated fallback
- in-memory runtime catalog and prepared response snapshot
- `gzip`, `brotli`, and `zstd` compressed variants
- precompressed sidecar recognition, for example `app.js.br`, `app.js.zst`, and `app.js.gz`
- on-demand image width and format variants
- frontend resource hints and immutable cache policy
- in-memory hot asset cache and startup warmup
- `sendfile` delivery and HTTP range requests
- `ETag`, `Last-Modified`, `Cache-Control`, `Expires`, and `304 Not Modified`
- internal scheduled tasks for source rescan, artifact cleanup, and cache warmup
- Prometheus metrics, Grafana dashboards, debug runtime, and health endpoints

SPACK intentionally keeps these out of scope:

- reverse proxy
- TLS termination
- dynamic rewrite DSL
- scripting plugins
- Nginx-style complex `location` semantics
- multi-tenant virtual-host routing

SPACK is deliberately narrower than Nginx. The tradeoff is that it can make frontend runtime assumptions explicit and optimize the static serving hot path aggressively.

## 核心思想 / Core Idea

```mermaid
flowchart LR
    Source["Frontend build output<br/>前端构建产物"] --> Scan["Scan and catalog<br/>扫描并索引"]
    Scan --> Prepare["Prepared response snapshot<br/>预编译响应快照"]
    Prepare --> Serve["Fast HTTP serving<br/>高性能 HTTP 分发"]
    Scan --> Pipeline["Compression and image pipeline<br/>压缩与图片流水线"]
    Pipeline --> Prepare
    Serve --> Metrics["Metrics and events<br/>指标与事件"]
    Metrics --> Pipeline
```

中文：SPACK 把静态资源目录扫描成运行时 catalog，再编译成不可变的 prepared response snapshot。请求热路径优先命中 prepared snapshot，避免每个请求重复做路径、header、cache policy 和 variant 选择计算。

English: SPACK scans the asset directory into a runtime catalog, then compiles it into an immutable prepared response snapshot. The hot request path prefers snapshot lookup so path normalization, headers, cache policy, and variant selection do not need to be recomputed repeatedly.

## 推荐入口 / Recommended Entry Points

如果你是使用者，从 [快速开始 / Quick Start](Quick-Start) 和 [配置参考 / Configuration](Configuration) 开始。

If you are deploying SPACK, start with [Quick Start](Quick-Start) and [Configuration](Configuration).

如果你要理解实现，从 [架构设计 / Architecture](Architecture) 和 [请求生命周期 / Request Lifecycle](Request-Lifecycle) 开始。

If you are working on SPACK internals, start with [Architecture](Architecture) and [Request Lifecycle](Request-Lifecycle).
