# ZeroTermux-CCS

ZeroTermux-CCS 是基于 [ZeroTermux](https://github.com/hanxinhao000/ZeroTermux) 定制的 Android 终端应用，集成 [CC Switch](https://github.com/farion1231/cc-switch)，方便在手机上管理 AI 编程工具的供应商、模型和本地代理。

## 项目特点

- **终端与配置管理结合**：在 Termux 终端中运行命令行工具，通过 CC Switch 界面管理相关配置。
- **统一管理供应商**：集中维护不同 AI 工具使用的接口和模型配置。
- **本地路由代理**：为 Codex 等工具提供请求转发与协议转换。
- **手机界面适配**：针对触控和竖屏调整 CC Switch 的页面布局。
- **文件与媒体引用** 支持从终端右栏选择文件、图片或视频，把路径插入当前会话。

## 使用入口

从 ZeroTermux 主菜单打开 **CC Switch**，添加供应商并配置模型、路由等选项。命令行工具仍在普通终端会话中使用。

浏览器访问默认地址为 `http://127.0.0.1:17132/`，Web 端口可在 ZeroTermux 设置中修改。CC Switch 的“设置 → 通用 → 外观”可调整界面密度和缩放；手机用量统计保持两列两行，文字随可用宽度换行。

终端右栏的 **添加文件** 可选择外部文件管理器，**添加媒体** 可从相册选取一张图片或一个视频。选中后将路径插入原会话的输入区，由用户确认后发送。能够取得可读原文件时引用原路径，否则使用缓存副本。在支持图片路径粘贴的 Codex 中，有效图片会由 Codex 转为 `[Image #N]` 附件。

## 下载

安装包见本仓库的 [Releases](https://github.com/AGAGAG666/ZeroTermux-CCS/releases)。

## 上游项目

- [ZeroTermux](https://github.com/hanxinhao000/ZeroTermux)：本项目的 Android 终端基础。
- [CC Switch](https://github.com/farion1231/cc-switch)：AI 工具配置管理与本地代理。

本项目为非官方定制版本，与上述上游项目及 OpenAI Codex 无从属关系，亦未获得其背书。

## 许可证

本项目使用 GPLv3-only，见 [LICENSE.md](LICENSE.md)。第三方信息见 [CREDITS.md](CREDITS.md)，上游介绍见 [README.upstream.md](README.upstream.md)。
