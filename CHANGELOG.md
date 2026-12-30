# H3 Studio · Release history / 更新记录

## [v2.1.1 · macOS · Model setup and updates / 按功能安装模型与独立更新](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.1.1)

- Use video analysis with Qwen3.8-27B MLX or face swap with FaceFusion without downloading the MiniMax H3 video model. Character videos still require MiniMax H3 and Ref2VA.
- The shared homepage opens an available feature, or About if all enabled features need models. Jobs wait for missing models. You can prepare missing components without leaving an open draft.
- Mac checks signed Apple Silicon updates on both release sites independently of Windows. Earlier Mac versions can still use Check for Updates.

- 只用视频拆解时可单独准备 Qwen3.8-27B MLX，视频换脸可单独安装 FaceFusion。这两项功能无需先下载 MiniMax H3。人物生视频仍需 MiniMax H3 和 Ref2VA。
- 共享首页自动打开已开放且可用的页面。若所有开放功能都缺少模型，访客会看到「关于」。排队任务缺少模型时会等待，编辑过程中可以保留草稿并准备所需组件。
- Mac 分别检查两站的 Apple Silicon 签名更新，独立于 Windows 版本。旧版 Mac 仍可从「关于」检查更新。

## [v2.1.0 · Shot analysis, model management and shared scripts / 视频拆解、模型管理与脚本共享](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.1.0)

- Turn an MP4 or MOV into an editable shot list on your Mac. Review prompts against keyframes, split or merge shots, export Markdown, or send a copy to Scripts, Storyboard or Series.
- Deep analysis samples fast action more closely and checks camera motion and props across shots. Review the estimates against the original. Analysis shares the generation queue and releases the vision model when the job ends.
- Install commonly used models together or prepare just what you need without leaving a draft. Import existing folders in place. Removing a reference keeps the original files.
- With isolation off, guests can read all scripts and only edit or delete their own. The Mac can manage all shared scripts. With isolation on, each user only sees their own. Disabling Scripts also blocks guest imports and saves.

- 新增本地视频拆解。导入 MP4 或 MOV，对照关键帧编辑提示词、切分或合并镜头，导出 Markdown，也可以存入脚本库或送到分镜、剧集创作。
- 深度模式对快速动作加密采样，复核运镜和跨镜头道具。分析结果请对照原片确认。拆解与生成共用任务队列，任务结束后释放视觉模型。
- 可一键安装常用模型，或在创作时按需准备，保留草稿。已有模型直接导入目录，移除引用会保留原文件。
- 未隔离时，访客可查看全部脚本，只能修改或删除自己的原稿，Mac 端可管理全部共享脚本。隔离后各自只能看到自己的脚本。关闭脚本库入口会同步禁止访客导入和存入。

## [v2.0.0 · Series, assets and scripts / 剧集创作、素材库与脚本库](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.0.0)

- Plan a series, bind characters and scenes to shots, test a single shot and transfer the project to another Mac.
- Save originals in Scripts. Each editor works on a copy. Text to video now separates clearing a prompt from resetting settings and includes examples with generation parameters.
- Choose guest features on the Mac. With user isolation enabled, the host and each visitor see only their own jobs, videos, projects, assets and scripts. Check isolation before sharing an existing library.

- 新增剧集创作和素材库，支持分镜绑定角色与场景、单镜试镜、项目导入与导出。
- 脚本库集中管理原稿，创作页导入独立副本。文生视频可一键套用示例参数，清空描述与重置设置互不影响。
- Mac 可配置访客入口并拦截对应提交。开启用户隔离后，主机与访客各自只能看到自己的任务、作品、项目、素材和脚本。已有共享用户请先检查隔离设置。

## [v1.4.1 · Update with paused jobs / 保留暂停状态升级](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.4.1)

- Keep paused jobs in the queue during an update. Global, group and individual pauses are preserved independently.
- During generation, choose **Pause and update**. Only the confirmed job is interrupted, after the installer passes verification. The interrupted clip restarts after launch, with completed shots and queue order preserved.
- Uploads, model installation and verification now have separate status messages. Wait for the indicated operation to finish, then retry.

- 修复已暂停任务阻止一键升级的问题。全部暂停、分镜组暂停和单个任务暂停会分别保留。
- 正在生成时可选「暂停并升级」。安装包校验通过后才暂停指定任务，重启后按原顺序继续，仅重做中断片段。
- 文件上传、模型安装与校验等操作会显示具体提示。请等待相应操作完成后重试。

## [v1.4.0 · Long scripts and Model Lab / 长剧本分镜与模型实验室](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.4.0)

- Storyboard accepts scripts up to 100,000 characters. Organize chapters, restart timing in each chapter and split long shots automatically. The 24-shot cap is gone. Save the full cut, individual chapters or numbered clips.
- Enable Model Lab in desktop Settings to install any of 11 experimental styles. It starts off. While enabled, LAN guests can select installed styles. Turning it off keeps your files, jobs and videos.
- Single jobs and storyboard groups now share one layout. Models groups download sources and folder settings together. The in-app help, eight language guides and both PDFs have been updated.

