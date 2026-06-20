# AOT 编译与运行时

## 状态

本页记录 SPACK 编译器与运行时拆分后的目标架构。这是设计方向，不代表所有能力已经实现。

## 目标

SPACK 应该把前端构建产物编译成不可变、预优化的 `.spack` 文件，然后由极简运行时提供 HTTP 静态资源交付。

```text
前端构建产物
-> spack-compiler compile ./dist -o app.spack
-> spack-runtime serve ./app.spack
-> HTTP 静态资源交付
```

编译器可以比较重。运行时应该保持很小。

## 发布产物

| 产物 | 职责 |
| --- | --- |
| `spack-compiler` | 构建期工具。扫描资源、生成变体、写入 `.spack`、校验并输出报告。 |
| `spack-runtime` | 生产运行时。加载 `.spack`、选择响应计划、发送 payload。 |
| `spack-all-in-one` | 可选开发镜像或便利二进制。不是最小生产路径。 |

## 为什么拆分编译器和运行时

当前运行时可以扫描文件、计算元数据、生成压缩变体、生成图片变体、重建 catalog，并管理 artifact cache。

这些能力有价值，但会增加生产二进制体积、镜像体积、启动工作量、内存占用、后台 goroutine 和运行时不确定性。

AOT 模型把确定性工作移动到构建期。生产环境只保留数据面。

## `.spack` 文件模型

V1 应该使用类似归档包的文件，而不是完全不透明的裸二进制文件。

推荐格式是“无整体压缩的归档包 + 运行时二进制索引”：

```text
app.spack

files/
  index.html
  assets/app.js
  assets/app.css
  assets/logo.png

blobs/
  sha256/<hash>
  sha256/<hash>
  sha256/<hash>

.spack/
  index.bin
  manifest.json
  report.json
  checksums.json
```

外层可以类似 ZIP 容器，但 entry 必须使用 store 模式，不做归档级压缩。

不要做整体压缩。每个资源本身已经可以有 Brotli、Gzip、Zstd 或图片变体。整体压缩会让 Range 和 offset 交付变复杂。

## 归档规则

编译器必须强制执行这些规则：

- 所有 entry 必须是 store-only。
- entry path 使用 UTF-8，并统一为 `/` 分隔。
- 拒绝绝对路径。
- 拒绝 `..` 路径逃逸。
- 拒绝反斜杠路径。
- 拒绝符号链接。
- `.spack/` 是 SPACK 保留目录。
- entry 按稳定顺序排序。
- 时间戳由 reproducible 模式或 `SOURCE_DATE_EPOCH` 固定。
- 文件权限固定。
- 大 Bundle 必须支持 ZIP64。

## 运行时索引

`.spack/index.bin` 是运行时热路径索引。运行时不应该在每次请求时扫描归档文件名。

索引应该包含：

- 字符串表。
- 路由表。
- 响应表。
- Header 表。
- 变体表。
- Blob 表。
- Archive entry 表。
- 完整性元数据。

响应指向 blob。blob 指向归档 entry 和字节范围。

```text
route path
-> route id
-> selected response id
-> blob id
-> archive entry offset + length
-> payload delivery
```

## 可以做的预优化

编译器可以提前完成所有不依赖单个请求的工作。

### 路由索引

编译器负责路径归一化、重复路径检测、大小写冲突检测、SPA fallback 目标校验，并写入路由记录。

运行时只做路由查找。

### 响应计划

编译器写入响应记录，包括：

- 状态码。
- Content-Type。
- Content-Length。
- ETag。
- Last-Modified 策略。
- Cache-Control。
- Vary。
- Link 资源提示。
- 安全响应头。
- Payload 引用。

运行时只需要选择响应计划并写出。

### 压缩变体

编译器根据预算和收益率生成 Brotli、Gzip、Zstd 变体。

运行时根据 `Accept-Encoding` 查表选择变体。

### 图片变体

图片生成默认应该属于编译器。

编译器可以使用 libvips 生成不同宽度和格式的图片变体。运行时不需要 libvips。

编译器应该强制执行：

- 不放大原图。
- 最大源文件字节数。
- 最大解码像素数。
- 单资源最大变体数量。
- 最大 Bundle 膨胀比例。
- 最小收益率。
- 图片格式能力检测。

### Blob 去重

编译器对 payload 做 hash，相同内容只保存一次。

去重范围包括原始文件、压缩变体、图片变体和源目录中的重复文件。

### 归档布局

编译器应该把首屏热资源放在相邻位置：

- `index.html`。
- 入口 CSS。
- 入口 JavaScript。
- Vendor JavaScript。
- 关键字体。
- 关键图片。

大下载文件、source map 和冷资源可以放在后面。

### 内存缓存计划

编译器可以给 blob 标记：

- `hot`。
- `critical`。
- `memoryEligible`。
- `rangeEligible`。

运行时可以根据内存预算加载符合条件的小 blob，不需要扫描归档。

### HTML 和 Manifest 分析

编译器可以分析 `index.html`、Vite manifest、Webpack manifest、Rspack manifest 和自定义资源清单。

它可以校验缺失引用，并生成 resource hints。

V1 应该优先生成 `Link` 响应头，而不是直接改写 HTML。

### 条件请求和 Range 元数据

编译器提前准备 ETag、HEAD、304、Range、206、416 所需的元数据。

V1 建议 Range 请求优先使用 identity payload，不对预压缩变体做字节范围交付。

## 运行时职责

运行时应该负责：

- 打开 `.spack`。
- 校验 header 和 index 边界。
- 加载 `index.bin`。
- 构建或加载路由查找结构。
- 选择响应计划。
- 按 archive entry offset 发送 payload。
- 提供健康检查、指标、日志和优雅关闭。

默认运行时不应该包含：

- libvips。
- 运行时图片流水线。
- 运行时压缩流水线。
- Source watcher。
- Catalog rescan。
- Artifact janitor。
- 动态 artifact cache。
- 运行时源文件 hash。

## 校验

`spack-compiler verify app.spack` 应该支持完整校验。

`spack-runtime serve app.spack` 应该支持快速启动校验。

校验范围包括：

- 归档 entry 规则。
- `index.bin` 格式版本。
- Section 边界。
- Route 引用。
- Response 引用。
- Blob 引用。
- Archive entry offset。
- Blob hash。
- Bundle hash。

## 实施阶段

| 阶段 | 交付内容 |
| --- | --- |
| 1 | 引入 `PayloadRef`，统一文件、内存和归档 payload 交付。 |
| 2 | 引入不依赖 Fiber 和 Go 内存布局的 Compile IR。 |
| 3 | 实现 `.spack` 归档 writer 和 `index.bin`。 |
| 4 | 增加 `spack-compiler compile ./dist -o app.spack`。 |
| 5 | 增加 `spack-runtime serve ./app.spack`。 |
| 6 | 将压缩和图片生成迁移到 compiler。 |
| 7 | 增加 manifest 分析、布局优化、签名、overlay、mmap 和 offset sendfile。 |

## 成功标准

第一阶段可生产使用的 AOT 里程碑应该满足：

- 相同输入和配置下，`spack-compiler compile ./dist -o app.spack` 产物可复现。
- `spack-runtime serve ./app.spack` 不扫描源目录即可服务资源。
- 运行时启动不执行压缩和图片生成。
- ETag、HEAD、304、Range、SPA fallback 和压缩变体选择都来自索引。
- 生产运行时不依赖 libvips。
- Runtime 镜像明显小于 all-in-one 镜像。
- 热路径性能不低于当前 prepared filesystem mode。
