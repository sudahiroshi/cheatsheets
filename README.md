# チートシート

授業で配布する印刷教材です。macOS の操作と C言語の文法を A4横 4 枚に、upLaTeX の組版と Node.js による Web アプリ開発を A4横 5 枚に、Markdown の書き方と Mermaid の図を A4横 7 枚にまとめています。

| シート | 出力ファイル | 構成 |
| --- | --- | --- |
| macOS ショートカット（ライト） | `macos_cheatsheet_light.html` | 4ページ・39カード・5段組 |
| macOS ショートカット（ダーク） | `macos_cheatsheet.html` | 同上（配色のみ違う） |
| C言語 | `c_lang_cheatsheet_light.html` | 4ページ・55カード・5段組 |
| Node.js Webアプリ開発 | `node_cheatsheet_light.html` | 5ページ・61カード・5段組 |
| Markdown（GitHub）と Mermaid | `markdown_cheatsheet_light.html` | 7ページ・64カード・5段組 |
| upLaTeX | `tex_cheatsheet_light.html` | 5ページ・162カード・5段組 |

いずれも外部 CDN を参照しない単一ファイルです。ブラウザで開いてそのまま印刷できます。

`index.html` は全シートへの入口となるランディングページです（GitHub Pages で公開したときのトップページ）。こちらも外部 CDN を参照しない単一ファイルで、JavaScript は使っていません。

## 印刷

ブラウザで HTML を開き、以下の設定で印刷します。

- 用紙: **A4・横**
- 余白: **なし**（`@page{size:A4 landscape;margin:7mm}` で内側に余白を確保済み）
- **背景のグラフィック: オン**（オフにするとカテゴリの色帯が出ません）

枚数はシートごとに違います。macOS・C言語 が **A4横 4 ページ**、upLaTeX・Node.js が **A4横 5 ページ**、Markdown が **A4横 7 ページ**です。

配布用は `macos_cheatsheet_light.html` と `c_lang_cheatsheet_light.html` と `node_cheatsheet_light.html` と `markdown_cheatsheet_light.html` と `tex_cheatsheet_light.html` を使ってください。`macos_cheatsheet.html` は画面で見るためのダーク版です。

## ページの役割

**macOS**

1. 毎日使う基本操作（基本操作 / アプリ・ウィンドウ・システム / Finder・スクリーンショット）
2. 入力とジェスチャ（日本語入力・キーボード / ブラウザ / トラックパッド / ターミナルのキー操作・パスの読み方）
3. ターミナルのコマンド（基本コマンド / プロセスとポート / Xcode Command Line Tools）
4. 記号とアプリのインストール

**C言語**

1. まず持ち歩く1枚（書き方とコンパイル / 変数・型 / 入力）
2. 書くときに開く（printf の書式 / 演算子と型変換 / 制御構文 / 関数）
3. データを扱うときに開く（ファイル分割 / 配列と文字列 / ポインタとメモリ）
4. 詰まったときに引く（構造体とファイル入出力 / 数の表現・ツール・設計）

**Node.js Webアプリ開発**（Node v26 / npm 11 / Express 5.3 / ejs 7 で動作確認）

1. 環境構築と UNIX コマンド（Homebrew / nodebrew / npm と package.json / ls・cd・ps・kill・lsof）
2. JavaScript の基本文法（変数と型 / 文字列 / 日付 / 条件とループ / C言語との違い / 関数・配列・オブジェクト / 分割代入）
3. 参照とコピー・クラス・非同期処理と Node.js の作法（callback / Promise / async-await / JSON / CommonJS と ES Modules / fs）
4. ファイルと HTTP・Express の組み立て（process / データの保存 / HTTP / fetch / ルーティング / Router / req・res / ミドルウェア）
5. 画面とログイン・トラブル対処（静的ファイル / フォーム / セッション / EJS / 404・エラー処理 / .env / nodemon / よくあるエラー / テスト）

**Markdown**（GitHub Flavored Markdown。GitHub 上の表示を正とし、2026年10月に GitHub の Markdown API と実リポジトリの描画で確認）

1. 基本の書式とリンク（見出し / 文字飾り / 改行と段落 / エスケープ / リスト / リストの中の文章とコード / チェックボックス / 引用・水平線 / コード / リンク / リンクのパス）
2. 画像と表・GitHub の記法・文書を整える記法（画像 / 表 / アラート / 折りたたみ / 絵文字・自動リンク / 数式 / 脚注 / アンカーと目次 / HTML / VS Code / 提出物にする）
3. 提出物の体裁とよくある失敗（文書の作法 / YAML frontmatter / GFM でできないこと / よくある失敗）。途中から Mermaid（H）が始まる
4. Mermaid のフローチャートと共通の設定（ラベル / スタイル / 処理の流れとシステム構成図の例 / 設定・テーマ・コメント / シーケンス図の基本）
5. シーケンス図の例とクラス図（参加者の種類と枠 / ログインの例 / クラスとメンバー / 関係と多重度 / インターフェースの例 / 状態遷移図）
6. 状態遷移図・ER 図・グラフ・ガント（複合状態と分岐 / ER 図 / 多重度 / 円グラフ / 棒・折れ線グラフ / 4象限の図 / ガントチャート）
7. そのほかの図とエラーの直し方（マインドマップ / 年表 / gitGraph / そのほかの図と beta / 書くときのコツ / よくあるエラー / よくある失敗）

