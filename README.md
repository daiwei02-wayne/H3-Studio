# H3 Studio

**English** · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

<!-- windows-start -->
**[Windows x64 · 0.1.1 · EXE](https://github.com/daiwei02-wayne/H3-Studio/releases/download/windows-v0.1.1/H3-Studio-0.1.1-Windows-x64.exe)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/windows-v0.1.1/H3-Studio-0.1.1-Windows-x64.exe.sha256) · [Windows 0.1.1](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/windows-v0.1.1)

Online installer · In Model Management, download the components before generating offline.
<!-- windows-end -->

**Create videos locally on your Mac.** Write a prompt or split a script into shots. Preview the full cut, download numbered clips or regenerate just one shot. Once the runtime and models are installed, generation works offline with no token fees.

**[Download for Mac · v2.1.1](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.1.1/H3-Studio-2.1.1-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.1.1/H3-Studio-2.1.1-macOS-arm64.dmg.sha256) · [Release notes](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.1.1) · [8 sample videos](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Changelog](./CHANGELOG.md) · [Feedback](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v2.1.1** · Install video analysis or face swap independently. Mac updates now use a dedicated signed channel.

> **Upgrading from an older version**　Open About → Check for updates. If paused jobs block the update, wait for active jobs, uploads and installs to finish. Quit with ⌘Q and replace the app with the copy in the DMG above. Keep your models, settings, jobs and videos.

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

Tested on an M5 Max with 128 GB of unified memory. Allow 120 GB for the base setup or 180 GB for the common models, plus space for your work. Models are separate downloads.

> Free to use. This repository distributes the app, guides and examples. Application source code is private. Download the DMG. The generated source archives contain only documentation and images.

![H3 Studio · Text to video](./docs/images/generate.en.png)

**Language** — Choose a language during setup or click the globe in the upper right of the workspace. On phones, only the globe appears. The app follows macOS by default. Each LAN browser remembers its own choice. Switching keeps your prompts, nicknames and video titles intact.

## 8 sample videos

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![Starship](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[Starship](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![Mecha](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[Mecha](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![Gym workout](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[Gym workout](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![Whip pan](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[Whip pan](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![Orbit](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[Orbit](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![Push-in](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[Push-in](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![Egret](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[Egret](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![Red fox](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[Red fox](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-2.1.1-macOS-arm64.dmg.sha256
```

Save both downloads in the same folder. Expect an OK result before opening the DMG. The app is ad hoc signed and has not been notarized by Apple. Review [Apple’s instructions](https://support.apple.com/en-us/102445) if macOS cannot verify the developer. Stop if the file is damaged or reported as malicious.

## Set up the runtime

Drag the app to Applications. Download and install the runtime (about 387 MB). Chinese uses mirrors in China by default. Other languages use GitHub directly.

For offline setup, choose H3 Studio → Export offline components… on a Mac with a working installation. Copy the folder to your other Mac, choose “Install offline…” and select that folder. The app verifies all four SHA-256 hashes. Copy the models separately.

## Install or import models

Text-to-video and storyboard rendering require MiniMax H3 (about 66.6 GB). Character videos also require Ref2VA. Face swap and video analysis can be installed independently.

Select Install standard models to get video, reference, face swap and video analysis models together. You can also download or import each model separately. Install style LoRAs as needed.

Use Import local to select a folder. Verified files stay in place. Remove unlinks them. Only files downloaded by this app can be deleted.

## Styles and Model Lab

Install any of the 8 optional LoRAs under Models → Style models. Text to video and Storyboard default to Original. Selecting a style applies its suggested strength and trigger words. Adjust strength as needed. All shots share the style and keep it on regeneration.

Model Lab is off by default. Only the desktop app can enable it in Settings and install any of the 11 experimental models under Models → Style models. While enabled, LAN guests can select installed styles too. Turning it off blocks new uses and keeps files, jobs and videos. Review each model’s description and license before use. Some models are intended for adults.

Models share a download folder and source. Chinese prefers mirrors in China. Other languages prefer original servers. Changing folders leaves existing files in place.

## Generate your first video

In Text to video, pick “Fox in snow” and submit. New videos use 1344 × 768, or 768 × 1344 for a 9:16 prompt. Manual selection takes priority. To check the installation, generate a test video in Models.

Describe your subject, the scene, movement, camera and sound. For example, an egret skims a lake at dawn. The camera follows smoothly as birds sing and water ripples in the distance.

Auto estimates the duration. At 24 fps, a 5-second selection can produce 5.17 s after rounding to a supported frame count. The maximum is about 15.08 s per shot.

Clear removes only the description. Reset keeps it, restores the Fine preset (50 steps), Original style and other defaults, and uses the description to estimate duration and select the aspect ratio.

## Shot analysis

Download or import Qwen3.8-27B MLX in Models. Choose either 4 bit (16.1 GB) or 8 bit (29.5 GB). First-time setup of the analysis runtime requires internet access.

Choose an MP4 or MOV up to 2 GB from disk or the library, select a depth and queue it. Quick mode gives a preview. Deep mode reviews action and camera motion.

Open the result from the queue and check prompts against keyframes. Split, merge or reanalyze shots, then export Markdown, save to Scripts or import into an editor. Deleting the job removes its input copy and keyframes.

## Scripts

Open Workspace → Scripts to create a script or import a UTF-8 TXT or Markdown file. Filter by type or search titles and text. Each script can contain up to 100,000 characters. Click Save script when finished.

Text and portrait videos accept up to 6,000 characters. Storyboards and series can import longer scripts. A series import starts a new project draft. Only Scripts can change or delete originals. Imported copies stay independent. The first row of text-to-video examples also sets resolution, duration and steps.

With isolation off, guests can read everyone's scripts and edit or delete their own. The Mac can manage all scripts without changing who owns them. With isolation on, everyone can only see and manage their own scripts.

Turning off the script library also blocks guests from importing or saving scripts there.

## Series and asset binding

In Assets, create a character named Lead and add a clear solo portrait. Start a project in Series and enter these three lines.

```text
【镜头1】3秒
人物 = @Lead
Lead turns by the window.
```

Parse the script, check the bindings and test one shot before submitting the full sequence. Export the project to take the script, linked assets and existing clips to another Mac.

## Storyboard

Storyboard accepts scripts up to 100,000 characters. Each chapter can start at zero. Shots over 15.08 seconds split automatically. Add, rename, reorder, split or merge chapters. Once all shots finish, the full video is assembled and the numbered originals are kept. In the library you can jump to or download each chapter.

0–4s | Morning Mist: A white egret stands still by the water as the morning fog clears.<br>4–8s | Takeoff: The egret spreads its wings, creating ripples on the water surface.

Switch between the full video and shots in the library. Download an MP4 or a ZIP of the shots. After regenerating, preview the take and choose “Use this version and merge”. Older versions stay available. Retry failed shots or merge older batches manually.

![H3 Studio · Storyboard](./docs/images/storyboard.en.png)

## Chapters for long scripts

Put each chapter heading on its own line, followed by timing and action. After splitting, use Start chapter here to adjust a boundary. A 40-second shot becomes three clips. Refine the action in each clip as cuts may be visible.

```text
Chapter 1 – Departure
0–40s | A train follows a river into a valley.
Chapter 2 – Arrival
0–5s | A traveler waves from the platform.
```

There is no longer a 24-shot cap or a fixed total duration. Each submission can hold 32 MiB of data, counting shared prompts once per shot. If needed, submit chapters separately. Each batch produces its own video.

## Character Reference and Video Face Swap

Use authorized material only. Add 1–9 photos of one person. Face correction runs by default when available and keeps the original. Turn it off in Advanced settings.

Upload a video or select one from the library. Face swaps use a 512 × 512 region with enhancement off by default. For multiple people, choose a reference frame and face position. Small faces, obstructions and quick turns can affect results.

## Queue and Library

Single jobs and storyboard groups now share the same layout. The Mac runs one job at a time. To run a quick test ahead of a long storyboard, select **Pause group** and let the current shot finish. Choose **⋯ → Run next** on the test job. When the test is done, resume the group. You can also drag a job number or group title to change the order. Shot numbering and the final cut stay in script order.

An immediate pause means the current clip starts over on resume. Finished shots stay available. Pauses and queue order survive restarts. **Resume all** leaves individually paused jobs and groups on hold. **Cancel all** includes paused jobs and cannot be undone. Finished videos are kept.

Use Library to search, preview and download available videos. On the Mac, you can also rename, favorite, archive, restore or reveal files in Finder. Archiving keeps the files. Deleting a job removes its record and the associated output after confirmation.

## LAN sharing

1. On the Mac, open **Settings → Sharing**. To keep submissions separate, enable **User isolation** before turning on **LAN sharing**.
2. Click **Copy Address** and open the address on a phone or computer on the same subnet. After changing networks, use the refresh icon beside the address and copy the new link.
3. Guests can submit jobs, check progress and download videos they can see. Only the desktop app can manage the queue, settings and library. Turning off sharing disconnects guests while queued jobs continue.

Select guest pages and submissions under Guest features. New regular pages are enabled by default. Only the host can manage the system. Guests can always open About. Only the Mac app can check for and install updates.

> **User isolation** · When on, the host and each guest see only their own jobs, videos, series, assets and scripts. Turn off to share them. Sharing and isolation are off by default. Clearing cookies or switching browsers creates a new identity.

Use a trusted local network. Visitors do not need an account. Keep the port off the public internet. If a device cannot connect, check local network permissions and the router’s guest isolation settings.

## Troubleshooting and Fixes

If model download is interrupted, return to Models to resume, the app will automatically switch sources. If verification fails, check space, network, and the selected directory. Component installation supports offline import from a directory containing python.tar.gz, ffmpeg, ffprobe, and draw-things-cli.

Use Import local to select a folder. Verified files stay in place. Remove unlinks them. Only files downloaded by this app can be deleted.

## Migrate, Upgrade, and Uninstall

Choose About → Check for updates → Update now. Downloads try Gitee first, then GitHub. Starting with v1.4.1, paused jobs can stay in the queue. Choose Pause and update during generation to restart the interrupted clip after updating. Queue order and existing pauses are preserved. Wait for uploads or model installation and verification to finish.

In **Settings → Storage**, click **Open** to locate models or videos. Use **Change** next to the output folder, save and restart to switch folders. Each folder has its own history. Existing files stay where they are. Clearing the preview cache keeps the videos. To move models, copy the entire folder, select its new location and verify the files.

Back up projects, models, and the user resource library (Application Support/H3 Studio). Uninstalling the app retains the above data. "Remove local component configuration" only clears runtime components and conversion cache. Before full cleanup, verify directory contents in Finder and ensure backups are made.

## Component Licenses and Applicable Regions

The MiniMax H3 Community Agreement excludes regions such as the United States, European Union, United Kingdom, and South Korea. Read the full agreement and Acceptable Use Policy before use or providing services to others. TaoMate conversion instructions and NOTICE are included with the package.

FaceFusion and various weights have different licenses. HyperSwap uses ResearchRAIL, some InsightFace weights are limited to non-commercial research. Free use still requires compliance with specific usage restrictions. This build is ad hoc signed and has not been notarized by Apple.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Feedback](https://github.com/daiwei02-wayne/H3-Studio/issues)

To report an issue, include your Mac chip, memory, macOS version, app version and steps to reproduce it. Remove personal file paths and network addresses from screenshots. You can also find developer contact details and optional sponsorship in About.
