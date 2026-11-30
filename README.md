# NeonLink for TerraMaster TOS

NeonLink 是面向 TerraMaster TOS 的轻量级自托管书签服务说明。

## 应用简介

NeonLink 提供书签标签、搜索、自动图标与可定制背景，并使用 SQLite 保存数据。

- 上游项目：https://github.com/AlexSciFier/neonlink
- Docker 镜像：alexscifier/neonlink:v1.5.0
- 项目仓库：https://github.com/waskevin/tnas-app-neonlink

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v1.5.0，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

Web 界面映射到 NAS 宿主端口 `10623`（容器端口 `3333`）。书签数据与背景图片分别持久化到 `./data` 和 `./backgrounds`。

## 配置与数据

- SQLite 数据目录为容器 `/app/data`，背景图片目录为 `/app/public/static/media/background`。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 NeonLink 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/AlexSciFier/neonlink
- 镜像：https://hub.docker.com/r/alexscifier/neonlink

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
