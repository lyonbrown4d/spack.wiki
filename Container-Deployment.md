# 容器部署 / Container Deployment

SPACK 的主要使用方式是作为前端构建产物的 runtime image。发布镜像位于 GitHub Container Registry 和 Docker Hub。

The primary way to use SPACK is as a runtime image for frontend build outputs. Published images live in GitHub Container Registry and Docker Hub.

## 镜像 / Images

```powershell
docker pull ghcr.io/lyonbrown4d/spack:latest
docker pull ghcr.io/lyonbrown4d/spack:alpine
docker pull ghcr.io/lyonbrown4d/spack:debian
docker pull lyonbrown4d/spack:latest
docker pull lyonbrown4d/spack:alpine
docker pull lyonbrown4d/spack:debian
```

Tag 规则：

| Tag | Runtime |
| --- | --- |
| `latest` | Alpine |
| `<version>` | Alpine |
| `alpine` | Alpine |
| `alpine-<version>` | Alpine |
| `debian` | Debian slim |
| `debian-<version>` | Debian slim |

Tag policy:

| Tag | Runtime |
| --- | --- |
| `latest` | Alpine |
| `<version>` | Alpine |
| `alpine` | Alpine |
| `alpine-<version>` | Alpine |
| `debian` | Debian slim |
| `debian-<version>` | Debian slim |

## Vite / SPA Dockerfile

```dockerfile
FROM node:22-alpine AS build
WORKDIR /workspace

COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

COPY . .
RUN pnpm build

FROM ghcr.io/lyonbrown4d/spack:latest

COPY --from=build /workspace/dist /app

ENV SPACK_ASSETS_ROOT=/app
ENV SPACK_ASSETS_PATH=/
ENV SPACK_ASSETS_ENTRY=index.html
ENV SPACK_ASSETS_FALLBACK_TARGET=index.html
ENV SPACK_HTTP_PORT=80
ENV SPACK_COMPRESSION_ENABLE=true
ENV SPACK_COMPRESSION_MODE=lazy
ENV SPACK_IMAGE_ENABLE=true

EXPOSE 80 8080
```

## 使用配置文件 / Use a Config File

```dockerfile
FROM ghcr.io/lyonbrown4d/spack:latest

COPY ./dist /app
COPY ./deploy/spack.yaml /etc/spack/spack.yaml

ENV SPACK_ASSETS_ROOT=/app

CMD ["spack", "--config", "/etc/spack/spack.yaml"]
```

## 作为基础镜像 / Runtime Base Image

```dockerfile
FROM ghcr.io/lyonbrown4d/spack:latest AS spack-runtime

ENV SPACK_ASSETS_ROOT=/srv/www
ENV SPACK_ASSETS_PATH=/
ENV SPACK_ASSETS_ENTRY=index.html
ENV SPACK_ASSETS_FALLBACK_TARGET=index.html
ENV SPACK_HTTP_PORT=80
ENV SPACK_DEBUG_ENABLE=true
ENV SPACK_DEBUG_LIVE_PORT=8080

FROM spack-runtime
COPY ./dist /srv/www

EXPOSE 80 8080
```

## 推荐部署策略 / Recommended Deployment Strategy

中文：

- 优先把静态资源 bake 进镜像，而不是运行时挂载可变 volume。
- 让 hashed assets 使用 immutable cache。
- 让 `index.html` 保持可重新验证。
- debug runtime 只暴露在可信网络。
- 使用 `spack_build_info` 和 `spack_runtime_start_time_seconds` 关联发布和重启。
- 如果前端构建工具已经生成 `.br`, `.zst`, `.gz` sidecar，直接随 dist 一起复制进镜像。

English:

- Prefer baking static assets into the image instead of mounting mutable runtime volumes.
- Let hashed assets use immutable cache.
- Keep `index.html` revalidated.
- Expose the debug runtime only on trusted networks.
- Use `spack_build_info` and `spack_runtime_start_time_seconds` to correlate releases and restarts.
- If the frontend build tool already generates `.br`, `.zst`, or `.gz` sidecars, copy them with `dist`.

## Kubernetes 示例 / Kubernetes Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: spack
          image: ghcr.io/lyonbrown4d/spack:latest
          ports:
            - containerPort: 80
            - containerPort: 8080
          env:
            - name: SPACK_ASSETS_ROOT
              value: /app
            - name: SPACK_ASSETS_FALLBACK_TARGET
              value: index.html
            - name: SPACK_COMPRESSION_MODE
              value: lazy
          readinessProbe:
            httpGet:
              path: /readyz
              port: 80
          livenessProbe:
            httpGet:
              path: /livez
              port: 80
```

注意：这个示例假设镜像内已经包含 `/app`。如果使用 ConfigMap 或 PVC 挂载资源，需要确保挂载在 SPACK 启动前可用。

Note: This example assumes `/app` is already included in the image. If assets are mounted via ConfigMap or PVC, ensure they are available before SPACK starts.
