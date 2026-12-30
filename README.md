# Manga Shelf v0.1

## ファイル
- `index.html`: アプリ本体
- `manifest.json`: ホーム画面追加用の設定
- `sw.js`: 基本ファイルのキャッシュ

## GitHub Pagesへの配置
1. GitHubでリポジトリを作成
2. このZIPを展開
3. 3ファイルをリポジトリ直下にアップロード
4. Settings → Pages → Deploy from a branch → main / root
5. 発行されたURLをSafariで開き、共有 → ホーム画面に追加

## v0.1の注意
- 画像・フォルダ・ZIP/CBZの読み込みに対応
- ZIP展開にはJSZip CDNを使うため、ZIP/CBZの初回読み込み時はインターネット接続が必要
- 画像はIndexedDBに保存。ブラウザのサイトデータ消去等で失われる可能性があるため、元ファイルは別途保管してください
- フォルダは選択時点の画像を取り込む方式で、自動同期ではありません
- iOSのファイル選択画面・ブラウザ仕様によって、選択できる形式やフォルダ操作に差があります
