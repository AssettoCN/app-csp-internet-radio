# 网络电台的上游来源与改动说明

- 上游仓库为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，取自 [`InternetRadio/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/InternetRadio)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。
- 原作者为 x4fab / AC Modders Team。原始 [MIT 许可证](LICENSE) 保留 `Copyright (c) 2023 AC Modders Team`。

## 改动清单

1. 将主脚本 `InternetRadio.lua` 改名为 `csp-internet-radio.lua`，对应独立安装目录 `apps/lua/csp-internet-radio/`。
2. 更新应用元数据和窗口名称。保留 `[CORE]`、窗口 ID、入口、尺寸、标志及其他配置。
3. 翻译主脚本中的用户界面文案，保留原有逻辑、参数、格式占位符、存储键、路径和显式 ImGui 标识。CSP radio 库、外部地址和电台返回的名称与曲目信息均保持原样。
4. 增加中文使用说明与本文件。安装包只包含应用文件和上游许可。

## 未改动文件

根目录 `LICENSE` 与上游仓库根目录原文逐字节一致。以下文件与上游 `InternetRadio/` 中的对应文件逐字节一致。

`icon.png`

## manifest.ini 对照

| 行号 | 字段 | 上游 | 中文独立版 |
| --- | --- | --- | --- |
| 2 | `NAME` | `Internet Radio` | `网络电台` |
| 3 | `AUTHOR` | `x4fab` | `x4fab / AssettoCN 汉化` |
| 4 | `VERSION` | `1.0.5` | `1.0.5-cn.1` |
| 5 | `DESCRIPTION` | `Connect to your favorite radio stations, or just use it to easily add new radio stations to Android Auto.` | `在游戏中搜索、收听和管理网络电台，通过音频流地址添加新电台。` |
| 7 | `URL` | `https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/InternetRadio` | `https://github.com/AssettoCN/app-csp-internet-radio` |
| 15 | `NAME` | `Internet Radio` | `网络电台` |

## csp-internet-radio.lua 汉化对照

行号对应上述固定提交的主脚本。表中保留换行转义和格式占位符。

| 行号 | 原文 | 译文 |
| --- | --- | --- |
| 91 | `Rename` | `重命名` |
| 93 | `Rename station` | `更改电台名称` |
| 93 | `New name for “%s”` | `「%s」的新名称` |
| 93 | `Rename` | `重命名` |
| 93 | `Cancel` | `取消` |
| 97 | `Station renamed` | `已重命名电台` |
| 103 | `Delete` | `删除` |
| 106 | `Station deleted` | `已删除电台` |
| 162 | `Add radio station` | `添加电台` |
| 163 | `Station stream URL` | `电台音频流地址` |
| 184 | `Found station:` | `已找到电台` |
| 187 | `Name: ` | `名称 ` |
| 194 | `Description: %s` | `简介 %s` |
| 197 | `Genre: %s` | `风格 %s` |
| 200 | `URL: ` | `网址 ` |
| 207 | `Bitrate: %s Kb/s` | `比特率 %s Kb/s` |
| 210 | `Failed to load metadata: %s.` | `无法读取电台信息，原因是 %s。` |
| 212 | `Already in the list of known stations.` | `该电台已在列表中。` |
| 214 | `Loading metadata…` | `正在读取电台信息…` |
| 216 | `Enter stream URL first. You can find more URLs here:` | `请先输入音频流地址。可在下方网站查找更多地址。` |
| 224 | `Add station` | `添加电台` |
| 229 | `Cancel` | `取消` |
| 242 | `Search` | `搜索` |
| 263 | `Add station` | `添加电台` |
| 334 | `Automatically connect to the last used station on launch` | `启动时自动连接上次收听的电台` |
| 385 | `<Unknown>` | `<未知>` |
| 422 | `Volume: %.0f%%` | `音量 %.0f%%` |
