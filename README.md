# Bookmarklet-associate-tag

表示されているページのアソシエイトリンクを生成するブックマークレットです（[GitHub リポジトリの説明](https://github.com/ATOHSaaa/Bookmarklet-associate-tag)）。  
実装としては、開いている **Amazon.co.jp** の商品ページ（URL に `dp/` と 10 文字の商品 ID があるページ）向けに、タグ付き URL を組み立ててクリップボードへコピーします。

## 公開 URL

| URL | 内容 | 確認結果 |
| --- | --- | --- |
| https://github.com/ATOHSaaa/Bookmarklet-associate-tag | ソースコード・README（本リポジトリ） | HTTP 200 |
| https://raw.githubusercontent.com/ATOHSaaa/Bookmarklet-associate-tag/main/function.js | ブックマークレット本体（生ファイル） | HTTP 200 |

- **GitHub Pages / デモサイト**: 未設定（GitHub API で `has_pages: false`、Pages エンドポイント 404）。`https://atohs.github.io/Bookmarklet-associate-tag/` は HTTP 404 のため、ホストされたデモはありません。
- **リポジトリの Homepage フィールド**: 空（カスタム URL の登録なし）。

## 主な機能

- 表示中のページ URL から商品 ID（`dp/` 以降 10 文字の英数字）を抽出する
- `https://amazon.co.jp/dp/…?&tag=…` 形式のアソシエイトリンクを組み立てる
- 生成した URL をクリップボードにコピーする（ページ上でブックマークレットを実行したとき）

## 使い方

1. 任意のページをブックマークとして保存する（Chrome などの例）。
2. そのブックマークの「編集」を開く。
3. 「URL」欄に、リポジトリの [`function.js`](function.js) に書かれている 1 行の文字列を**そのまま**貼り付ける（引用符は URL エンコードされた `%27` のままで問題ありません）。
4. 貼り付ける前に、文字列内の `tag=hoge-22` の `hoge-22` を、ご利用の Amazon アソシエイトタグに置き換える。
5. ブックマークの名前を分かりやすい名称に変更し、保存する。
6. Amazon.co.jp の商品ページで、そのブックマークレットを実行する。アソシエイトタグ付き URL がクリップボードにコピーされる。

### 補足

- 通常はアソシエイトツールバーからリンクを生成する方法でも問題ありません。ツールバー経由では短縮 URL になる場合があります。
- ブックマークレットを使うと、生成後に ⌘+C（Ctrl+C）でコピーする手順を省略できます。
- 対象の Amazon アカウントにログインできない環境（請負作業など）でも、ブックマークレットだけでタグ付き URL を得られます。

**注意:** 商品 ID が URL から取れないページでは動作しません（`match` に失敗するとエラーになります）。また、クリップボードへのコピーには `document.execCommand('copy')` を利用しています。ブラウザやセキュリティ設定によってはコピーが失敗する場合があります。

## ローカルでの動かし方

このリポジトリに `package.json` やビルド・起動用スクリプトは含まれていません。次の手順で利用します。

```bash
git clone https://github.com/ATOHSaaa/Bookmarklet-associate-tag.git
cd Bookmarklet-associate-tag
```

1. [`function.js`](function.js) をテキストエディタで開き、アソシエイトタグ（`hoge-22` の部分）を自分のタグに変更する。
2. ファイル全体（1 行）をブックマークの URL として登録する。
3. ブラウザで Amazon.co.jp の商品ページを開き、登録したブックマークレットを実行して動作を確認する。

## 使っている技術

- JavaScript（`javascript:` スキームのブックマークレット）
- ブラウザ DOM API（`document.URL`、`textarea` 要素、`document.execCommand('copy')`）

## 作者

伊藤祥太（あとーす）

- Web: https://atohs.me
- X: [@atohsaaa](https://x.com/atohsaaa)