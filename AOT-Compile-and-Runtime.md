# AOT Compile and Runtime

## Status

This page records the target architecture for the SPACK compiler/runtime split. It is a design direction, not a statement that all features already exist.

## Goal

SPACK should compile frontend build output into an immutable, pre-optimized `.spack` bundle, then serve that bundle with a minimal runtime.

```text
Frontend build output
-> spack-compiler compile ./dist -o app.spack
-> spack-runtime serve ./app.spack
-> HTTP static delivery
```

The compiler can be heavy. The runtime should be small.

## Published artifacts

| Artifact | Role |
| --- | --- |
| `spack-compiler` | Build-time tool. Scans assets, creates variants, writes `.spack`, verifies and reports. |
| `spack-runtime` | Production runtime. Loads `.spack`, selects response plans, sends payloads. |
| `spack-all-in-one` | Optional developer image or convenience binary. Not the smallest production path. |

## Why split compiler and runtime

The current runtime can scan files, compute metadata, generate compression variants, generate image variants, rebuild catalogs, and manage artifact caches.

Those capabilities are useful, but they increase production binary size, image size, startup work, memory use, background goroutines, and runtime uncertainty.

The AOT model moves deterministic work to build time. Production becomes a data plane.

## `.spack` file model

V1 should use an archive-like file, not a pure opaque binary blob.

The recommended format is a store-only archive with a runtime binary index:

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

The archive is similar to a ZIP container, but entries must be stored without archive-level compression.

Do not apply whole-archive compression. Each resource can already have Brotli, Gzip, Zstd, or image variants. Whole-archive compression makes Range and offset delivery harder.

## Archive rules

The compiler must enforce these rules:

- All entries are store-only.
- Entry paths are UTF-8 and normalized with `/` separators.
- Absolute paths are rejected.
- `..` path traversal is rejected.
- Backslash paths are rejected.
- Symlinks are rejected.
- `.spack/` is reserved for SPACK metadata.
- Entries are sorted for reproducible output.
- Timestamps are fixed by reproducible mode or `SOURCE_DATE_EPOCH`.
- File permissions are normalized.
- ZIP64 must be supported for large bundles.

## Runtime index

`.spack/index.bin` is the hot-path runtime index. The runtime should not scan archive file names for each request.

The index should contain:

- String table.
- Route table.
- Response table.
- Header table.
- Variant table.
- Blob table.
- Archive entry table.
- Integrity metadata.

A response points to a blob. A blob points to an archive entry and byte range.

```text
route path
-> route id
-> selected response id
-> blob id
-> archive entry offset + length
-> payload delivery
```

## Pre-optimizations

The compiler can precompute everything that does not depend on a single request.

### Route index

The compiler normalizes paths, detects duplicate normalized paths, detects case conflicts, validates SPA fallback targets, and writes route records.

Runtime work becomes a route lookup.

### Response plans

The compiler writes response records with:

- Status code.
- Content type.
- Content length.
- ETag.
- Last-Modified policy.
- Cache-Control.
- Vary.
- Link headers.
- Security headers.
- Payload reference.

Runtime work becomes selecting and writing a prepared response plan.

### Compression variants

The compiler generates Brotli, Gzip, and Zstd variants when they meet the configured budget and saving ratio.

The runtime selects variants from `Accept-Encoding` by table lookup.

### Image variants

Image generation belongs in the compiler by default.

The compiler can use libvips to generate width and format variants. The runtime does not need libvips.

The compiler should enforce:

- No upscaling.
- Maximum source bytes.
- Maximum decoded pixels.
- Maximum variants per asset.
- Maximum bundle growth ratio.
- Minimum saving ratio.
- Format capability detection.

### Blob deduplication

The compiler hashes payloads and stores identical content once.

Deduplication applies to original files, compression variants, image variants, and duplicated files in the source tree.

### Archive layout

The compiler should order hot startup assets close together:

- `index.html`.
- Entry CSS.
- Entry JavaScript.
- Vendor JavaScript.
- Critical fonts.
- Critical images.

Large downloads, source maps, and cold assets should be placed later.

### Memory cache plan

The compiler can mark blobs as:

- `hot`.
- `critical`.
- `memoryEligible`.
- `rangeEligible`.

The runtime can load eligible small blobs under a memory budget without scanning the archive.

### HTML and manifest analysis

The compiler can analyze `index.html`, Vite manifests, Webpack manifests, Rspack manifests, and custom asset manifests.

It can validate missing references and generate resource hints.

V1 should prefer `Link` response headers over rewriting HTML.

### Conditional and range metadata

The compiler prepares metadata for ETag, HEAD, 304, Range, 206, and 416 responses.

V1 should prefer identity payloads for Range requests and avoid byte-range serving of precompressed variants.

## Runtime responsibilities

The runtime should:

- Open `.spack`.
- Validate header and index bounds.
- Load `index.bin`.
- Build or load route lookup.
- Select response plans.
- Serve payloads by archive entry offset.
- Support health checks, metrics, logging, and graceful shutdown.

The runtime should not include by default:

- libvips.
- Runtime image pipeline.
- Runtime compression pipeline.
- Source watcher.
- Catalog rescan.
- Artifact janitor.
- Dynamic artifact cache.
- Runtime hashing of source files.

## Verification

`spack-compiler verify app.spack` should support full verification.

`spack-runtime serve app.spack` should support fast startup verification.

Verification should cover:

- Archive entry rules.
- `index.bin` format version.
- Section bounds.
- Route references.
- Response references.
- Blob references.
- Archive entry offsets.
- Blob hashes.
- Bundle hash.

## Implementation phases

| Phase | Deliverable |
| --- | --- |
| 1 | Introduce `PayloadRef` and unify file, memory, and archive payload delivery. |
| 2 | Introduce compile IR independent of Fiber and Go memory layout. |
| 3 | Implement `.spack` archive writer and `index.bin`. |
| 4 | Add `spack-compiler compile ./dist -o app.spack`. |
| 5 | Add `spack-runtime serve ./app.spack`. |
| 6 | Move compression and image generation to compiler. |
| 7 | Add manifest analysis, layout optimization, signatures, overlays, mmap, and offset sendfile. |

## Success criteria

The first production-ready AOT milestone should satisfy:

- `spack-compiler compile ./dist -o app.spack` is deterministic for the same input and config.
- `spack-runtime serve ./app.spack` serves assets without scanning the source directory.
- Runtime startup does not run compression or image generation.
- ETag, HEAD, 304, Range, SPA fallback, and compression variant selection work from the index.
- Production runtime does not require libvips.
- The runtime image is materially smaller than the all-in-one image.
- Hot-path performance is not worse than the current prepared filesystem mode.
