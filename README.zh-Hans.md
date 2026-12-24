# H3 Studio

[English](./README.md) · **简体中文** · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**在 Mac 上把一段话变成视频。** 写下画面，或把完整剧本拆成多个分镜。生成后可以下载整片，也可以挑出单独的镜头。运行组件和模型装好后，生成过程在本机完成，可离线使用，无 Token 费用。

**[下载 macOS 安装包 · v1.4.1](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.4.1/H3-Studio-1.4.1-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.4.1/H3-Studio-1.4.1-macOS-arm64.dmg.sha256) · [发行说明](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.4.1) · [8 条视频样片](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [更新记录](./CHANGELOG.md) · [反馈问题](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.4.1** · 暂停任务不再阻止升级。正在生成时，可选「暂停并升级」。重启后重做中断片段，保留队列顺序和原有暂停状态。

> **从旧版升级**　可在「关于 → 检查更新」一键升级。若旧版因暂停任务拦截升级，请等正在运行的任务、上传和模型安装结束，按 ⌘Q 退出，用上方 DMG 替换原应用。无需取消队列，模型、配置、任务和作品保留。

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

已在 M5 Max、128 GB 统一内存的 Mac 上测试。标准安装建议预留 120 GB，完整安装建议预留 180 GB，另留作品空间。安装包不含模型。

> 软件免费使用，赞助完全自愿。请下载 DMG。此仓库仅发布应用、教程、样片与配图，暂不公开应用源码。自动生成的仓库压缩包只含文档和图片。

![H3 Studio · 文生视频](./docs/images/generate.png)

**界面语言** — 首次安装时可以选择语言。进入工作台后，点击右上角的地球图标切换语言。窄屏上只显示图标。桌面默认跟随 macOS，局域网浏览器各自记住选择。切换时会保留提示词、昵称和作品标题。

## 8 条视频样片

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![星舰穿梭](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[星舰穿梭](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![机甲集结](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[机甲集结](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![健身房训练](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[健身房训练](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![舞室甩镜](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[舞室甩镜](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![舞室环绕](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[舞室环绕](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![舞室特写](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[舞室特写](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![晨雾白鹭](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[晨雾白鹭](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![雪地赤狐](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[雪地赤狐](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

《健身房训练》展示了 5 段分镜自动合并后的竖屏成片。想比较运镜效果，可以依次看《舞室甩镜》《舞室环绕》和《舞室特写》。

## 下载前先看配置

| 项目 | 建议与限制 |
| --- | --- |
| 平台 | Apple Silicon Mac，macOS 27 或更高版本。暂不支持 Intel Mac、Windows 或 Linux 主机 |
| 实测设备 | M5 Max、128 GB 统一内存、macOS 27.3。其他配置尚未充分验证 |
| 首次启动 | 约 387 MB 运行组件，可在线安装或从另一台 Mac 离线导入，支持续传和校验 |
| 标准安装 | 文生视频、分镜与合并。模型约 66.6 GB，建议预留 120 GB |
| 完整安装 | 另含人物参考和换脸功能。模型约 103.6 GB，建议预留 180 GB，并另留作品空间 |

安装包不含模型。可以把模型和作品存到外接 SSD，使用时请保持磁盘连接。模型和运行组件就绪后，可在本机离线生成。

## 第一次生成视频

1. 下载 [H3 Studio v1.4.1](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.4.1) 的 DMG，打开后把 **H3 Studio** 拖进「应用程序」。镜像内附《快速开始》和《H3 Studio 使用手册》。
2. 首次启动默认「国内镜像优先」，点「下载并安装」。Python 优先访问南京大学镜像，其他组件使用 GH-Proxy 公共加速服务，失败时自动切换。需要直接访问上游时可选「仅 GitHub 原站」。
3. 打开「模型管理」，选择「标准」和「优先本地 · 国内镜像优先」。展开「来源与目录」，选好目录后点击「开始安装」。应用会校验已有文件，只补齐缺失部分。TaoMate 优先使用魔搭，其他权重优先使用 HF Mirror。
4. 先试跑一条短片。点「生成测试视频」，或进入「文生视频」，选择 **768 × 448、3 秒**，输入下方提示词并提交。新建默认横屏为 1344 × 768，提示词写明 9:16 会选用 768 × 1344。手动选好的尺寸优先。
5. 在「任务列表」查看进度。完成后到「作品库」播放、下载、复制路径，或直接在访达中定位文件。

> 清晨湖面，一只白鹭展开双翅，贴着水面飞行。镜头平稳跟拍，伴随着自然鸟鸣和流水声。

<details>
<summary><strong>如何校验安装包？macOS 提示无法验证开发者怎么办？</strong></summary>

从同一版本下载 DMG 和对应的 [.sha256 校验文件](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.4.1/H3-Studio-1.4.1-macOS-arm64.dmg.sha256)，放到「下载」目录，在终端执行以下命令。

```bash
cd ~/Downloads
shasum -a 256 -c H3-Studio-1.4.1-macOS-arm64.dmg.sha256
```

文件名后显示 `OK` 表示校验一致。若校验失败，请停止安装并重新从本仓库下载。

本版使用临时签名，尚未经过 Apple 公证。首次打开可能遇到系统提示。确认下载来源和校验结果后，再按 [Apple 官方说明](https://support.apple.com/zh-cn/102445) 操作。如果系统提示存在恶意软件或文件已损坏，请停止安装。

</details>

## 风格与模型实验室

**常规风格**　在「模型管理 → 风格模型」按需安装 8 款 LoRA。文生视频和分镜创作默认使用原版。选择风格后自动设置推荐强度和触发词，可调整强度。整组分镜共用风格，重生成时保留。同一段文案可以固定种子和尺寸，分别试「原版」与「东方水墨」。仅主机安装风格，浏览器直接选用已就绪的风格。

**实验风格**　模型实验室默认关闭。仅桌面端可在「系统设置」开启，再到「模型管理 → 风格模型」按需安装 11 款实验模型。开启时，局域网访客也能选用已安装的实验风格。关闭后不能新选用，已装文件、任务和作品保留。选用实验模型前请查看各模型的说明和许可，部分模型适合成年用户。

**离线安装**　在「模型管理」展开「来源与目录」可更改安装位置。风格模型单独选择下载来源。离线导入时，把原始权重放在模型目录下，常规风格用 loras/batch-01/，实验风格用 loras/lab/。在风格卡片上核对文件名，选择纯离线来源后再点击安装。

## 如何在另一台 Mac 上离线安装

1. 在已经装好运行组件的 Mac 上打开 v1.4.1，选择屏幕顶部的 **H3 Studio → 导出离线组件…**。选一个空目录，导出文件夹约 387 MB，里面只有 Python、FFmpeg、ffprobe 和 Draw Things CLI 的原始文件。
2. 把安装包、导出的整个文件夹和模型目录分别复制到新 Mac。首次启动时点「离线安装…」，选择刚才导出的文件夹。四个文件都通过 SHA-256 校验才会安装。
3. 打开「模型管理」，选「纯离线 · 导入已有目录」，指向完整的模型目录，勾选已准备好的功能后开始安装。换脸还需要一并复制配套的 FaceFusion 组件及 wheels。请保留原始目录，模型在原位置读取。

在线安装会使用第三方镜像或公共加速服务，部分请求可能转到境外节点。下载中断可继续安装。校验失败的文件不会启用。网络受限时建议在另一台 Mac 准备好组件和模型后离线导入。

## 分镜创作

在「分镜创作」粘贴带时间轴的脚本。开头可以写共用场景和角色，后面按时间段描述动作。也可以按段落、行或句子拆分。

```text
清晨的湖边，一只白鹭，写实自然纪录片。

0–4秒｜晨雾
白鹭静立水边，晨雾缓缓散开。

4–8秒｜起飞
白鹭展开双翅，脚尖轻触水面，荡起层层涟漪。

8–12秒｜飞行
侧面跟拍，白鹭贴着水面飞行。
```

点击「拆解提示词」，检查作品名、顺序与时长。「分镜创作」支持 10 万字剧本。每章可从 0 秒开始计时，超过 15.08 秒的镜头会自动拆分。可新建、改名、排序、拆分或合并章节。所有分镜完成后，自动生成整片并保留编号原片。多章作品可在作品库跳转和下载各章。

## 长剧本分章示例

将章名单独写一行，下一行写时间和画面。拆解后可用「从此分章」调整分界。40 秒镜头会分成 3 段，建议逐段描述动作，画面衔接可能有变化。

```text
第一章｜出发
0–40秒｜列车沿河驶入山谷。
第二章｜抵达
0–5秒｜旅人在站台挥手。
```

不再限制为 24 镜，也没有固定总时长。单次提交上限为 32 MiB，共用提示词按镜头重复计算。超出时按章分批提交，每批独立成片。

在分镜编辑区可按章切换，每页显示 12 个分镜。需要一部完整视频时，请将所有章节放在同一项目中提交。

- **任务列表**按作品显示进度。展开可查看每个编号的状态、预览已完成的片段。失败或取消后可以只重试未完成的分镜。
- **作品库**每部作品显示一张卡。点击「完整视频」可按章节跳转，点「下载本章」单独保存，切换到分镜后可以逐段预览、下载单个 MP4 或导出当前各段的 ZIP。
- **调整单个镜头**时，选择分镜，点击「重新生成分镜」，修改提示词或随机种子。预览待确认版本，满意后点击「确认替换并合并」。原分镜和旧成片都可以从版本菜单中找回。
- **旧任务**保留编号和文件。能确认归属的历史批次自动分组。未合并的旧批次可以手动点「合并成片」。若旧片帧数不足，该段按实际可用帧数拼接。

<details>
<summary>查看分镜编辑界面</summary>

![分镜创作，五个编号分镜和自动合并时长预览](./docs/images/storyboard.png)

</details>

## 还有哪些功能

| 入口 | 可以做什么 |
| --- | --- |
| 文生视频 | MiniMax H3 8-bit S 配合 TaoMate 三步加速。自动估算时长，按 24 fps 取到模型支持的帧数，选 5 秒可能得到 5.17 秒 |
| 人物生视频 | 支持同一人的 1 至 9 张授权照片。默认 50 步，试动作可选 20 步。开启面部修正会另存结果 |
| 视频换脸 | 上传视频或从作品库选片。默认面部区域 512 × 512，轻度修复关闭。多人画面先指定参考帧和目标位置 |
| 任务列表 | 单条任务和分镜组用相同布局显示。按状态筛选，展开分镜组查看进度。暂停、恢复、调整顺序和取消由桌面端操作 |
| 作品库 | 预览、下载、导出分镜 ZIP。桌面端还可收藏、归档、重命名、在访达中定位和共享 |

## 如何暂停和插队

例如，一组分镜还没跑完，想先试一个短镜头。

1. 在桌面端打开「任务列表」，对长片点「暂停整组」，选择「完成当前任务后暂停」。想立即停止当前片段，可选「立即暂停」。恢复时会重做当前片段，已完成的分镜保留。
2. 找到短镜头，点击「⋯ → 优先执行」。如果短镜头已单独暂停，选「优先恢复」。也可以拖动任务编号或分镜组标题排序。每次只运行一项，调整顺序不会改变成片的分镜顺序。
3. 短镜头完成后，点击「恢复整组」。暂停和排序在重启后保留。

「全部暂停」也会让新提交的任务等待。「全部恢复」保留对单项和单组设置的暂停。**全部取消不可撤销**，包括已暂停的任务。已生成的视频会保留，未使用的上传素材会清理。

## 手机和其他电脑如何提交任务

1. 在 Mac 应用打开「系统设置 → 共享设置」。局域网共享和用户隔离默认都关闭，手动修改后会记住选择。
2. 按下表设置「用户隔离」，再开启「局域网共享」。点击「复制地址」，在同网段设备的浏览器打开。切换 Wi-Fi 后，点地址旁的刷新图标重新检测，再复制新地址。
3. 浏览器可以提交任务、查看进度、预览和下载可见作品。主机负责生成。关闭共享会断开访客，已提交的任务继续运行。

| 共享开启时 | 能看到的内容 | 管理权限 |
| --- | --- | --- |
| 桌面应用 | 全部任务和作品 | 可管理 |
| 浏览器，开启隔离 | 该浏览器身份提交的任务、提示词和作品 | 无 |
| 浏览器，关闭隔离 | 所有人的历史任务、提示词和作品，包括原来仅本机可见的内容 | 无 |

> **只在可信网络开启共享。** 访客无需登录。希望每人只看到自己的内容时，请先开启用户隔离。身份由 Cookie 区分，换浏览器或清除 Cookie 后会被识别为新访客。昵称不用于认证。不要将共享地址映射到公网。

## 数据、更新与使用范围

在「关于 → 检查更新」点「一键升级」。优先从 Gitee 下载，失败后切换至 GitHub。从 v1.4.1 起，已暂停的任务无需清空。生成中可选「暂停并升级」，重启后重做中断片段，原有暂停和顺序保留。上传、安装或校验模型时请稍候。

- 默认作品位于 `~/Movies/H3 Studio/作品`。在「系统设置 → 存储空间」点「打开」可定位目录。「更改」作品目录后须保存并重启，任务记录跟随目录切换，原文件留在原处。清理预览缓存会保留成片。关闭窗口后服务继续运行，按 ⌘Q 完全退出。
- 升级前请保留模型和作品目录。归档会保留文件，删除任务会同时删除对应的本地输出。
- H3 Studio 免费发布。模型、权重和第三方组件各有许可，部分仅限非商业研究。使用前请阅读随包说明和 [MiniMax H3 社区许可](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE)，其适用地域不包括美国、欧盟、英国和韩国。请仅使用有权处理的素材。

## 联系与支持

如果安装失败或有功能建议，欢迎[提交 Issue](https://github.com/daiwei02-wayne/H3-Studio/issues/new)。请附上芯片、统一内存、macOS 和应用版本，以及复现步骤。公开反馈前请遮挡个人路径、共享地址、人物照片等隐私信息。

开发者联系方式和自愿赞助入口位于本机的「关于」。赞助不影响功能或排队顺序。