- 分镜创作支持 10 万字剧本，取消 24 镜上限。每章可独立计时，长镜头自动拆分。完成后自动合并整片，支持按章下载，保留编号原片。
- 模型实验室默认关闭。仅本机可在「系统设置」开启并按需安装 11 款实验风格。开启后局域网访客也可选用已安装的风格。关闭后文件、任务和作品保留。
- 单条任务与分镜组统一展示。模型管理将安装设置收进「来源与目录」。同步更新八种语言的首页与使用教程、应用内帮助及两份 PDF。

## [v1.3.0 · Queue controls and LAN sharing / 队列调度与局域网共享](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.3.0)

- Drag to reorder jobs on the Mac or choose a priority from ⋯. Pause, resume or cancel one job, a storyboard group or the whole queue. An immediate pause restarts only the current clip on resume. Finished shots stay available.
- Settings now groups sharing, runtime checks and storage. LAN sharing and user isolation both default to off. **Sharing without isolation exposes all past jobs, prompts and videos to guests.** Enable user isolation first to limit each browser to its own submissions. Management stays in the desktop app.
- New videos default to 1344 × 768, or 768 × 1344 for a 9:16 prompt. Photo to Video starts at 50 steps and face swaps use a 512 × 512 face region. Storyboard merges retain more detail. This release also fixes the environment checks for face swaps and face correction.

- 在 Mac 的「任务列表」拖动排序，或从「⋯」选择优先执行。单个任务、分镜组和整个队列都能暂停、恢复或取消。立即暂停后，恢复时只重做当前片段，已完成的分镜保留。
- 「系统设置」集中显示共享地址、运行环境和存储用量。局域网共享和用户隔离默认关闭。仅开启共享时，访客可查看全部历史任务、提示词和作品。需要限制可见范围，请先开启「用户隔离」。管理操作仅限桌面端。
- 新建视频默认 1344 × 768，写明 9:16 时用 768 × 1344。人物生视频默认 50 步，换脸默认处理 512 × 512 的面部区域。改进分镜合并画质，修复换脸和面部修正的环境检查。

## [v1.2.0 · Video styles / 视频风格](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0)

- Text to video and Storyboard default to Original with the same three-step TaoMate setup. Choose a style to apply its recommended strength and trigger words where needed. Adjust the slider or click the recommended value to reset it.
- On the host Mac, open Models → Style models to install any of eight LoRAs on demand. Choose from cinematic, realism, cinematic fantasy, 2D anime, 3D animation, ink wash, human motion and motion repair. Downloads support resume, checksums and offline import. LAN clients can use installed styles.
- All shots in a storyboard share one style and strength. Regenerating a shot keeps these settings. Original prompts, existing jobs and videos stay available.

- 文生视频和分镜创作默认使用「原版」，继续使用 TaoMate 三步加速。选择风格后会套用推荐强度，按需补充触发词。可拖动滑块调整强度，点击推荐值即可恢复。
- 主机在「模型管理 → 风格模型」按需安装电影感、真人写实、奇幻电影、二维动漫、3D 动画、东方水墨、人物运动或动作修复。支持续传、校验及离线导入。局域网用户可直接使用主机已安装的风格。
- 整组分镜共用一种风格和强度，重生成时沿用原设置。原始提示词保留，已有任务和作品可继续使用。

## [v1.1.0 · Storyboard / 分镜创作](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.1.0)

- Queue and Library group shots by project. A multi-shot project merges automatically when all shots succeed. Download the full video, an individual shot or a ZIP of the numbered originals.
- Preview regenerated shots before approving a replacement. Previous takes and full videos remain available. Retry unfinished shots and merge older batches manually.
- 「分镜创作」默认按顺序生成并自动合并，保留编号原片。任务列表与作品库按作品分组，支持章节跳转、单段下载和分镜 ZIP。
- 重生成后先预览，手动确认替换才会再次合并。保留原分镜和旧版成片。支持重试未完成的分镜，以及手动合并旧批次。

## [v1.0.7 · In-app updates / 应用内更新](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.0.7)

- Install v1.0.7 manually once if you use an earlier public release. For future updates, choose **About H3 Studio → Check for updates** on the Mac.
- The app tries Gitee first and falls back to GitHub. It verifies the signature and SHA-256, waits for an idle queue, and backs up the app, preferences and job database before restarting. Models and videos remain in their folders.
- 从旧版升级请先手动安装一次 v1.0.7。之后在 Mac 上打开 **关于 H3 Studio → 检查更新**，有新版时点 **一键升级**。局域网访客无法发起升级。
- 优先从 Gitee 下载，失败时切换到 GitHub。校验签名和 SHA-256 后，应用会确认队列、上传和模型安装均已空闲，备份旧版、配置和任务数据库，再重启。模型和作品保留在原目录。
- 若新版启动失败，应用会尝试恢复旧版。切换设置页语言时也减少了重复的磁盘扫描。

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
