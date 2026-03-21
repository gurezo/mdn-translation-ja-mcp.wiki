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

### /mdn-trans-start

- フォーク・クローンした translated-content を Cursor で、開く
- 上記コマンドを入力し、翻訳対象の URL を貼り付けて、Enter
- 下記作業を実施する
  - URL を元に content 配下の翻訳対象をコピー
  - translated-content/files/ja 配下にコピーしたものを貼り付け

### /mdn-trans-commit-get

- 上記コマンドを入力し、翻訳対象の URL を貼り付けて、Enter
- content 配下の翻訳対象のコミットハッシュを取得
- 翻訳対象の slug 以降を書き換え
  - `memo: 翻訳ファイルの相対パスは必要？`

```diff
  ---
- title: Just-In-Time Compilation (JIT)
+ title: 実行時コンパイル (JIT)
  slug: Glossary/Just_In_Time_Compilation
- page-type: glossary-definition
- sidebar: glossarysidebar
+ l10n:
+   sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
  ---
```

### /mdn-trans-replace-glossary

- 上記コマンドを入力し、Enter
- 翻訳ファイル内にある `{{glossary("hoge")}}` を置き換える

```diff
-  {{glossary("compile")}}
+  {{glossary("compile", "Compile (コンパイル)")}}
```

### /mdn-trans-review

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
