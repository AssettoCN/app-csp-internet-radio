# 网络电台（Internet Radio）

在游戏中搜索、收听和管理网络电台，通过音频流地址添加新电台。

这是 Assetto Corsa（神力科莎）Custom Shaders Patch（CSP）Lua 应用的中文独立版。

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-internet-radio)）。如需使用 ZIP 安装，请按以下步骤操作。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-internet-radio/releases/tag/v1.0.5-cn.1) 下载 `app-csp-internet-radio-v1.0.5-cn.1.zip`。请使用发布附件中的安装包。
2. 把 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到游戏根目录。安装后，`assettocorsa/apps/lua/csp-internet-radio/` 下应直接包含 `manifest.ini`、`csp-internet-radio.lua`、`icon.png` 和 `LICENSE`，其余文件保持原有相对路径。
3. 进入赛道，在右侧应用栏中打开「网络电台」。独立目录 `csp-internet-radio` 可避免覆盖 CSP 自带的 `InternetRadio`。使用 OpenShelf 伴侣时请安装 CSP 0.3.x（基线 0.3.1 build 4302+）。

## 使用说明与设置项

打开「网络电台」，选择列表中的电台，使用播放按钮和音量控件收听。此应用通过 CSP 自带的 radio 库播放网络音频，需要能访问相应的电台服务。

- **添加电台**　点击「添加电台」，输入音频流直链，等待电台信息加载。确认名称和比特率后添加，普通网页地址可能无法识别。
- **整理列表**　在搜索框输入电台名，拖动列表项调整顺序，右键可重命名或删除。
- **自动连接**　在窗口设置中选择是否在启动时自动连接上次收听的电台。无法播放时请检查网络及音频流是否仍可访问。

## 上游来源与许可

- 原作者为 x4fab / AC Modders Team，来自 [ac-custom-shaders-patch/app-csp-defaults 的 InternetRadio 目录](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/InternetRadio)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。上游版本 `1.0.5`，中文独立版 `1.0.5-cn.1`。
- 沿用 [MIT 许可证](LICENSE)。[改动说明与汉化对照表](NOTICE.md) 列出了界面译文及原样保留的文件。
