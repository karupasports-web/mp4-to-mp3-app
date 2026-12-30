# MP4 to MP3 Web App

スマートフォン（iPhone / Android）とPCのブラウザで使える、MP4からMP3への変換Webアプリです。

## 特長

- MP4動画から音声をMP3に変換
- 動画ファイルはブラウザ内で処理し、サーバーへアップロードしません
- iPhone Safari / Android Chromeを想定したタッチ操作対応UI
- HTTPSで公開するとホーム画面への追加（PWA）に対応
- PCではドラッグ＆ドロップも利用可能

## 起動・公開方法

このアプリは静的Webサイトです。`index.html`、`manifest.webmanifest`、`sw.js`、`icons/` を同じ構成のままHTTPS対応の静的ホスティングへアップロードしてください。

例：GitHub Pages、Netlify、Cloudflare Pages など。

ローカルで確認する場合は、プロジェクトフォルダで簡易HTTPサーバーを起動します（`file://` 直開きではService Workerが動作しません）。

```bash
python3 -m http.server 8000
```

その後 `http://localhost:8000` を開きます。

## スマートフォンでの利用

1. 公開したHTTPSのURLをiPhone SafariまたはAndroid Chromeで開きます。
2. MP4を選択して「MP3に変換する」をタップします。
3. 完了後に「MP3を保存する」をタップします。
4. ホーム画面からアプリのように使う場合は、ブラウザの共有／メニューから「ホーム画面に追加」を選びます。

## 技術メモ

- FFmpeg.wasmをCDNから読み込みます。初回の変換時にはインターネット接続が必要です。
- 変換処理は端末内で実行します。動画データ自体を外部サーバーに送信する実装はありません。
- 大きな動画はスマートフォンのメモリ制限により変換できない場合があります。
- MP3エンコードにはFFmpegの`libmp3lame`を使用します。
