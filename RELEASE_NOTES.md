## sublinkX 2.1.6 · 2026-12-27

### 订阅和节点修复

- 修复批量删除订阅时可能误删其他订阅的问题。订阅列表与关联节点使用独立的选择状态，全选只作用于当前页。
- 修复自动识别二维码强制指定 V2Ray 的问题，切换客户端时避免重复添加 `client` 参数。
- 订阅没有可用节点时，V2Ray、Clash 和 Surge 下载接口返回 HTTP 422，避免客户端用空配置覆盖原订阅。
- 迁移旧数据库时兼容来源为 `NULL` 的节点，避免再次添加时产生重复记录。
- 统一节点备份导入、导出的长度校验，分组名支持最多 1024 字节。
- 修复 Surge 导出遗漏使用大写或混合大小写协议名的 Trojan 节点。

### 相比 2.1.5 的其他变化

- Clash/Mihomo 导出保留 VLESS 链接中有效的 `encryption` 参数。使用 XHTTP 时，请确认客户端内核和服务端均支持相应配置。
- Docker 镜像支持 Linux amd64、386（需 SSE2）、ARMv7 和 ARM64。新增 Linux 32 位 x86 下载包。
- 更新 Axios、domutils、es-toolkit 和 postcss-selector-parser，修复前端依赖审计报告的 10 条告警。

### 升级与校验

1. 备份数据库、模板和部署配置，记下原镜像版本。保留现有数据挂载、环境变量和端口映射。
2. 使用仓库的 Compose 文件时，在部署目录的 `.env` 中设置 `SUBLINK_IMAGE=ghcr.io/hbsx/sublinkx:2.1.6`，再执行以下命令。

   ```sh
   docker compose pull sublinkx
   docker compose up -d --no-deps sublinkx
   docker compose ps sublinkx
   ```

3. 等待容器状态变为 `healthy`，再刷新客户端订阅。若升级异常，切回原镜像并按需恢复备份。

直接下载程序时，请使用同一版本的 `SHA256SUMS` 核对文件。Linux ARM64 设备可下载 `sublink_arm64`。

[历史版本说明](https://github.com/hbsx/sublinkX/blob/5e145600d088f33652b66b04026d36ee9eb1be0b/RELEASE_NOTES.md) · [完整变更](https://github.com/hbsx/sublinkX/compare/2.1.5...2.1.6)
