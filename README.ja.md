# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · **日本語** · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**Mac で動画を生成。プロンプトを入力するか、台本をショットに分割し、プレビュー、結合、ダウンロードができます。セットアップ後はオフラインで動作し、トークン料金はかかりません。**

**[Mac 版をダウンロード · v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256) · [リリース情報](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) · [サンプル動画 8 本](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [更新履歴](./CHANGELOG.md) · [フィードバック](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.2.0** · モデル管理のスタイルモデルから必要な LoRA を選んでインストールします（全 8 種類）。テキスト動画と絵コンテの初期設定はオリジナルです。選択すると推奨強度とトリガー語が自動適用され、強度は調整できます。スタイルは全カット共通で再生成時も保持されます。

> 公開版 v1.0.6 以前から更新する場合は、キューの完了後に ⌘Q で終了し、アプリを手動で置き換えてください。v1.0.7 からは Mac の「H3 Studio について → 更新を確認」で新版があれば「今すぐ更新」を選びます。Gitee からダウンロードできない場合は GitHub に切り替わります。再起動後もモデル、設定、作品は保持されます。

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

M5 Max、ユニファイドメモリ 128 GB の Mac で動作確認。標準版は 120 GB、フル版は 180 GB の空き容量と動画の保存領域を推奨します。DMG にモデルは含まれません。

> 無料で利用できます。アプリのソースコードは非公開です。インストールには DMG をダウンロードしてください。

![H3 Studio · テキストから動画](./docs/images/generate.en.png)

**言語** — 初回設定時に言語を選択できます。設定後はワークスペース右上の地球アイコンから切り替えられます。画面の幅が狭い場合はアイコンのみ表示されます。デスクトップ版の既定の言語は macOS と同じです。LAN 接続時の設定はブラウザごとに保存されます。切り替えてもプロンプト、ニックネーム、動画のタイトルは変わりません。

## サンプル動画 8 本

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![宇宙船](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[宇宙船](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![メカ](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[メカ](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![ジム](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[ジム](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![パン](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[パン](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![回り込み](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[回り込み](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![寄り](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[寄り](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![シラサギ](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[シラサギ](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![アカギツネ](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[アカギツネ](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-1.2.0-macOS-arm64.dmg.sha256
```

## 実行コンポーネントの準備

アプリを「アプリケーション」にドラッグします。初回起動時は「国内ミラー優先」を選択し、「ダウンロードしてインストール」をクリックしてください（約 387 MB）。接続失敗または速度が遅い場合はソースを切り替え、一時停止後に再開できます。GitHub 公式サイトのみの使用も可能です。

オフラインインストール時、インストール済みの Mac で「H3 Studio → オフラインコンポーネントのエクスポート...」をクリックします。エクスポートしたフォルダを新しい Mac にコピーし、初回起動ページで「オフラインインストール...」を選択してフォルダを指定します。アプリは 4 つのファイルの SHA-256 を検証します。モデルは別途準備が必要です。

## インストールとオフラインインポート

「モデル管理」で標準、完全、またはカスタムを選択します。標準モデルは約 66.6 GB で、120 GB の空き容量を推奨します。完全インストールには 180 GB の空き容量を推奨します。

デフォルトではローカルリソースを先に検証し、ミラーで補完します。TaoMate は優先的に魔搭からダウンロードされます。オフライン時は「純オフライン・既存ディレクトリのインポート」を選択し、完全なモデルディレクトリを指定してください。顔入れには対応する source.zip と wheels も保持する必要があります。元のファイルは残してください。

## 最初の動画を生成

モデル管理で「テスト動画の生成」をクリックするか、テキストから動画生成に入り、「雪地の赤狐」サンプルを選択します。まずは 768 × 448、3 秒で提出して生成することをお勧めします。タスクリストで進捗を確認し、完了後にプレビューをクリックします。

プロンプトは主体、シーン、動作、カメラ、音声の順序で記述できます。例：朝の湖面、白鷺が水面すれすれを飛ぶ。カメラは安定して追従し、遠くでわずかな鳥の声と流水音が聞こえる。

自動時間は概算です。固定時間は 24 fps に換算してモデルが許可するフレーム数に合わせられ、5 秒が 5.17 秒になる場合があります。単一セグメントの最大長は約 15.08 秒です。インポートコマンドは生成パラメータのみを認識し、コマンドは実行しません。

## 絵コンテ

「絵コンテ」に台本を貼り、最大 24 カットのタイトル、順序、長さを確認します。複数カットは全て成功すると自動結合され、番号付きの元動画も残ります。

0–4秒｜朝霧 白鷺が水辺に静かに佇み、朝霧が晴れる。<br>4–8秒｜飛び立つ 白鷺が翼を広げ、水面に波紋が広がる。

ライブラリで完成動画とカットを切り替え、個別または ZIP で保存します。再生成後はプレビューし「差し替えて結合」を選びます。旧版は残ります。失敗したカットの再試行や旧作品の手動結合もできます。

![H3 Studio · 絵コンテ](./docs/images/storyboard.en.png)

## 人物参照と動画顔入れ

ライセンス権限およびコンポーネントライセンスに準拠した素材を使用してください。写真から動画への変換では、同一人物の鮮明な写真1〜9枚を追加でき、動作とシーンを入力し、20または50ステップを選択します。顔修正を有効にするには、別途顔入れコンポーネントをインストールする必要があります。修正前の原画は保持されます。

動画顔入れでは、動画のアップロードまたは作品庫からの動画選択が可能です。複数人の画面では、まず参照時間と目標位置を指定してください。写真は正面と側面の両方をカバーすることをお勧めします。顔が小さい、遮蔽されている、または素早いターンを行うと、効果に影響する可能性があります。

## キューと作品庫

ワークベンチでは一度に1つのタスクを実行します。状態でフィルタリングするか、自分のタスクのみを表示できます。キャンセル後、状態の更新を待ってから再提出してください。管理者は終了したタスクを削除でき、2回確認後、記録と関連する出力ディレクトリが永久に削除されます。

作品庫はプレビュー、ダウンロード、検索、名前の変更、お気に入り、アーカイブ、復元をサポートします。管理者はFinderで動画ファイルまたはパスを特定・コピーしたり、システム共有パネルを開いたりできます。

## LAN 共有

ホストの右上隅で「LAN共有」をクリックし、「共有を有効化」を選択してください。「アドレスをコピー」をクリックし、同じLAN内のスマートフォンまたはPCのブラウザで開きます。ゲストは動画タスクを提出し、共有の進行状況を確認し、共有された完成品をダウンロードできます。ソフトウェアのインストールは不要です。

すべてのタスクは1つのキューを共有し、順序通りに実行されます。共有を閉じるとゲストは即座に切断され、すでに提出されたタスクは実行を続けます。ローカルモードでのプロンプトと完成品のみが非公開になります。共有設定は次回起動時に保持されます。

同じサブネットのメンバーはログイン不要です。信頼できるネットワークでのみ有効化し、パブリックインターネットにマッピングしないでください。ネットワークを変更した場合は「アドレスを再検出」を選択してください。他のデバイスが接続できない場合、ホストのネットワーク権限、デバイスが同じサブネット内にあるか、ルーターのゲスト分離設定を確認してください。

## トラブルシューティングと修復

モデルのダウンロードが中断された場合は「モデル管理」に戻って続行できます。アプリは自動的にソースを切り替えます。検証に失敗した場合は、容量、ネットワーク、および選択したディレクトリを確認してください。コンポーネントのインストールは、python.tar.gz、ffmpeg、ffprobe、draw-things-cliを含むディレクトリからのオフラインインポートをサポートします。

モデルが利用できない場合は、外付けディスク、ファイルパス、およびストレージ容量を確認してください。「アプリと修復」をクリックして実行環境を再構築してください。ローカルツールが破損している場合は、同じバージョンのアプリで置き換えてください。システム設定から、プロンプト、アカウント、ファイルパスを含まない診断JSONをエクスポートできます。

## 移行、アップグレード、アンインストール

モデルの移動は、まず完全なリソースディレクトリをコピーし、新しい場所を再選択して検証・テストを行った後、旧ファイルを処理してください。作品ディレクトリの切替は旧作品を移動しません。タスク記録はディレクトリと共有モードに基づいて区別されます。

バックアップ時には、作品、モデル、およびユーザーリポジトリ Application Support/H3 Studio を保持します。アプリケーションのアンインストール時は上記データを保持します。「ローカルマシンコンポーネント設定の削除」は、実行コンポーネントおよび変換キャッシュのみをクリアします。完全なクリーンアップ前に、Finder でディレクトリの内容を確認し、バックアップを行ってください。

## コンポーネントライセンスと適用地域

MiniMax H3 コミュニティライセンスは、米国、欧州連合、英国、韓国などの地域を除外します。使用および他者へのサービス提供前に、完全なライセンスおよび許容使用ポリシーをお読みください。TaoMate 変換に関する説明と NOTICE はパッケージに含まれています。

FaceFusion および各重み付けのライセンスは異なります。HyperSwap は ResearchRAIL を採用し、一部の InsightFace 重み付けは非商業研究に限定されます。無料利用でも具体的な用途制限に従う必要があります。公開ベータ版は一時署名を使用しており、Apple の公証はまだ完了していません。

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [フィードバック](https://github.com/daiwei02-wayne/H3-Studio/issues)
