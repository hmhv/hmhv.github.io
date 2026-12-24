# hmhv.github.io

Hugo のブログ（テンプレートは `layouts/`、CSS・JS・画像は `static/`）。`basecode` に push すると GitHub Actions が `master` に公開する。Hugo の版は `.github/workflows/pages.yml` の `HUGO_VERSION` と `HUGO_SHA256` で固定している（上げるときは公式の checksums.txt の値に替える）。push に使うトークンには workflow 権限が無いので、`pages.yml` の変更は利用者が github.com の basecode で直接書き換える。

## 記事を書く

- `content/posts/<英小文字とハイフンの名前>.md` を作る。URL は `/年/月/<名前>/`。
- 先頭は README.md のひな形（title / categories / tags / date）。
- 日本語以外の記事は front matter に `htmlLang: ko` や `htmlLang: en` を書く（無ければ日本語として出る）。
- 画像は `static/images/` に置き、`/images/...` で参照する。
- `hugo` で書き出しが通ることを確かめる。手元で見るときは `hugo server`。

## アプリ紹介

- `content/apps/<名前>/index.md`（`layout: app`）。front matter は title / subtitle / description / icon / appstore / screenshots / privacy。本文は App Store の説明文から書く。
- `/apps/<名前>/` は App Store からリンクされているので URL を変えない。
- アイコンは `static/images/<名前>.png`（114px）、スクリーンショットは App Store の iPhone 用を `static/images/apps/<名前>-<番号>.jpg`（幅460px）に保存する。
- iPhone Duo のスクリーンショットは front matter の `duo_screenshots` に書く。元は各アプリのリポジトリの `.simpilot/releases/<最新>/store/output/ja/ja-duo-inner-*.png`（開いた画面だけ）で、`static/images/apps/<名前>-duo-<番号>.jpg`（高さ999px）に保存する。
- 一覧 `content/apps/_index.html` にも足す。
- 版・評価・価格など、アプリの更新で変わる情報は載せない（利用者の指定）。
