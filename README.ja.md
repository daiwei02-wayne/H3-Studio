# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · **日本語** · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**Mac で動画を生成。プロンプトを入力するか、台本をショットに分割し、プレビュー、結合、ダウンロードができます。セットアップ後はオフラインで動作し、トークン料金はかかりません。**

**[Mac 版をダウンロード · v1.4.1](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.4.1/H3-Studio-1.4.1-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.4.1/H3-Studio-1.4.1-macOS-arm64.dmg.sha256) · [リリース情報](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.4.1) · [サンプル動画 8 本](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [更新履歴](./CHANGELOG.md) · [フィードバック](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.4.1** · 「概要 → 更新を確認」で「今すぐ更新」を選びます。Gitee を優先し、失敗時は GitHub を使います。v1.4.1 以降では一時停止中でも更新できます。生成中は「一時停止して更新」を選ぶと、中断したクリップを再起動後に作り直します。順序と既存の一時停止は維持されます。アップロードやモデルのインストール・検証は完了までお待ちください。

> 旧版で一時停止中のタスクにより更新できない場合は、実行中の処理や転送、インストールが終わったら ⌘Q で終了し、新しい DMG からアプリを置き換えてください。タスクやデータの削除は不要です。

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
shasum -a 256 -c H3-Studio-1.4.1-macOS-arm64.dmg.sha256
```

## 実行コンポーネントの準備

アプリを「アプリケーション」にドラッグします。初回起動時は「国内ミラー優先」を選択し、「ダウンロードしてインストール」をクリックしてください（約 387 MB）。接続失敗または速度が遅い場合はソースを切り替え、一時停止後に再開できます。GitHub 公式サイトのみの使用も可能です。

オフラインインストール時、インストール済みの Mac で「H3 Studio → オフラインコンポーネントのエクスポート...」をクリックします。エクスポートしたフォルダを新しい Mac にコピーし、初回起動ページで「オフラインインストール...」を選択してフォルダを指定します。アプリは 4 つのファイルの SHA-256 を検証します。モデルは別途準備が必要です。

## インストールとオフラインインポート

「モデル管理」で標準、完全、またはカスタムを選択します。標準モデルは約 66.6 GB で、120 GB の空き容量を推奨します。完全インストールには 180 GB の空き容量を推奨します。

デフォルトではローカルリソースを先に検証し、ミラーで補完します。TaoMate は優先的に魔搭からダウンロードされます。オフライン時は「純オフライン・既存ディレクトリのインポート」を選択し、完全なモデルディレクトリを指定してください。顔入れには対応する source.zip と wheels も保持する必要があります。元のファイルは残してください。

## スタイルとモデルラボ

モデル管理のスタイルモデルから必要な LoRA を選んでインストールします（全 8 種類）。テキスト動画と絵コンテの初期設定はオリジナルです。選択すると推奨強度とトリガー語が自動適用され、強度は調整できます。スタイルは全カット共通で再生成時も保持されます。

モデルラボは初期設定でオフです。デスクトップ版の設定でオンにし、モデル管理のスタイル一覧で 11 種の実験モデルから必要なものをインストールします。有効時は LAN のゲストも導入済みの実験モデルを選べます。オフにすると新規利用はできませんが、ファイル、タスク、作品は残ります。

モデル管理で「ソースとフォルダ」を開くとインストール先を変更できます。スタイルの取得先は個別に選べます。オフラインの場合はモデルフォルダ内の loras/batch-01/ に通常版、loras/lab/ に実験版の元の重みを置きます。

## 最初の動画を生成

テキストから動画を作成する画面で「雪原の赤狐」を選び、生成を開始します。初期値は 1344 × 768、9:16 を指定すると 768 × 1344 です。手動の指定が優先されます。動作確認にはモデル管理のテスト動画を使います。

プロンプトは主体、シーン、動作、カメラ、音声の順序で記述できます。例：朝の湖面、白鷺が水面すれすれを飛ぶ。カメラは安定して追従し、遠くでわずかな鳥の声と流水音が聞こえる。

自動時間は概算です。固定時間は 24 fps に換算してモデルが許可するフレーム数に合わせられ、5 秒が 5.17 秒になる場合があります。単一セグメントの最大長は約 15.08 秒です。インポートコマンドは生成パラメータのみを認識し、コマンドは実行しません。

## 絵コンテ

「絵コンテ」は 10 万文字まで対応。各章は 0 秒から開始でき、15.08 秒を超えるカットは自動分割されます。章の追加、改名、並べ替え、分割、結合ができます。全カット完了後に自動で結合し、番号付きの元動画も残します。ライブラリでは章ごとに移動やダウンロードができます。

0–4秒｜朝霧 白鷺が水辺に静かに佇み、朝霧が晴れる。<br>4–8秒｜飛び立つ 白鷺が翼を広げ、水面に波紋が広がる。

ライブラリで完成動画とカットを切り替え、個別または ZIP で保存します。再生成後はプレビューし「差し替えて結合」を選びます。旧版は残ります。失敗したカットの再試行や旧作品の手動結合もできます。

![H3 Studio · 絵コンテ](./docs/images/storyboard.en.png)

## 長い脚本の章分け

章の見出しは独立した行に置き、次の行に時間と動きを書きます。分割後も章の境界を調整できます。40 秒のカットは 3 本に分割されます。つなぎ目が目立つことがあるため、各クリップの動きを調整してください。

```text
Chapter 1 – 出発
0–40s | 列車が川沿いに谷へ入る。
Chapter 2 – 到着
0–5s | 旅人がホームから手を振る。
```

24 カットの制限はなくなり、合計時間にも固定の上限はありません。送信は 1 回 32 MiB までで、共通プロンプトも各カットに加算されます。章ごとに分けて送ると別々の動画になります。

## 人物参照と動画顔入れ

使用許可を得た素材をライセンスの範囲内でお使いください。同じ人物の写真を 1～9 枚追加します。標準は高精細の 50 ステップで、プレビューは 20 ステップを選べます。顔補正には顔交換機能が必要で、原本とは別に保存します。

動画をアップロードするか、ライブラリから選択します。顔交換の処理範囲は標準で 512 × 512、補正はオフです。複数人の場合は参照フレームと顔の位置を指定してください。小さな顔、遮蔽物、急な振り向きは結果に影響します。

## キューと作品庫

一度に処理するのは1件です。デスクトップ版でドラッグして並べ替え、「⋯」で優先順位の変更やキャンセルができます。個別、グループ、全体を一時停止できます。すぐに止めると再開時に現在のクリップを作り直します。再起動後も停止状態が残り、「すべて再開」でも個別の停止は維持されます。

作品庫はプレビュー、ダウンロード、検索、名前の変更、お気に入り、アーカイブ、復元をサポートします。管理者はFinderで動画ファイルまたはパスを特定・コピーしたり、システム共有パネルを開いたりできます。

## LAN 共有

デスクトップ版の「設定 → 共有設定」で先にユーザー分離を設定し、「LAN 共有」をオンにして「アドレスをコピー」を押します。同じサブネットのブラウザからタスクの送信と許可された作品の閲覧・ダウンロードができます。管理はデスクトップ版に限られます。

> **LAN 共有とユーザーの分離は初期設定ではオフです。共有だけを有効にすると、すべての過去のタスク、プロンプト、作品をゲストが閲覧できます。自分のコンテンツだけを表示するには、先にユーザーの分離を有効にしてください。Cookie で識別するため、ブラウザの変更や Cookie の削除で別のユーザーになります。**

同じサブネットのメンバーはログイン不要です。信頼できるネットワークでのみ有効化し、パブリックインターネットにマッピングしないでください。ネットワークを変更した場合は「アドレスを再検出」を選択してください。他のデバイスが接続できない場合、ホストのネットワーク権限、デバイスが同じサブネット内にあるか、ルーターのゲスト分離設定を確認してください。

## トラブルシューティングと修復

モデルのダウンロードが中断された場合は「モデル管理」に戻って続行できます。アプリは自動的にソースを切り替えます。検証に失敗した場合は、容量、ネットワーク、および選択したディレクトリを確認してください。コンポーネントのインストールは、python.tar.gz、ffmpeg、ffprobe、draw-things-cliを含むディレクトリからのオフラインインポートをサポートします。

モデルが利用できない場合は、外付けディスク、ファイルパス、およびストレージ容量を確認してください。「アプリと修復」をクリックして実行環境を再構築してください。ローカルツールが破損している場合は、同じバージョンのアプリで置き換えてください。システム設定から、プロンプト、アカウント、ファイルパスを含まない診断JSONをエクスポートできます。

## 移行、アップグレード、アンインストール

「設定」で作品ディレクトリの横の「変更」を押し、保存して再起動します。履歴はフォルダごとに切り替わり、元のファイルは移動しません。共有設定を変えても履歴は同じです。モデルはフォルダ全体をコピーし、新しい場所を選んで検証してください。

バックアップ時には、作品、モデル、およびユーザーリポジトリ Application Support/H3 Studio を保持します。アプリケーションのアンインストール時は上記データを保持します。「ローカルマシンコンポーネント設定の削除」は、実行コンポーネントおよび変換キャッシュのみをクリアします。完全なクリーンアップ前に、Finder でディレクトリの内容を確認し、バックアップを行ってください。

## コンポーネントライセンスと適用地域

MiniMax H3 コミュニティライセンスは、米国、欧州連合、英国、韓国などの地域を除外します。使用および他者へのサービス提供前に、完全なライセンスおよび許容使用ポリシーをお読みください。TaoMate 変換に関する説明と NOTICE はパッケージに含まれています。

FaceFusion および各重み付けのライセンスは異なります。HyperSwap は ResearchRAIL を採用し、一部の InsightFace 重み付けは非商業研究に限定されます。無料利用でも具体的な用途制限に従う必要があります。本バージョンは一時署名を使用しており、Apple の公証はまだ完了していません。

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [フィードバック](https://github.com/daiwei02-wayne/H3-Studio/issues)
