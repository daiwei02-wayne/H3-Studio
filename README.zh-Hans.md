# H3 Studio

[English](./README.md) · **简体中文** · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**在 Mac 上本地生成视频。写提示词、拆分镜头、按顺序生成，再到作品库预览和导出。运行组件和模型装好后可离线生成，无需支付 Token 费用。**

**[下载 macOS 安装包 · v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256) · [发行说明](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) · [8 条视频样片](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [更新记录](./CHANGELOG.md) · [反馈问题](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.2.0** · 在「模型管理 → 风格模型」按需安装 8 款 LoRA。文生视频和分镜创作默认使用原版。选择风格后自动设置推荐强度和触发词，可调整强度。整组分镜共用风格，重生成时保留。

> 从公开版 v1.0.6 或更早版本升级，请先等队列完成，按 ⌘Q 退出，手动替换应用。自 v1.0.7 起，在桌面端选择「关于 H3 Studio → 检查更新」，有新版时点「一键升级」。优先从 Gitee 下载，失败时切换至 GitHub。重启后保留模型、配置和作品。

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
| 实测设备 | M5 Max、128 GB 统一内存、macOS 27.2.1。其他配置尚未充分验证 |
| 首次启动 | 约 387 MB 运行组件，可在线安装或从另一台 Mac 离线导入，支持续传和校验 |
| 标准安装 | 文生视频、分镜与合并。模型约 66.6 GB，建议预留 120 GB |
| 完整安装 | 另含人物参考和换脸功能。模型约 103.6 GB，建议预留 180 GB，并另留作品空间 |

安装包不含模型。可以把模型和作品存到外接 SSD，使用时请保持磁盘连接。模型和运行组件就绪后，可在本机离线生成。

## 第一次生成视频

1. 下载 [H3 Studio v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) 的 DMG，打开后把 **H3 Studio** 拖进「应用程序」。镜像内附《快速开始》和《H3 Studio 使用手册》。
2. 首次启动默认「国内镜像优先」，点「下载并安装」。Python 优先访问南京大学镜像，其他组件使用 GH-Proxy 公共加速服务，失败时自动切换。需要直接访问上游时可选「仅 GitHub 原站」。
3. 打开「模型管理」，选择「标准」和「优先本地 · 国内镜像优先」。选好目录后点击「开始安装」。应用会校验已有文件，只补齐缺失部分。TaoMate 优先使用魔搭，其他权重优先使用 HF Mirror。
4. 安装完成后，点击「生成测试视频」，或进入「文生视频」选择 **768 × 448、3 秒**，输入下面的提示词并提交。
5. 在「任务列表」查看进度。完成后到「作品库」播放、下载、复制路径，或直接在访达中定位文件。

> 清晨湖面，一只白鹭展开双翅，贴着水面飞行。镜头平稳跟拍，伴随着自然鸟鸣和流水声。

<details>
<summary><strong>如何校验安装包？macOS 提示无法验证开发者怎么办？</strong></summary>

从同一版本下载 DMG 和对应的 [.sha256 校验文件](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256)，放到「下载」目录，在终端执行以下命令。

```bash
cd ~/Downloads
shasum -a 256 -c H3-Studio-1.2.0-macOS-arm64.dmg.sha256
```

文件名后显示 `OK` 表示校验一致。若校验失败，请停止安装并重新从本仓库下载。

本版使用临时签名，尚未经过 Apple 公证。首次打开可能遇到系统提示。确认下载来源和校验结果后，再按 [Apple 官方说明](https://support.apple.com/zh-cn/102445) 操作。如果系统提示存在恶意软件或文件已损坏，请停止安装。

</details>

## 如何在另一台 Mac 上离线安装

1. 在已经装好运行组件的 Mac 上打开 v1.2.0，选择屏幕顶部的 **H3 Studio → 导出离线组件…**。选一个空目录，导出文件夹约 387 MB，里面只有 Python、FFmpeg、ffprobe 和 Draw Things CLI 的原始文件。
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

点击「拆解提示词」，检查作品名、各段提示词、时长和顺序，最多 24 段。多段全部生成成功后，系统按目标时长裁切并自动合并，另存完整视频。每段原片都保留，角色、光线和声音在切镜处可能变化。

- **任务列表**按作品显示进度。展开可查看每个编号的状态、预览已完成的片段。失败或取消后可以只重试未完成的分镜。
- **作品库**每部作品显示一张卡。点击「完整视频」可按章节跳转，切换到分镜后可以逐段预览、下载单个 MP4 或导出当前各段的 ZIP。
- **调整单个镜头**时，选择分镜，点击「重新生成分镜」，修改提示词或随机种子。预览待确认版本，满意后点击「确认替换并合并」。原分镜和旧成片都可以从版本菜单中找回。
- **旧任务**保留编号和文件。能确认归属的历史批次自动分组。未合并的旧批次可以手动点「合并成片」。若旧片帧数不足，该段按实际可用帧数拼接。

<details>
<summary>查看分镜编辑界面</summary>

![分镜创作，五个编号分镜和自动合并时长预览](./docs/images/storyboard.png)

</details>

## 还有哪些功能

| 入口 | 可以做什么 |
| --- | --- |
| 文生视频 | MiniMax H3 8-bit S 配合 TaoMate 三步加速，支持横屏、竖屏和方形画面。自动估算时长，也能手选秒数，实际时长按可用帧数取整 |
| 人物生视频 | 添加同一人物的参考照片和文字说明，生成新镜头。需安装人物参考组件 |
| 视频换脸 | 使用已获授权的参考照片，处理上传的视频或作品库中的成片。需安装换脸组件 |
| 任务列表 | 按提交顺序执行，一次只运行一个任务。可查看进度、取消任务、筛选自己的提交 |
| 作品库 | 预览、下载、收藏、重命名和归档。主机可以在访达中打开、拷贝和共享作品 |

## 手机和其他电脑如何提交任务

在主机右上角点击「局域网共享」，开启后复制地址。同一局域网的设备用浏览器打开这个地址即可提交任务、查看共享队列并下载成片。推理由主机运行，访客不需要安装模型。

> [!WARNING]
> 默认仅本机访问。开启共享后，同一网段的成员无需登录即可看到共享的昵称、提示词和成片。请只在可信网络中开启，不要映射到公网。关闭共享会断开访客，已提交的任务仍会继续执行。

## 数据、更新与使用范围

- 默认作品位于 `~/Movies/H3 Studio/作品`。在「系统设置」查看实际路径。关闭窗口后服务继续运行，按 ⌘Q 完全退出。
- 升级前请保留模型和作品目录。归档会保留文件，删除任务会同时删除对应的本地输出。
- H3 Studio 免费发布。模型、权重和第三方组件各有许可，部分仅限非商业研究。使用前请阅读随包说明和 [MiniMax H3 社区许可](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE)，其适用地域不包括美国、欧盟、英国和韩国。请仅使用有权处理的素材。

## 联系与支持

如果安装失败或有功能建议，欢迎[提交 Issue](https://github.com/daiwei02-wayne/H3-Studio/issues/new)。请附上芯片、统一内存、macOS 和应用版本，以及复现步骤。公开反馈前请遮挡个人路径、共享地址、人物照片等隐私信息。

开发者联系方式和自愿赞助入口位于本机的「关于 H3 Studio」。赞助不影响功能或排队顺序。
