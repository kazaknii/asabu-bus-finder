# 麻生バス探を GitHub Pages で公開する手順

## いちばん簡単な方法: 専用リポジトリで公開

1. GitHubで新しいリポジトリを作る
   - 例: `asabu-bus-finder`
   - Public / Private はどちらでも可
   - 外部共有URLを簡単にするなら Public が楽

2. このフォルダの公開用ファイルをリポジトリ直下に入れる
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `icons/`

3. GitHubへ push する

```powershell
git add index.html manifest.webmanifest service-worker.js icons
git commit -m "Publish Asabu bus finder PWA"
git push
```

4. GitHub Pagesを有効にする
   - GitHubのリポジトリ画面を開く
   - `Settings` → `Pages`
   - `Build and deployment`
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - Folder: `/root`
   - `Save`

5. 数分待つ
   - 公開URLは通常この形:
   - `https://<GitHubユーザー名>.github.io/asabu-bus-finder/`

## 既存の ai_skill_project リポジトリ内で公開する方法

既存リポジトリを使う場合は、Pagesの公開元を `/docs` にする運用が扱いやすいです。

1. 次の場所に公開用ファイルを置く

```text
docs/asabu-bus-finder/index.html
docs/asabu-bus-finder/manifest.webmanifest
docs/asabu-bus-finder/service-worker.js
docs/asabu-bus-finder/icons/
```

2. GitHub Pagesを有効にする
   - `Settings` → `Pages`
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - Folder: `/docs`

3. URLは通常この形

```text
https://<GitHubユーザー名>.github.io/ai_skill_project/asabu-bus-finder/
```

## iPhoneでアプリっぽく使う

1. Safariで公開URLを開く
2. 共有ボタンを押す
3. `ホーム画面に追加`
4. ホーム画面から起動する

## Androidでアプリっぽく使う

1. Chromeで公開URLを開く
2. メニューを開く
3. `ホーム画面に追加` または `アプリをインストール`

## 注意

- PWA機能は `file://` ではなく、GitHub Pagesのような `https://` 上で動きます。
- 現在の時刻表データはHTML内に埋め込まれています。
- 実運用前に、時刻表の正確性・のりば情報・免責文の確認をおすすめします。
