## 2026-12-21 · VLESS 订阅修复与 Linux x86 支持

### 订阅与客户端

- 修复 Clash/Mihomo YAML 导出时丢失 VLESS `encryption` 的问题。原链接中的非空加密参数会写入节点。缺少该参数、值为空或为 `none`（忽略大小写）时省略该字段。
- XHTTP 的 H3 和 H2 节点都可以保留原链接中的后量子加密参数。SubLinkX 不生成密钥，也不会自动开启加密或切换传输协议。
- 使用 Clash Party 时，请确认所选内核同时支持 XHTTP 和对应的 VLESS 加密方式。刷新订阅后，检查节点的 `encryption`、`alpn` 和 `xhttp-opts`。如果之前使用脚本补写这些字段，先停用相关覆写再验证原始订阅。

### 构建与依赖

- Docker 镜像新增 `linux/386`（32 位 x86，需 SSE2），继续支持 `linux/amd64`（Intel/AMD 64 位）、`linux/arm/v7` 和 `linux/arm64`。构建脚本和安装脚本增加了对 `sublink_386` 的支持。
- 升级 `golang.org/x/net` 至 `v0.64.0`，更新前端依赖及锁文件。[GitHub Actions](https://github.com/hbsx/sublinkX/actions/runs/50798630126) 已通过 Go 测试、漏洞检查、前端测试、构建和依赖审计，并发布四种架构的镜像。

### Docker 升级

本次为主分支镜像更新。固定版本为 `ghcr.io/hbsx/sublinkx:sha-feb2e45`，也可使用跟随主分支更新的 `latest`。历史版本标签保持不变。

1. 备份数据库、模板和部署配置，记下原镜像版本。保留现有数据挂载、环境变量和端口映射。
2. 使用仓库提供的 Compose 文件时，在原部署目录的 `.env` 中设置 `SUBLINK_IMAGE=ghcr.io/hbsx/sublinkx:sha-feb2e45`，然后执行以下命令。使用 `docker run` 部署时，拉取镜像后沿用原参数重建容器。

   ```sh
   docker compose pull sublinkx
   docker compose up -d --no-deps sublinkx
   docker compose ps sublinkx
   ```

3. 等待容器状态变为 `healthy`，再刷新客户端订阅。若升级异常，切回原镜像并按需恢复备份。

### 验证范围

ARM64 部署已通过容器健康检查和升级前后订阅比对。测试覆盖 XHTTP 的 H3、H2 节点及其加密字段。32 位 x86 已完成编译和镜像构建，尚未在实体机上验证。

## 2.1.5 · 2026-10-13

### 修复 TUIC 订阅

- 正确解析从 v2rayN 导出的 `UUID%3A密码`，分别写入 Mihomo 节点的 `uuid` 和 `password`。
- 将 TUIC 链接中的 `allow_insecure=1` 作为单节点 `skip-cert-verify: true` 输出；支持小写的拥塞控制和 UDP 转发参数，并使用 Mihomo 对应字段。
- 增加 TUIC 解析和 Clash、Surge 输出的回归测试。

### 升级与验证

- Docker 镜像：`ghcr.io/hbsx/sublinkx:2.1.5`。升级前备份数据，重建容器时保留原有 `db`、`template`、`logs` 挂载和账号，再刷新 Mihomo 订阅。仅重启 `2.1.4` 容器不会更新程序。
- Docker 构建覆盖 Linux AMD64、ARMv7、ARM64；Release 提供 Linux AMD64/ARM64、Windows AMD64 和 `SHA256SUMS`。
- `go test ./...` 通过；GitHub Actions 的完整测试和多架构镜像构建通过。
