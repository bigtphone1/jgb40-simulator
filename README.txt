40年国債シミュレーター PWA パッケージ

内容:
- index.html: 自動保存・名前付き保存付きシミュレーター
- manifest.webmanifest: ホーム画面表示設定
- service-worker.js: オフライン起動用キャッシュ
- icons/: iPhone/PWA用アイコン

公開方法:
1. GitHubで新しいPublicリポジトリを作成
2. このZIPの中身をリポジトリ直下にアップロード
3. Settings > Pages > Deploy from a branch > main / (root) を選択して保存
4. 公開URLをSafariで開き、共有 > ホーム画面に追加

注意:
- HTTPSで公開する必要があります。
- 一度オンラインで開いてキャッシュされた後、オフライン起動に対応します。
- 保存した試算条件は端末・ブラウザのlocalStorageに保存されます。
- リポジトリはPublicにするため、HTMLやアイコンは誰でも閲覧できます。個人情報はファイルに記載しないでください。
