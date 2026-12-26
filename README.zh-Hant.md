# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · **繁體中文** · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**在 Mac 上製作影片。輸入提示詞或將腳本拆解成分鏡，再預覽、合併與下載。安裝完成後即可離線生成，無需支付 Token 費用。**

**[下載 macOS 安裝檔 · v2.0.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg.sha256) · [版本說明](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.0.0) · [8 部範例影片](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [更新記錄](./CHANGELOG.md) · [問題回報](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v2.0.0** · 從腳本庫選稿，為劇集綁定角色和場景，先試一個鏡頭再產生整集。Mac 可分別設定訪客功能和使用者隔離。

> 舊版若因暫停的任務無法升級，請等執行、上傳及安裝結束，按 ⌘Q 結束，再用新版 DMG 替換應用程式。無需取消任務或刪除資料。

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

已在 M5 Max、128 GB 統一記憶體的 Mac 上測試。標準安裝建議預留 120 GB，完整安裝預留 180 GB，另留影片空間。DMG 不含模型。

> 軟體免費使用。此處提供安裝檔、教學與範例，應用程式原始碼暫不公開。請下載 DMG。

![H3 Studio · 文字生成影片](./docs/images/generate.png)

**介面語言** — 初次安裝時可選擇語言。進入工作台後，點選右上角的地球圖示即可切換語言。窄螢幕上只顯示圖示。桌面版預設跟隨 macOS，各區域網路瀏覽器會分別記住選擇。切換時會保留提示詞、暱稱與作品標題。

## 8 部範例影片

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![星艦穿梭](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[星艦穿梭](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![機甲集結](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[機甲集結](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![健身訓練](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[健身訓練](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![甩鏡](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[甩鏡](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![環繞](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[環繞](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![特寫](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[特寫](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![白鷺](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[白鷺](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![赤狐](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[赤狐](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-2.0.0-macOS-arm64.dmg.sha256
```

## 準備執行元件

把應用程式拖進「應用程式」。首次啟動選「國內鏡像優先」並點擊「下載並安裝」，約 387 MB。連線失敗或持續過慢會換源，暫停後可續傳。也可僅用 GitHub 原站。

離線安裝時，在裝好的 Mac 上點「H3 Studio → 匯出離線元件…」。複製匯出資料夾到新 Mac，在首次啟動頁點「離線安裝…」選中它。應用程式核對四個檔案的 SHA-256。模型需另備。

## 安裝與離線匯入

在「模型管理」選擇標準、完整或自訂。標準模型約 66.6 GB，建議預留 120 GB。完整安裝建議預留 180 GB。

預設先校驗本機資源，再用鏡像補齊。TaoMate 優先從魔搭下載。斷網時選「純離線 · 匯入已有目錄」，指向完整模型目錄。換臉還需保留配套的 source.zip 和 wheels。請保留原始檔案。

## 風格與模型實驗室

在「模型管理 → 風格模型」按需安裝 8 款 LoRA。文生影片和分鏡創作預設使用原版。選擇風格後自動設定推薦強度和觸發詞，可調整強度。整組分鏡共用風格，重新生成時保留。

模型實驗室預設關閉。僅桌面版可在「系統設定」開啟，再到「模型管理 → 風格模型」按需安裝 11 款實驗模型。開啟後，區域網路訪客也能選用已安裝的實驗風格。關閉後無法新選用，已安裝的檔案、任務和作品均保留。

在「模型管理」展開「來源與目錄」可變更安裝位置。風格模型可另選下載來源。離線匯入時，將原始權重放在模型目錄下，一般風格用 loras/batch-01/，實驗風格用 loras/lab/。

## 生成第一條影片

在「文字生成影片」選擇「雪地赤狐」，點選送出。預設為 1344 × 768，指定 9:16 時使用 768 × 1344，手動選擇優先。若只想驗證環境，請在模型管理產生測試影片。

提示詞可以按主體、場景、動作、鏡頭、聲音的順序寫。例如，清晨湖面，一隻白鷺貼著水面飛過。相機平穩跟拍，遠處有輕微鳥鳴和流水聲。

自動時長是估算。固定時長按 24 fps 換算到模型允許的幀數，5 秒可能得到 5.17 秒。單段最長約 15.08 秒。

「清空」只清除畫面描述。「重設」保留描述，恢復 50 步精細、原版風格和其他預設值，依描述估算時長並選擇畫幅。

## 腳本庫

開啟「工作區 → 腳本庫」，新增腳本或匯入 UTF-8 編碼的 TXT、Markdown 檔案。可依類型篩選，搜尋名稱與內文。每篇最多 10 萬字，編輯完成後按「儲存腳本」。

文生影片與人物生影片最多匯入 6000 字。分鏡與劇集可匯入長腳本，劇集會新增專案草稿。只有腳本庫可修改或刪除原稿，已匯入的副本獨立保留。文生影片首排範例還會填入解析度、時長與步數。

## 劇集創作與素材綁定

在「素材庫」新增名為「主角」的角色，上傳清晰的單人參考照。在「劇集創作」新增專案，輸入以下三行。

```text
【镜头1】3秒
人物 = @主角
主角在窗邊回頭。
```

點「解析劇本」，核對素材綁定，用「試鏡」先產生一個鏡頭。確認後再提交整組。匯出專案可保留劇本、綁定素材和已有影片，在另一台 Mac 上匯入繼續創作。

## 分鏡創作

「分鏡創作」支援 10 萬字劇本。每章可從 0 秒開始，超過 15.08 秒的鏡頭會自動拆分。可新增、改名、排序、拆分或合併章節。完成後自動合併整片並保留編號原片。多章作品可在作品庫跳轉及下載各章。

0–4秒｜晨霧   白鷺靜立水邊，晨霧散開。<br>4–8秒｜起飛   白鷺張開雙翼，水面泛起漣漪。

在作品庫切換完整影片和分鏡，單獨下載或匯出分鏡 ZIP。重新生成後，預覽待確認版本，按「確認替換並合併」。舊版本保留。失敗可單獨重試。舊任務可手動合併。

![H3 Studio · 分鏡創作](./docs/images/storyboard.png)

## 長劇本分章範例

每個章名獨立一行，下一行寫時間與畫面。拆解後可調整分章位置。40 秒的鏡頭會拆為 3 段，建議逐段描述動作，畫面銜接可能有變化。

```text
第一章｜出發
0–40秒｜列車沿河駛入山谷。
第二章｜抵達
0–5秒｜旅人在月台揮手。
```

已取消 24 鏡限制，總時長也沒有固定上限。每次提交上限為 32 MiB，共用提示詞會按鏡頭重複計算。超出時可按章分批提交，每批獨立成片。

## 人物參考與影片換臉

請使用已獲授權且符合授權條款的素材。加入同一人的 1 至 9 張照片，預設為 50 步精細，預覽可選 20 步。臉部修正需換臉元件，另存結果並保留原片。

可上傳影片或從作品庫選取。換臉區域預設為 512 × 512，輕度修復關閉。多人同框請指定參考影格和目標位置。臉部過小、遮擋或快速轉身可能影響效果。

## 佇列與作品庫

一次執行一個任務。桌面版可拖曳排序，點「⋯」調整優先順序或取消。可暫停單項、整組或全部。立即暫停後，繼續時會重做目前片段。重新啟動後仍保持暫停，「全部繼續」會保留單獨設定的暫停。

作品庫支援預覽、下載、搜尋、重新命名、收藏、歸檔和還原。歸檔保留檔案。主機可在訪達中定位、拷貝影片檔案或路徑，或開啟系統共享面板。

## 區域網路共享

在桌面版開啟「系統設定 → 共享設定」。先設定使用者隔離，再開啟「區域網路共享」並點「複製位址」。同網段的瀏覽器可提交任務，查看及下載有權存取的作品。僅桌面版有管理權限。

在「共享端可見功能」中勾選訪客可開啟和提交的功能。新增的一般入口預設開啟，系統管理僅限主機。

> **使用者隔離** · 開啟後，主機和每位訪客只能看到自己的任務、作品、劇集、素材和腳本。關閉後可互相查看。 共享和隔離預設關閉。清除 Cookie 或更換瀏覽器會產生新身分。

同網段成員無需登入。僅在可信網路開啟，不要映射到公網。更換網路後選擇「重新檢測位址」。若其他設備無法連接，請檢查主機網路權限、設備是否處於同一子網以及路由器的訪客隔離設定。

## 故障與修復

模型下載中斷可回到「模型管理」繼續，應用程式會自動換源。若校驗失敗，請檢查空間、網路及所選目錄。元件安裝支援從包含 python.tar.gz、ffmpeg、ffprobe 和 draw-things-cli 的目錄離線匯入。

模型不可用時檢查外接磁碟、檔案路徑和儲存空間。點擊「應用程式與修復」重新建立運行環境。如果本機工具損壞，請用同一版本的應用程式替換。系統設定可導出不含提示詞、帳號和檔案路徑的診斷 JSON。

## 遷移、升級與解除安裝

在「系統設定」點作品目錄旁的「更改」，儲存並重新啟動。任務記錄隨目錄切換，原檔留在原處。切換共享不影響記錄。移動模型時請先完整複製，再選擇新目錄並驗證。

備份時請保留作品、模型及使用者資源庫 Application Support/H3 Studio。解除安裝應用程式時會保留上述資料。「移除本機組態設定」僅清除執行組件及轉換快取。執行完整清理前，請於 Finder 中確認目錄內容並做好備份。

## 組件授權與適用地區

MiniMax H3 社群協議排除美國、歐盟、英國與韓國等地區。使用及向他人提供服務前，請詳閱完整協議及可接受使用政策。TaoMate 轉換說明與 NOTICE 隨包提供。

FaceFusion 與各權重的授權不同。HyperSwap 採用 ResearchRAIL，部分 InsightFace 權重限非商業研究。免費使用仍須符合具體用途限制。此版本使用臨時簽名，尚未通過 Apple 公證。

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [問題回報](https://github.com/daiwei02-wayne/H3-Studio/issues)
