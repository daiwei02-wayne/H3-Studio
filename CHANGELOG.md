# H3 Studio · Release history / 更新记录

## [v1.0.6 · Language menu / 语言菜单](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.0.6)

- The language menu now sits in the upper right, just before LAN sharing. On narrow screens, tap the globe.
- Fixed overlapping text and icons on macOS. The label updates when switching between the system default and the same language selected manually.
- 工作台的语言菜单移到右上角，位于「局域网共享」左侧。窄屏上点击地球图标即可切换语言。
- 修复 macOS 上地球图标遮挡语言名称的问题。在「跟随系统」和相同的指定语言之间切换时，按钮文字也会同步更新。

## [v1.0.5 · Languages / 多语言界面](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.0.5)

- Eight offline interface languages cover setup, creation, the shared queue, the library and searchable help. Choose a language using the globe. By default the desktop follows macOS and each LAN browser follows its own preferences.
- The language setting stays on each client. Switching keeps prompts, uploaded files, nicknames and video titles intact.
- 首次安装、工作台、队列状态与帮助搜索支持八种语言，默认跟随系统或浏览器。局域网设备可独立切换，保留当前输入与作品信息。
- 升级前请等待队列结束，按 ⌘Q 退出后替换应用。保留运行组件、模型和作品目录。

## [v1.0.4 · 镜像下载与离线安装](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.0.4)

- 首次安装可选「国内镜像优先」或「仅 GitHub 原站」。默认模式在连接失败、下载持续过慢或校验失败时自动换源，保留可用的断点。
- 在已安装的 Mac 上选择 **H3 Studio → 导出离线组件…**，将导出的文件夹复制到新 Mac，首次启动时点「离线安装…」。四个组件全部校验通过后才安装。
- 模型优先复用本地文件。TaoMate 优先使用魔搭 ModelScope，其他权重可通过 HF Mirror 和原站获取。模型目录需单独准备，支持纯离线导入。
- 从 v1.0.3 升级时，等队列结束，按 ⌘Q 退出并替换应用即可。保留已有运行组件、模型和作品目录。

## [v1.0.3 · 首个公开版本](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.0.3)

面向 Apple Silicon 的 macOS 本地视频工作台。首次公开发布，使用临时签名，尚未经过 Apple 公证。

- 支持文生视频、按时间轴拆分镜头、批量提交和可选的自动合并。
- 可单独安装人物参考与换脸组件，按需下载模型。
- 支持本机和局域网设备共用一个串行任务队列。共享默认关闭。
- 作品库可预览、下载、收藏、归档并在访达中定位成片。
- 首次启动按需获取并校验运行环境。安装镜像附中文快速开始、完整使用手册、软件使用协议和第三方许可说明。

[返回安装指南](./README.md) · [获取安装包](https://github.com/daiwei02-wayne/H3-Studio/releases/latest)
