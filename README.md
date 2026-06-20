# Docker Image Size Race Benchmark 2026

Container image size race: **Node.js vs Python vs Go vs Rust** — scratch vs Alpine builds.

## Results (Podman 5.8.3, Apple M4)

| Runtime | Base Image | Final Size | vs Node |
|---------|-----------|------------|--------|
| **Rust** | scratch | **3.5 MB** | 47x smaller |
| **Go** | scratch | **5.65 MB** | 29x smaller |
| Python | python:3.14-alpine | 53.4 MB | 3x smaller |
| Node.js | node:22-alpine | 163 MB | baseline |

## Methodology

- **Container runtime:** Podman 5.8.3
- **Go binary:** CGO_ENABLED=0, -ldflags="-s -w" (static, stripped)
- **Rust binary:** release profile, LTO enabled
- **Node/Python:** Alpine-based images with runtime included
- **Servers:** same implementations from [memory-race-benchmark-2026](https://github.com/prodgarbagedestroyer/memory-race-benchmark-2026)

## Visualization

Feeds a Remotion bar-race composition in [prod.garbagedestroyer](https://github.com/prodgarbagedestroyer/prod.garbagedestroyer).
