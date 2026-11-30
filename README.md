# Audio Combiner Studio

ブラウザ上（Web公開）でもローカル環境でも動作する、**FFmpeg.wasm（WebAssembly版FFmpeg）** ベースのクライアント完結型・音声結合＆波形カット変換Webアプリです。外部サーバーに音声データを送信せず、ブラウザ内のメモリ（MEMFS）のみでデコード・波形編集・結合・エンコードを行います。

## 主な機能

* **幅広い入力フォーマット対応**
  * 音声ファイル（MP3, WAV, M4A/AAC, FLAC, OGG, Opus, AIFF, WMA, AC3 など）に加え、動画ファイル（MP4, MOV, WebM, MKV, AVI など）からの音声トラック抽出・結合・カットに対応
* **ビジュアル波形表示＆カット・トリミング編集（0.01秒単位）**
  * トラックごとの波形キャンバス上に開始・終了ハンドルを描画し、ドラッグ操作や数値入力、`-0.01` / `+0.01` 微調整ボタン、`現在` ボタンで 0.01秒単位の残す範囲を指定可能
  * 波形上のホイール操作によるズーム（`1x`〜`64x`）および拡大時のパン（表示範囲スライダー）・再生ヘッド追従表示に対応
  * 「カット解除」ボタンで元の全体範囲へワンクリック復元可能
  * 開始／終了境界の前後（`-0.5s`〜`+0.5s`）を再生確認できる「前後試聴」機能を搭載
* **多彩な出力コーデック・詳細設定**
  * MP3 (`.mp3` / `libmp3lame`)
  * AAC (`.m4a` / `aac`)
  * WAV 16-bit (`.wav` / `pcm_s16le`)
  * WAV 24-bit (`.wav` / `pcm_s24le`)
  * FLAC (`.flac` / `flac`)
  * Opus (`.opus` / `libopus`)
  * Ogg Vorbis (`.ogg` / `libvorbis`)
  * ビットレート（64k〜320k）、サンプリング周波数（16,000Hz〜48,000Hz）、チャンネル数（ステレオ / モノラル）、出力ファイル名の指定に対応
* **直感的な結合キュー操作・無音挿入・結合前プレビュー**
  * ドラッグ＆ドロップでのファイル追加と並び替え
  * 上下移動、順序反転、全削除、およびトラック間の無音（ポーズ：スライダー `0.0秒`〜`10.0秒`／数値入力 最大 `60.0秒`）挿入
  * 「結合前プレビュー」ボタンでカット範囲とトラック間無音を含めた連続試聴に対応（再生終了時は自動で「結合前プレビュー」表示へ復帰し、トラック切替時はキュー一覧内の該当トラックへ自動スクロール）
  * キーボードショートカット対応（`Space` で再生／一時停止、`←`/`→` で選択境界を `0.01s` 微調整、`Shift + ←/→` で `0.10s` 移動、入力欄フォーカス時はショートカット自動無効化）
* **無音区間で自動分割（ZIP 一括出力）**
  * 対象トラックを選択し、無音しきい値（`dB`）、最小無音長（秒）、近接マージ許容（秒）、語頭余白（開始前）・語尾余白（終了後）を指定して発話・音声区間を自動検出
  * 検出区間のリスト表示、「結合キューにも追加」機能、および現在の出力コーデック設定での連番エンコードと **ZIP（`.zip`）一括保存** に対応
* **プレビュー再生＆波形ビジュアライザー**
  * 個別トラック、結合前プレビュー、境界前後試聴、および結合後の完成音声のシークバー付き再生・波形クリック／ドラッグシーク・音量調整・波形表示に対応
* **進捗・残り時間表示・キャンセル＆実行ログ**
  * 結合および分割 ZIP 出力中の進捗率・推定残り時間（ETA）表示、途中キャンセル（FFmpeg Worker 停止）、および折りたたみ式の FFmpeg 実行ログ確認に対応
* **設定の自動保存**
  * コーデックやビットレート、無音間隔、出力ファイル名、無音検出・余白設定などは `localStorage` に自動保存

## ディレクトリ構成

単一HTML（`index.html`）で動作する構成です。通常のWeb公開やオンライン利用では `core/` ディレクトリは不要です（自動的に CDN からエンジンを読み込みます）。完全オフライン環境で使う場合のみ `core/` ディレクトリを配置します。

```text
your-project/
├── index.html          # アプリ本体（UI・FFmpeg.wasm処理ロジック）
└── core/               # （任意）完全オフライン利用時に配置
    ├── index.js        # @ffmpeg/ffmpeg@0.12.10/dist/esm/index.js
    ├── classes.js      # @ffmpeg/ffmpeg@0.12.10/dist/esm/classes.js
    ├── const.js        # @ffmpeg/ffmpeg@0.12.10/dist/esm/const.js
    ├── errors.js       # @ffmpeg/ffmpeg@0.12.10/dist/esm/errors.js
    ├── types.js        # @ffmpeg/ffmpeg@0.12.10/dist/esm/types.js
    ├── utils.js        # @ffmpeg/ffmpeg@0.12.10/dist/esm/utils.js
    ├── worker.js       # @ffmpeg/ffmpeg@0.12.10/dist/esm/worker.js
    ├── ffmpeg-core.js  # @ffmpeg/core@0.12.6/dist/esm/ffmpeg-core.js
    └── ffmpeg-core.wasm# @ffmpeg/core@0.12.6/dist/esm/ffmpeg-core.wasm

```

## 使い方

### 1. Webサーバーで公開・利用する

GitHub Pages、Netlify、Vercel などの静的ホスティングに `index.html` を配置するだけでそのまま動作します。

### 2. ローカルPCで起動する

WebAssemblyやWeb Workerのセキュリティ制限のため、`index.html` を直接ダブルクリック（`file://`）で開くのではなく、簡易HTTPサーバー経由で起動してください。

```bash
# Node.js を使う場合
npx serve .

# Python 3 を使う場合
python -m http.server 8080

```

起動後、ブラウザで表示されたURL（例: `http://localhost:8080`）にアクセスしてください。

### 3. 完全オフライン環境で動かす場合

アプリは起動時に同階層の `./core/` を確認し、存在しない場合は CDN からエンジンを読み込みます。インターネット接続がない環境で使う場合は、あらかじめ以下のコマンド等で `@ffmpeg/ffmpeg@0.12.10/dist/esm/` と `@ffmpeg/core@0.12.6/dist/esm/` の各ファイルを `./core/` に保存してください。

```bash
mkdir -p core && cd core
curl -LO [https://cdn.jsdelivr.net/npm/@ffmpeg/ffmpeg@0.12.10/dist/esm/](https://cdn.jsdelivr.net/npm/@ffmpeg/ffmpeg@0.12.10/dist/esm/){index.js,classes.js,const.js,errors.js,types.js,utils.js,worker.js}
curl -LO [https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.6/dist/esm/](https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.6/dist/esm/){ffmpeg-core.js,ffmpeg-core.wasm}

```

※ 完全オフライン環境では、Tailwind CSS や Font Awesome などの外部 CDN アセットも読み込めなくなるため、必要に応じてローカルへ保存してパスを書き換えてください。

## 技術スタック

* **音声処理エンジン**: `@ffmpeg/ffmpeg` / `@ffmpeg/core`（WebAssembly）、Web Audio API
* **UI / スタイリング**: HTML5, Vanilla JavaScript (ES Modules), Tailwind CSS, Font Awesome
* **音声再生・可視化**: HTMLAudioElement, Canvas API

```

```
