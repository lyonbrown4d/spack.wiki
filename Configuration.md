# 配置参考 / Configuration

SPACK 的配置目标是让容器运行时行为可显式声明，同时避免把内部实现细节暴露给用户。

SPACK configuration is designed to make runtime behavior explicit without exposing internal implementation details to end users.

## 配置优先级 / Precedence

配置来源按以下顺序合并，越后面的优先级越高：

Configuration sources are merged in this order. Later sources override earlier ones:

1. built-in defaults
2. `.env` and `.env.local`
3. files passed by `--config`
4. environment variables
5. CLI flags

示例：

```powershell
go run . --config .\spack.yaml --config .\spack.local.yaml --http.port=8080 --assets.root=.\dist
```

CLI flag 使用配置路径形式，例如 `--compression.mode=warmup`。

CLI flags use config-path names, for example `--compression.mode=warmup`.

## 必填配置 / Required Configuration

| Key | Env | 说明 / Description |
| --- | --- | --- |
| `assets.root` | `SPACK_ASSETS_ROOT` | 静态资源根目录。必须指向存在的目录。Asset root directory. Must exist. |

## HTTP

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `http.port` | `SPACK_HTTP_PORT` | `80` | 主 HTTP 服务端口 / Main HTTP port |
| `http.low_memory` | `SPACK_HTTP_LOW_MEMORY` | `true` | Fiber low-memory mode / Fiber low-memory mode |
| `http.prefork` | `SPACK_HTTP_PREFORK` | `false` | Fiber prefork mode / Fiber prefork mode |
| `http.expose_server_header` | `SPACK_HTTP_EXPOSE_SERVER_HEADER` | `false` | 是否暴露 Server header / Whether to expose Server header |
| `http.expose_server_version` | `SPACK_HTTP_EXPOSE_SERVER_VERSION` | `false` | 是否暴露版本 / Whether to expose version |
| `http.request_log_detail` | `SPACK_HTTP_REQUEST_LOG_DETAIL` | `false` | 更详细的请求日志 / More detailed request logs |

### Memory Cache

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `http.memory_cache.enable` | `SPACK_HTTP_MEMORY_CACHE_ENABLE` | `true` | 开启小文件内存缓存 / Enable small-file memory cache |
| `http.memory_cache.warmup` | `SPACK_HTTP_MEMORY_CACHE_WARMUP` | `true` | 启动预热 / Startup warmup |
| `http.memory_cache.max_entries` | `SPACK_HTTP_MEMORY_CACHE_MAX_ENTRIES` | `1024` | 最大条目数 / Maximum entries |
| `http.memory_cache.max_bytes` | `SPACK_HTTP_MEMORY_CACHE_MAX_BYTES` | `67108864` | 最大成本字节 / Maximum cache cost in bytes |
| `http.memory_cache.max_file_size` | `SPACK_HTTP_MEMORY_CACHE_MAX_FILE_SIZE` | `65536` | 可缓存文件上限 / Maximum cacheable file size |
| `http.memory_cache.ttl` | `SPACK_HTTP_MEMORY_CACHE_TTL` | `5m` | 缓存 TTL / Cache TTL |

中文：memory cache 使用 Ristretto，适合小型热文件。大文件和 range request 仍优先走 `sendfile`。

English: The memory cache uses Ristretto and is intended for small hot files. Large files and range requests still prefer `sendfile`.

## Assets

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `assets.backend` | `SPACK_ASSETS_BACKEND` | `local` | 当前支持 local / Currently supports local |
| `assets.root` | `SPACK_ASSETS_ROOT` | empty | 源资源目录 / Source asset directory |
| `assets.path` | `SPACK_ASSETS_PATH` | `/` | HTTP 挂载路径 / HTTP mount path |
| `assets.entry` | `SPACK_ASSETS_ENTRY` | `index.html` | 目录请求入口文件 / Entry file for directory requests |
| `assets.fallback.on` | `SPACK_ASSETS_FALLBACK_ON` | `not_found` | fallback 条件 / Fallback trigger |
| `assets.fallback.target` | `SPACK_ASSETS_FALLBACK_TARGET` | `index.html` | SPA fallback 目标 / SPA fallback target |