各カードは「書き方（左）」と「GitHub での表示（右）」を並べています。

Mermaid は、GitHub の描画器が mermaid **v12.2.0** であることを ```mermaid の中に `info` と書いて確かめ（2026年10月）、載せたコードはすべて mermaid 12.2.0 を GitHub と同じ設定（`theme: default`・`securityLevel: antiscript` など）で動かして描画できることを確認しています。GitHub が Mermaid の版を上げると描き方や書き方が変わることがあるので、版が変わったら確認し直してください。

**upLaTeX**（upLaTeX + dvipdfmx / TeX Live 2024 を想定。文書クラスは jlreq を既定とする）

1. 土台とプリアンブル（土台とコンパイル / 文書クラスとプリアンブル / 文書構造と見出し）
2. 本文を組む（コメントとファイル分割 / 文字装飾・段落・特殊文字 / 箇条書き / 数式）
3. 数式と図表（数式の続き / 図・表）
4. 仕上げと引くための1枚（表の続き / 相互参照・脚注 / 参考文献 / ソースコード / 日本語組版 / トラブル対処 / 自作マクロ）
5. 数学記号の逆引き（記号 → コマンド。ギリシャ文字 / 演算子 / 関係子 / 集合 / 矢印 / 大型演算子 / 論理 / 解析 / 書体 / 入力のコツ）

pdfLaTeX / LuaLaTeX 固有の書き方（`\usepackage[utf8]{inputenc}` など）は意図的に載せていません。収録項目の一覧は `tex_plan.md` にあります。

「まず持ち歩く2枚」は、macOS 版の1ページ目と C言語版の1ページ目です。

## 凡例

両シートで記法を揃えています。

- `★` … まず覚える定番
- グレー文字 … 上級者向け
- `⚠` … 間違えやすい点

## ビルド

**各シートの HTML は生成物です。直接編集しないでください。** 次回のビルドで上書きされます。ただし `tex_cheatsheet_light.html`（upLaTeX シート）と `index.html`（ランディングページ）だけは例外で、生成スクリプトを持たない手書きの HTML です（下の「生成しないファイル」を参照）。

```sh
node build_macos_cheatsheet.js   # macos_cheatsheet.html と macos_cheatsheet_light.html を生成
node build_c_cheatsheet.js       # c_lang_cheatsheet_light.html を生成
node build_node_cheatsheet.js    # node_cheatsheet_light.html を生成
node build_markdown_cheatsheet.js  # markdown_cheatsheet_light.html を生成
```

Node.js の標準モジュール（`fs` / `path`）しか使っていないので、依存関係のインストールは不要です。開発に使った Node は v26.4.0 です。

`macos_cheatsheet.html` と `macos_cheatsheet_light.html` は同じスクリプトから生成され、`<body>` は完全に同一です。違いは `:root` の CSS 変数だけなので、内容を直すとダーク・ライト両方に反映されます。

### 生成しないファイル

次の2つだけは生成スクリプトを持たない手書きの HTML です。ビルドでは上書きされないので、直接編集してください。

- `tex_cheatsheet_light.html` … upLaTeX シート。他シートと同じ CSS の流儀（`.page` / `.head` / `.grid` / `.sec` / `.card`）で書いてありますが、カードは `CARDS` 配列ではなく HTML に直接並べています。
- `index.html` … ランディングページ。

## 内容を変更する

各スクリプトの `CARDS` 配列を編集します（`tex_cheatsheet_light.html` と `index.html` は HTML を直接編集します）。

- カードの追加・削除をしたら、**`SPLIT`（各ページに載せるカード枚数）も更新する**こと。合計がカード数と一致しないとビルドが例外で止まります。
  - macOS: `SPLIT = [12, 10, 6, 11]`
  - C言語: `SPLIT = [11, 15, 17, 12]`
  - Node.js: `SPLIT = [14, 13, 12, 10, 12]`
  - Markdown: `SPLIT = [12, 13, 11, 8, 6, 7, 7]`（p3 の途中から「H Mermaid とフローチャート」が始まり、p4・p5・p6・p7 の先頭はそれぞれ H・I・I・J の「（続き）」）
- 全体の文字サイズは macOS が `FS`（現在 1.16）、C言語が `SCALE`（現在 1.13）、Node.js と Markdown が `SCALE`（現在 1.0）で調整します。C言語版・Node.js 版・Markdown 版は `SCALE=1.10 node build_c_cheatsheet.js` のように環境変数でも渡せます。
- Node.js 版のコード塊は1行 37 桁（全角は約 1.7 桁）を超えると折り返して高さが増えます。長い行は自然な位置で改行してください。
- Markdown 版は本文に `**` や `` ` `` をそのまま載せるため、説明文の独自記法を他のシートと変えています。説明文（`CD` / `CW` / `KV` の説明 / `TB` / `ER` の右側）では **等幅は `⟦…⟧`、強調は `⟪…⟫`** と書きます。`` ` `` と `**` は解釈せず文字のまま出ます。書き方の欄（`EX` の左・`CC`・`KV` のキー・`ER` の左）は一切解釈せず、書いたとおりに表示します。`⟦` `⟪` の閉じ忘れはビルドが例外で止まります。
- Markdown 版の右側（GitHub での表示）は、GitHub の見た目を HTML で再現した固定文字列です。書き方を変えたら表示も手で直してください。
- Mermaid の表示例はインライン SVG で手描きしています（`SVG_FLOW` などの定数。部品は `ND` ノード・`ED` 線・`EL` 矢印のラベル）。配置と配色は mermaid 12.2.0 が GitHub の設定で描いた図に合わせています。Mermaid のコードを変えたら、mermaid.live か GitHub の Preview で描けることを確かめ、SVG も描き直してください。
- Mermaid のカードは大きい（1枚 60〜120mm）ため、1段に2枚入る組み合わせになるよう並べています。カードの順番を変えると段からあふれやすいので、必ず下の方法で計測してください。

### レイアウトの確認を必ず行うこと

**紙面に余裕がほとんどありません。** 1行足しただけで段からあふれます。

- C言語 1ページ目: 余白 **約 5.8mm**（各ページの最小余白は p1 5.8 / p2 19.0 / p3 18.4 / p4 38.1mm）
- upLaTeX 5ページ目: 余白 **約 12.2mm**（各ページの最小余白は p1 18.6 / p2 22.3 / p3 28.1 / p4 27.8 / p5 12.2mm。5ページ化で余裕ができた）
- macOS 1ページ目の第5段: 余白 **約 31.9mm**（各ページの最小余白は p1 31.9 / p2 60.8 / p3 51.9 / p4 32.2mm。4ページ化で余裕ができた）
- Node.js 1ページ目: 余白 **約 8.3mm**（各ページの最小余白は p1 8.3 / p2 8.6 / p3 11.1 / p4 32.4 / p5 21.3mm）
- Markdown 6ページ目: 余白 **約 6.6mm**（各ページの最小余白は p1 18.6 / p2 6.9 / p3 7.1 / p4 9.3 / p5 18.0 / p6 6.6 / p7 16.0mm）

さらに厄介なことに、**PDF のページ数を見るだけでは、あふれを検出できません。** 段から押し出された内容は `overflow:hidden` で見えなくなるため、はみ出していてもページ数は変わりません。

確認するときは、ヘッドレス Chrome の CDP で各段の最下端を `getBoundingClientRect` で実測し、ページ枠に収まっているかを数値で見てください。段数が 5 を超えていないかも併せて確認します。計測スクリプトを書いたら、**わざと行を足してあふれさせ、ちゃんと検出できることを確かめてから**本番の判定に使ってください。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `build_macos_cheatsheet.js` | macOS シートの生成スクリプト（唯一の編集対象） |
| `build_c_cheatsheet.js` | C言語シートの生成スクリプト（唯一の編集対象） |
| `build_node_cheatsheet.js` | Node.js シートの生成スクリプト（唯一の編集対象） |
| `build_markdown_cheatsheet.js` | Markdown シートの生成スクリプト（唯一の編集対象） |
| `index.html` | 全シートへの入口となるランディングページ（手書き） |
| `macos_cheatsheet.html` / `macos_cheatsheet_light.html` | macOS シート（生成物） |
| `c_lang_cheatsheet_light.html` | C言語シート（生成物） |
| `node_cheatsheet_light.html` | Node.js シート（生成物） |
| `markdown_cheatsheet_light.html` | Markdown シート（生成物） |
| `tex_cheatsheet_light.html` | upLaTeX シート（手書き。生成スクリプトは無い） |
| `content_review.md` | 内容精査の記録。誤り・追加候補・削除候補・未解決事項 |
| `c_lang.md` | C言語シートの素材 |
| `c_lang_plan.md` | C言語シートの構成案 |
| `tex_plan.md` | upLaTeX シートの収録内容一覧 |
| `history.md` | 作成の経緯 |

### 使わないスクリプト

`regroup.js` / `add_page2.js` / `add_lesson_plan.js` は、現在とは異なる旧構造の HTML を前提に書かれたものです。**今の HTML に対して実行すると壊れます。** 経緯の記録として残してあるだけなので、実行しないでください。

## 対象環境

macOS 限定です。macOS 26 Tahoe / 27 Golden Gate を想定しています。Linux や Windows での挙動は意図的に載せていません。

本文は Hiragino Sans を前提に字詰めを調整しています。このフォントが無い環境で開くと、行の折り返しが変わって段からあふれることがあります。
