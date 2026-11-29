# Audio Combiner Studio

ブラウザ上（Web公開）でもローカル環境でも動作する、**FFmpeg.wasm（WebAssembly版FFmpeg）** ベースのクライアント完結型・音声結合＆変換Webアプリです。外部サーバーに音声データを送信せず、ブラウザ内のメモリ（MEMFS）のみでデコード・結合・エンコードを行います。

## 主な機能

* **幅広い入力フォーマット対応**
  * 音声ファイル（MP3, WAV, M4A/AAC, FLAC, OGG, Opus, AIFF, WMA, AC3 など）に加え、動画ファイル（MP4, MOV, WebM, MKV, AVI など）からの音声トラック抽出・結合に対応
* **多彩な出力コーデック・詳細設定**
  * MP3 (`.mp3` / `libmp3lame`)
  * AAC (`.m4a` / `aac`)
  * WAV 16-bit (`.wav` / `pcm_s16le`)
  * WAV 24-bit (`.wav` / `pcm_s24le`)
  * FLAC (`.flac` / `flac`)
  * Opus (`.opus` / `libopus`)
  * Ogg Vorbis (`.ogg` / `libvorbis`)
  * ビットレート（64k〜320k）、サンプリング周波数（16,000Hz〜48,000Hz）、チャンネル数（ステレオ / モノラル）、出力ファイル名の指定に対応
* **直感的な結合キュー操作と無音挿入**
  * ドラッグ＆ドロップでのファイル追加と並び替え
  * 上下移動、順序反転、全削除、およびトラック間の無音（ポーズ：0.0秒〜30.0秒）挿入
  * キーボードショートカット対応（`↑`/`↓` で選択、`Alt + ↑`/`Alt + ↓` で移動、`Space` で試聴、`Delete` で削除）
* **プレビュー再生＆波形ビジュアライザー**
  * 個別トラックおよび結合後の完成音声のシークバー付き再生・音量調整・リアルタイム波形/スペクトラム表示
* **設定の自動保存**
  * コーデックやビットレートなどの出力設定は `localStorage` に自動保存

## ディレクトリ構成

単一HTML（`index.html`）で動作する構成です。完全オフラインで使う場合は `core/` ディレクトリを配置します。

```text
your-project/
├── index.html          # アプリ本体（UI・FFmpeg.wasm処理ロジック）
└── core/               # （任意）完全オフライン利用時に配置
    ├── ffmpeg-core.js
    └── ffmpeg-core.wasm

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

アプリは起動時に同階層の `./core/` を確認し、存在しない場合はCDNからエンジンを読み込みます。インターネット接続がない環境で使う場合は、あらかじめ `@ffmpeg/core@0.12.6/dist/umd/` の `ffmpeg-core.js` と `ffmpeg-core.wasm` を `./core/` に保存してください。

## 技術スタック

* **音声処理エンジン**: `@ffmpeg/ffmpeg` / `@ffmpeg/core`（WebAssembly）
* **UI / スタイリング**: HTML5, Vanilla JavaScript (ES Modules), Tailwind CSS, Font Awesome
* **音声再生・可視化**: HTMLAudioElement, Canvas API

```

```