`assets.fallback.on` 支持：

- `not_found`: lookup miss 时返回 fallback。
- `forbidden`: 权限或策略拒绝时返回 fallback。

Supported `assets.fallback.on` values:

- `not_found`: return fallback on lookup miss.
- `forbidden`: return fallback on access denial.

## Robots

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `robots.enable` | `SPACK_ROBOTS_ENABLE` | `true` | 开启 robots fallback / Enable robots fallback |
| `robots.override` | `SPACK_ROBOTS_OVERRIDE` | `false` | 是否覆盖静态文件 / Whether to override static file |
| `robots.user_agent` | `SPACK_ROBOTS_USER_AGENT` | `*` | User-agent |
| `robots.allow` | `SPACK_ROBOTS_ALLOW` | `/` | Allow rule |
| `robots.disallow` | `SPACK_ROBOTS_DISALLOW` | empty | Disallow rule |
| `robots.sitemap` | `SPACK_ROBOTS_SITEMAP` | empty | Sitemap URL |
| `robots.host` | `SPACK_ROBOTS_HOST` | empty | Host |

行为规则：

- 如果源目录中存在 `robots.txt`，默认直接服务静态文件。
- 如果不存在 `robots.txt` 且 `robots.enable=true`，SPACK 使用 embed template 生成简单 fallback。
- 如果 `robots.override=true`，即使存在静态 `robots.txt` 也使用配置生成。

Behavior:

- If a scanned `robots.txt` exists, SPACK serves it as-is by default.
- If no `robots.txt` exists and `robots.enable=true`, SPACK generates a fallback from an embedded template.
- If `robots.override=true`, generated output is used even when a static file exists.

## Compression

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `compression.enable` | `SPACK_COMPRESSION_ENABLE` | `true` | 开启压缩流水线 / Enable compression pipeline |
| `compression.mode` | `SPACK_COMPRESSION_MODE` | `lazy` | `lazy`, `warmup`, `off` |
| `compression.cache_dir` | `SPACK_COMPRESSION_CACHE_DIR` | OS temp `spack-cache` | 生成变体目录 / Generated variant directory |
| `compression.min_size` | `SPACK_COMPRESSION_MIN_SIZE` | `1024` | 最小压缩大小 / Minimum size |
| `compression.workers` | `SPACK_COMPRESSION_WORKERS` | `2` | 压缩 worker 数 / Compression workers |
| `compression.queue_size` | `SPACK_COMPRESSION_QUEUE_SIZE` | `128` | lazy 队列大小 / Lazy queue capacity |
| `compression.encodings` | `SPACK_COMPRESSION_ENCODINGS` | `br,zstd,gzip` | 启用编码 / Enabled encodings |
| `compression.cleanup_every` | `SPACK_COMPRESSION_CLEANUP_EVERY` | `5m` | 清理周期 / Cleanup interval |
| `compression.max_age` | `SPACK_COMPRESSION_MAX_AGE` | `168h` | 通用生成物最大年龄 / General artifact max age |
| `compression.encoding_max_age` | `SPACK_COMPRESSION_ENCODING_MAX_AGE` | `168h` | 压缩变体最大年龄 / Encoding artifact max age |
| `compression.image_max_age` | `SPACK_COMPRESSION_IMAGE_MAX_AGE` | `336h` | 图片变体最大年龄 / Image artifact max age |
| `compression.max_cache_bytes` | `SPACK_COMPRESSION_MAX_CACHE_BYTES` | `1073741824` | 生成物总上限 / Total artifact byte budget |
| `compression.encoding_max_cache_bytes` | `SPACK_COMPRESSION_ENCODING_MAX_CACHE_BYTES` | `0` | 压缩命名空间上限 / Encoding namespace limit |
| `compression.image_max_cache_bytes` | `SPACK_COMPRESSION_IMAGE_MAX_CACHE_BYTES` | `0` | 图片命名空间上限 / Image namespace limit |
| `compression.brotli_quality` | `SPACK_COMPRESSION_BROTLI_QUALITY` | `5` | Brotli quality |
| `compression.zstd_level` | `SPACK_COMPRESSION_ZSTD_LEVEL` | `3` | Zstd level |
| `compression.gzip_level` | `SPACK_COMPRESSION_GZIP_LEVEL` | `5` | Gzip level |

