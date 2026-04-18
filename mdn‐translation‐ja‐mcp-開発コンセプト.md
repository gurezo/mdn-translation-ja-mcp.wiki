# 目的

https://developer.mozilla.org/ja/ 翻訳作業アシスト用の MCP サーバー

## 機能要件

翻訳作業の`アシスト`が、主な目的です。


## 使用前提条件

- Cursor を使用します
- Cursor の mcp.json 想定です。
- **本リポジトリの mcp サーバーをローカル起動する**

## 環境前提条件

### 以下のリポジトリが、フォーク・クローンされていること

- https://github.com/mdn/content
- https://github.com/mdn/translated-content
- https://github.com/gurezo/mdn-translation-ja-mcp

### クローンされたリポジトリ（content, translated-content）が同じ階層にいる事

```sh
.
├── content
├── translated-content
└── mdn-translation-ja-mcp
```

## アシスト機能

- https://developer.mozilla.org/en-US/docs/Glossary/Symbol で、実行例を記載

### `mdn_trans_start`

- フォーク・クローンした translated-content を Cursor で、開く

#### 操作・処理フロー  
- cursor のエージェントに下記コマンドを入力

```text
mdn_trans_start で翻訳用ファイルを用意して。
url: https://developer.mozilla.org/en-US/docs/Glossary/Symbol
```

- 翻訳対象の URL から /en-US/ 以降のパスを取得
  - docs/Glossary/Symbol 
  - content 配下の翻訳対象のパスを作成
    - content/files/en-us/docs/glossary/symbol/index.md
- 下記作業を実施する
  - content/files/en-us/docs/glossary/symbol/index.md をコピー
  - translated-content/files/ja/ 配下にコピーしたものを貼り付け

### `mdn_trans_commit_get`

- content 配下の翻訳対象のコミットハッシュを取得

#### 操作・処理フロー  
- cursor のエージェントに下記コマンドを入力

```text
mdn_trans_commit_get を実行して。
url: https://developer.mozilla.org/en-US/docs/Glossary/Symbol
```

- https://github.com/mdn/content/blob/main/files/en-us/glossary/symbol/index.md の最新コミットハッシュを取得
- 翻訳対象の slug 以降を書き換え

```diff
  ---
  title: Symbol
  slug: Glossary/Symbol
- page-type: glossary-definition
- sidebar: glossarysidebar
+ l10n:
+   sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
  ---
```

### `mdn_trans_replace_glossary`

- cursor のエージェントに下記コマンドを入力

```text
mdn_trans_replace_glossary を実行して。
jaFile: files/ja/glossary/symbol/index.md
```

- translated-content/files/ja 配下のファイル内にある `{{glossary("hoge")}}` を検索
- 現在翻訳中で開いているファイルの `{{glossary("hoge")}}` を置き換える

```diff
-  {{glossary("compile")}}
+  {{glossary("compile", "Compile (コンパイル)")}}
```

### `mdn_trans_review`

- cursor のエージェントに下記コマンドを入力

```text
mdn_trans_review を実行して。レビュー結果だけ報告し、files/ja/glossary/symbol/index.md は編集・保存しないで。
jaFile: files/ja/glossary/symbol/index.md
```

- 上記コマンドを入力し、Enter
- 翻訳ファイルをレビュー

#### 前提条件

- Cursor の Agent への`指示`
  - [表記ガイドライン](https://github.com/mozilla-japan/translation/wiki/Editorial-Guideline)
  - [L10N ガイドライン](https://github.com/mozilla-japan/translation/wiki/L10N-Guideline)
  - [Mozilla 用語集](https://github.com/mozilla-japan/translation/wiki/Mozilla-L10N-Glossary)
  - [日本語の文体](https://docs.google.com/spreadsheets/d/1y-hC-xMXawCgcYZwJDnvuSlAOTgMRLLyqXurpYkJbYE/edit#gid=0)

上記リンクを参照して、翻訳ファイル中で、翻訳がおかしい所をリストアップする

## 考慮事項

- [mdn/mcp](https://github.com/mdn/mcp) を発見
- 上記リポジトリの活用方法を調査する

## 保留事項

- 下記ガイドラインを Agent SKILL 化するかどうか
  - [表記ガイドライン](https://github.com/mozilla-japan/translation/wiki/Editorial-Guideline)
  - [L10N ガイドライン](https://github.com/mozilla-japan/translation/wiki/L10N-Guideline)
  - [Mozilla 用語集](https://github.com/mozilla-japan/translation/wiki/Mozilla-L10N-Glossary)
  - [日本語の文体](https://docs.google.com/spreadsheets/d/1y-hC-xMXawCgcYZwJDnvuSlAOTgMRLLyqXurpYkJbYE/edit#gid=0)
- ローカル PC 内のローカル mcp サーバーで、運用が安定したら、Web に公開するかどうか
