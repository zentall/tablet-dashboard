# Tablet Dashboard

余っていた Amazon Fire HD 8 を置き時計として活用するために作ったブラウザアプリです。
時刻・天気・週間カレンダーを1枚のHTMLで表示します。

Fire HD 標準の Show モードも試しましたが、時計の文字が小さかったり、
気づいたら解除されていたりと使い勝手が気になったので、自分で作ることにしました。

![スクリーンショット](assets/screenshot.webp)

## 機能

- **時計** — 秒単位のリアルタイム表示（HH:MM:SS）
- **天気** — 現在気温・天気アイコン・天気説明（[Open-Meteo](https://open-meteo.com/) 使用、APIキー不要）
- **週間カレンダー** — 今日から7日分の天気予報・最高気温・今日比差分・気温折れ線グラフ
- **祝日表示** — [holidays-jp](https://holidays-jp.github.io/) から日本の祝日を取得
- **焼き付き防止** — 3分ごとに画面全体を最大3pxランダムシフト
- **レスポンシブ** — 縦向き・横向きレイアウトに自動対応

## セットアップ（Fire HD + Fully Kiosk Browser）

Fire HD で常時表示するには [Fully Kiosk Browser](https://www.fully-kiosk.com/) の使用を推奨します。
`index.html` の読み込み方法は2通りあります。

### パターン A：GitHub Pages の URL を使う（推奨）

Fully Kiosk Browser の「Settings」→「Web Content Settings」→「Start URL」に以下を入力します。

```
https://zentall.github.io/tablet-dashboard/
```

端末へのファイル転送が不要で、リポジトリを更新すれば自動で反映されます。

### パターン B：ファイルをダウンロードして使う

オフライン環境や、ファイルを手元で管理したい場合はこちら。

1. **Fully Kiosk Browser のインストール**
   - Google Play が使える場合はストアで検索してインストール
   - それ以外は公式サイトから APK を直接ダウンロード

2. **端末へファイルを転送**
   - `index.html` をダウンロードする
   - USB ケーブルで PC と Fire HD を接続する
   - Fire HD の「設定」→「接続デバイス」→「USB」→「ファイル転送」を選択
   - `index.html` を Fire HD の任意のフォルダに置く（例: `Documents/tablet-dashboard/index.html`）

3. **Fully Kiosk Browser の設定**
   - アプリ起動後、画面左端からスワイプして「Settings」→「Web Content Settings」→「Start URL」を開く
   - 「FILE」ボタンから `index.html` を選択する

## 更新間隔

| 項目 | 間隔 |
|------|------|
| 時計 | 1秒 |
| 天気 | 10分 |
| カレンダー | 1分 |
| 祝日キャッシュ | 1日（localStorage） |
| ピクセルシフト | 3分 |

## 使用 API

どちらも登録・APIキー不要です。

| API | 用途 |
|-----|------|
| [Open-Meteo](https://open-meteo.com/) | 天気・気温予報 |
| [holidays-jp](https://holidays-jp.github.io/) | 日本の祝日 |