## Images

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `image.enable` | `SPACK_IMAGE_ENABLE` | `true` | 开启图片变体 / Enable image variants |
| `image.widths` | `SPACK_IMAGE_WIDTHS` | `640,1280,1920` | 允许宽度 / Allowed widths |
| `image.formats` | `SPACK_IMAGE_FORMATS` | empty | warmup/default 输出格式 / Warmup/default formats |
| `image.jpeg_quality` | `SPACK_IMAGE_JPEG_QUALITY` | `78` | JPEG quality |

请求示例：

```text
/assets/photo.jpg?w=640
/assets/photo.jpg?format=png
/assets/photo.jpg?w=640&format=jpeg
```

## Frontend

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `frontend.resource_hints.enable` | `SPACK_FRONTEND_RESOURCE_HINTS_ENABLE` | `true` | HTML resource hints |
| `frontend.resource_hints.early_hints` | `SPACK_FRONTEND_RESOURCE_HINTS_EARLY_HINTS` | `false` | HTTP 103 Early Hints |
| `frontend.resource_hints.max_links` | `SPACK_FRONTEND_RESOURCE_HINTS_MAX_LINKS` | `16` | 最大 Link 数 / Maximum Link headers |
| `frontend.resource_hints.max_header_bytes` | `SPACK_FRONTEND_RESOURCE_HINTS_MAX_HEADER_BYTES` | `4096` | Link header 字节上限 / Link header byte limit |
| `frontend.immutable_cache.enable` | `SPACK_FRONTEND_IMMUTABLE_CACHE_ENABLE` | `true` | hashed asset immutable cache |
| `frontend.immutable_cache.max_age` | `SPACK_FRONTEND_IMMUTABLE_CACHE_MAX_AGE` | `8760h` | immutable cache max-age |

## Debug and Metrics

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `debug.enable` | `SPACK_DEBUG_ENABLE` | `true` | debug runtime |
| `debug.address` | `SPACK_DEBUG_ADDRESS` | `0.0.0.0` | debug bind address |
| `debug.live_port` | `SPACK_DEBUG_LIVE_PORT` | `8080` | debug runtime port |
| `debug.pprof_prefix` | `SPACK_DEBUG_PPROF_PREFIX` | `/pprof` | pprof prefix |
| `metrics.prefix` | `SPACK_METRICS_PREFIX` | `/prometheus` | metrics endpoint |

## Logger

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `logger.level` | `SPACK_LOGGER_LEVEL` | `debug` | `debug`, `info`, `warn`, `error` |
| `logger.console.enabled` | `SPACK_LOGGER_CONSOLE_ENABLED` | `true` | console logging |
| `logger.file.enabled` | `SPACK_LOGGER_FILE_ENABLED` | `false` | file logging |
| `logger.file.path` | `SPACK_LOGGER_FILE_PATH` | empty | log file path |
| `logger.file.max_size` | `SPACK_LOGGER_FILE_MAX_SIZE` | `0` | rotation size |
| `logger.file.max_age` | `SPACK_LOGGER_FILE_MAX_AGE` | `0` | rotation age |
| `logger.file.max_files` | `SPACK_LOGGER_FILE_MAX_FILES` | `0` | rotation count |

## Async and Internal Scheduler

| Key | Env | Default | 说明 / Description |
| --- | --- | --- | --- |
| `async.workers` | `SPACK_ASYNC_WORKERS` | `runtime.NumCPU()` | 共享异步并发上限 / Shared async concurrency limit |

内部定时任务不暴露为用户配置：

- source rescan
- artifact janitor
- cache warmer

Internal scheduled tasks are not exposed as user configuration because they are runtime architecture concerns, not deployment policy knobs.
