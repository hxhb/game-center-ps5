# Game Center 1.0.14

Game Center 可在 PS5 上浏览 NAS 游戏库，通过系统安装器流式安装 PKG，并从详情页直接启动已安装游戏。

## 主要更新

- **即时更新已安装列表**。安装完成后，游戏会在下一次页面状态轮询时进入「已安装」，扫描仍在进行时也会更新。
- **优化游戏库扫描**。单个来源扫描失败时保留其最近一次成功收录的游戏，并更新其他可用来源。
- **优化移动端布局**。调整小屏和横屏上的海报墙、搜索、设置和目录选择。传输面板从底部打开，主要操作有更大的触控区域，并适配屏幕安全区。
- **更新 ELF 文件名**。发行文件改为 `game-center.elf`。已有 `local/nasgames` 槽位可通过 `make pm-upload-nasgames` 更新，并沿用 Autoload 设置。

## 下载

- `game-center.elf` 上传到 Payload Manager 后运行。默认地址为 `http://<PS5-IP>:8098/`。
- `SHA256SUMS` 可用 `sha256sum -c SHA256SUMS` 核对下载。
- `nasgames-1.0.14-source.tar.gz` 包含此版本的项目源码、构建脚本及链接依赖源码。

兼容性取决于 PS5 固件和系统安装接口。普通文件夹可导入本地库。ZSTD 和 LZ4 目录可复制到 `/data/homebrew` 后用 Kraken Mount 挂载。

发行版使用 libsmb2 6.2（LGPL-2.1-or-later）和 PS5 Payload SDK v0.50。源码包附带第三方源码、许可文本、`THIRD_PARTY_NOTICES.md` 和重新构建说明。
