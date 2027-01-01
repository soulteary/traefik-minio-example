# Traefik v3 和 MinIO 快速上手示例

## Local example builds

The former community downloads are no longer served by MinIO. This example
builds the archived MinIO server (2025-10-15) and client (2025-08-13)
from checksum-verified sources with Go 1.27.5. These versions receive no
upstream maintenance. Use isolated test data only. Do not expose these
examples to the public internet or attach existing production volumes.

Build the image from this checkout with `docker build -f Dockerfile.minio -t local/minio-community:2025-10-15 .`
before starting the example. The source release does not publish a container.


本项目旨在演示如何快速上手 MinIO，MinIO 的单独使用及搭配 Traefik 使用。

如果你觉得这个例子有帮到你，欢迎点赞✨（star），如果你希望收到这个项目的更新推送，可以点击关注 👀（watch）并选择适合自己的关注模式。

## 完整使用方法

- [《Docker 环境下使用 Traefik v3 和 MinIO 快速搭建私有化对象存储服务》](https://soulteary.com/2024/08/05/best-practices-for-traefik-3-and-minio-in-docker-getting-started-quickly.html)

## 相关程序

- https://github.com/soulteary/traefik-v3-example
- https://github.com/traefik/traefik
