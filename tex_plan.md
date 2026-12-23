# upLaTeX チートシート 収録内容一覧（tex_plan.md）

対象: **upLaTeX + dvipdfmx**（TeX Live 2024 / e-upTeX）。
紙面: A4 横 5 ページ、白背景＋カテゴリ色の枠・見出し。
この一覧がそのまま `tex_cheatsheet.html` のカード群になる。各項目は「見出し / コマンド例 / 一言説明」の3点セット。

> 注意: pdfLaTeX / LuaLaTeX 固有の書き方（`\usepackage[utf8]{inputenc}` など）は意図的に排除している。
> upLaTeX のソースは UTF-8 がそのまま通るため `inputenc` は不要。

## カテゴリと色（凡例）

| 記号 | カテゴリ | 色 |
|---|---|---|
| A | 土台とコンパイル | 濃青 |
| B | 文書クラスとプリアンブル | 紫 |
| C | 文書構造と見出し | 緑 |
| D | 文字装飾・段落・特殊文字 | 琥珀 |
| E | 箇条書き | オリーブ |
| F | 数式 | 赤 |
| G | 図・表 | 橙 |
| H | 参照・文献・コード・日本語・トラブル | ティール |
| I | 数学記号の入力（逆引き） | マゼンタ |

---

## A. 土台とコンパイル（濃青）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| A1 | コンパイル手順 | `uplatex main.tex` → `dvipdfmx main.dvi` | DVI 経由の2段。`-kanji=utf8` は既定なので省略可 |
| A2 | latexmk 設定例 ~/.latexmkrc | `$latex='uplatex -synctex=1 -halt-on-error %O %S';`<br>`$bibtex='upbibtex %O %B';`<br>`$dvipdf='dvipdfmx %O -o %D %S';`<br>`$makeindex='upmendex %O -o %D %S';`<br>`$pdf_mode=3;` | uplatex 用の設定。`$pdf_mode=3` が「DVI→PDF を dvipdfmx で」の意味 |
| A3 | よく使うオプション | `-halt-on-error` `-interaction=nonstopmode` `-synctex=1` | 最初のエラーで停止／対話せず最後まで／エディタとの相互ジャンプ |
| A4 | コンパイル回数 | `latexmk main.tex` | 相互参照・目次は 2 回以上必要。latexmk が自動で回数を判断する |
| A5 | 中間ファイル掃除 | `latexmk -c` / `latexmk -C` | `-c` は aux/log など中間物のみ、`-C` は生成 PDF も消す |

**計 5 項目**

---

## B. 文書クラスとプリアンブル（紫）

### クラス（jlreq を既定とする）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| B1 | 文書の体裁 [jlreq] ★推奨 | `\documentclass[uplatex,dvipdfmx,paper=a4,fontsize=11pt]{jlreq}`<br>主要オプション: `paper=` `fontsize=` `line_length=` `number_of_lines=` `tate` | **本シートの既定クラス。** JLReq（日本語組版処理の要件）準拠で、版面を字数・行数で直接指定できる |
| B2 | 行送り・字詰めの指定 | `\documentclass[…,line_length=40zw,number_of_lines=35,baselineskip=20pt]{jlreq}`<br>`\usepackage{setspace}` `\onehalfspacing` `\doublespacing` | 「40 字 × 35 行」「1.5 行送り」といった指定はここで合わせる。jlreq は版面を字数・行数で直接指定でき、`baselineskip` が行送り。setspace はクラスを選ばない |
| B3 | 他の選択肢 [jsarticle / ujarticle] | `\documentclass[uplatex,dvipdfmx,a4paper,11pt]{jsarticle}`<br>`\documentclass[dvipdfmx,a4paper]{ujarticle}` | 他人のテンプレートを読むとき用。jsarticle は長年の定番。`uj*` 系（`ujreport` / `ujbook` / `utarticle`）は upLaTeX 専用なので、クラスオプションの `uplatex` は書かなくてよい（コンパイルは `uplatex` コマンドのまま） |
| B4 | クラスオプション | `twocolumn` `titlepage` `landscape` `draft` `fleqn` `leqno` | 2段組／表題別ページ／横置き／下書き（画像を枠だけに）／数式左寄せ／式番号左 |
| B5 | dvipdfmx はクラスへ | `\documentclass[uplatex,dvipdfmx,...]{jlreq}` | クラスに書くと graphicx/xcolor/hyperref へ伝播し、ドライバ不一致事故を防ぐ |
| B6 | パッケージの読み込み順 | `\usepackage{graphicx,xcolor}`<br>`\usepackage{amsmath,amssymb}`<br>…<br>`\usepackage{hyperref}`（原則いちばん最後）<br>`\usepackage{pxjahyper}`（その直後） | `hyperref` は他の多くの命令を上書きするため最後。`pxjahyper` はその後でないと効かない |

### 定番パッケージ（1 カード = 1 パッケージ／見出しは「用途 [名前]」形式）

| # | 見出し（用途 [パッケージ名]） | コマンド例 | 一言説明 |
|---|---|---|---|
| B7 | 画像の読み込み [graphicx] | `\usepackage{graphicx}` | `\includegraphics` を使うため。ドライバはクラスオプションから継承 |
| B8 | 色付け [xcolor] | `\usepackage{xcolor}` | `\textcolor{red}{…}` `\colorbox` など色付け |
| B9 | 用紙サイズ・余白 [geometry] | `\usepackage[margin=25mm]{geometry}` | 用紙余白をまとめて指定 |
| B10 | 数式の拡張 [amsmath / amssymb] | `\usepackage{amsmath,amssymb}` | `align` `cases` などの数式環境と追加記号。数式を書くなら必須 |
| B11 | 数式の太字 [bm] | `\usepackage{bm}` | 数式の太字斜体 `\bm{x}`（ベクトル表記） |
| B12 | リンク・しおり [hyperref + pxjahyper] | `\usepackage{hyperref}`<br>`\usepackage{pxjahyper}` | PDF のリンク・しおり。`pxjahyper` が和文しおりの文字化けを防ぐ |
| B13 | リンクの見た目 [hyperref] | `\hypersetup{hidelinks, pdftitle={題名}, pdfauthor={著者}}`<br>`colorlinks=true, linkcolor=blue` | 既定では赤い枠が付き、そのまま印刷に出る。提出用の PDF は `hidelinks`、画面で読ませるなら `colorlinks`。`pdftitle` などは PDF の文書情報になる |
| B14 | URL の折り返し [url] | `\usepackage{url}` | `\url{https://…}` を折り返し付きで組む |
| B15 | 欧文フォントを変える | `\usepackage{newtxtext,newtxmath}`（Times 系）<br>`\usepackage{lmodern}` | 指定が無ければ既定（Computer Modern）のままでよい。数式も揃えるなら `newtxmath` まで。和文フォントは dvipdfmx 側の設定で決まる |
| B16 | 段組 [multicol] | `\usepackage{multicol}`<br>`\begin{multicols}{2} … \end{multicols}` | 文書全体なら `twocolumn` クラスオプション。multicol は途中の一部だけ段組にでき、段の高さも自動で揃う |
| B17 | その他の定番パッケージ（一覧） | `booktabs` `multirow` `array` `tabularx` `enumitem`<br>`caption` `subcaption` `listings` `jvlisting` `siunitx` `cleveref` `otf` | `\usepackage` で読むだけの定番。使い方は E / F / G / H の各カードを参照 |

**計 17 項目**

---

## C. 文書構造と見出し（緑）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| C1 | 表題 | `\title{題名}` `\author{著者}` `\date{\today}`<br>`\maketitle` | `\date{}` を空にすると日付なし。`\maketitle` は `\begin{document}` の直後 |
| C2 | 概要 | `\begin{abstract} … \end{abstract}` | 要旨。jsarticle では表題直後に置く |
| C3 | 目次・図表目次 | `\tableofcontents` `\listoffigures` `\listoftables` | 反映には 2 回コンパイルが必要 |
| C4 | 見出し階層 | `\part` `\chapter` `\section` `\subsection`<br>`\subsubsection` `\paragraph` | `\chapter` は book / report 系のみ（article にはない） |
| C5 | 見出しの体裁を変える [jlreq] | `\ModifyHeading{section}{font={\sffamily\Large\bfseries}, format={#1 #2}, after_space=1zw}` | jlreq 専用。`#1` が番号、`#2` が見出し名。書体・並べ方・前後の空きを指定する。jsarticle 系なら titlesec |
| C6 | 番号なし見出し | `\section*{謝辞}` | 番号を振らず目次にも載せない |
| C7 | 目次用の短い見出し | `\section[短い名]{本文に出る長い見出し}` | 目次・柱には `[ ]` の方が使われる |
| C8 | 付録 | `\appendix` | 以降の `\section` 番号が A, B, C… になる |
| C9 | 改ページ | `\newpage` / `\clearpage` | `\clearpage` は未出力の図表を吐き出してから改ページ |
| C10 | ページ番号と柱 | `\pagestyle{plain}` `\thispagestyle{empty}`<br>`\pagenumbering{roman}` `\setcounter{page}{1}` | 表紙や目次で使う。`\pagestyle{headings}` で柱（ヘッダ）が出る。細かく作り込むなら fancyhdr |
| C11 | 番号・目次の深さ | `\setcounter{secnumdepth}{3}`<br>`\setcounter{tocdepth}{2}` | 何段目の見出しまで番号を振るか／目次に載せるか |
| C12 | コメント | `% 行まるごとのコメント`<br>`ab%` / `cd` → 「abcd」 | `%` 以降は行末まで無視される。行末の `%` は改行由来の余計な空白を消すのに使う |
| C13 | ファイルを分けて書く | `\input{setting}`（そのまま流す）<br>`\include{chap1}`（改ページ付き）<br>`\includeonly{chap2}`（一部だけ組む） | 長い文書は章ごとのファイルに分ける。引数は拡張子なし。`\include` は章の単位向き。`\includeonly` の間も、他の章のページ番号と相互参照は `.aux` から保たれる |

**計 13 項目**

---

## D. 文字装飾・段落・特殊文字（琥珀）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| D1 | 欧文書体（命令形） | `\textbf{}` `\textit{}` `\texttt{}` `\textsf{}`<br>`\textrm{}` `\textsc{}` `\emph{}` `\underline{}` | 太字／斜体／等幅／サンセリフ／ローマン／スモールキャップ／強調／下線 |
| D2 | 和文書体 | `\textgt{ゴシック}` / `\textmc{明朝}` | upLaTeX の和文専用。jsarticle では `\textbf` でも和文がゴシックになる |
| D3 | 文字サイズ | `\tiny` `\scriptsize` `\footnotesize` `\small`<br>`\normalsize` `\large` `\Large` `\LARGE` `\huge` `\Huge` | 宣言形。`{\small 小さい文字}` のように使う |
| D4 | 改行・段落 | 空行 = 段落／`\\` / `\\[5mm]` / `\par` | `\\` は段落を変えずに改行。空行での段落分けが基本 |
| D5 | 字下げ・余白 | `\noindent` `\parindent=0pt` `\parskip=1em`<br>`\vspace{1em}` `\vspace*{}` `\hspace{1em}` | `\vspace*` はページ先頭でも消えない縦空き |
| D6 | 細かい空白量 | `\,` `\:` `\;` `\!` `\quad` `\qquad` `~` | 順に 1/6em・2/9em・5/18em・負・1em・2em・改行禁止スペース |
| D7 | 詰め物（伸びる空白） | `\hfill` `\vfill` `\dotfill` `\hrulefill` | 行内・ページ内の残りを埋める。目次風の点線や罫線に |
| D8 | 揃え・引用 | `\centering` / `center` `flushleft` `flushright` 環境<br>`quote` `quotation` | `\centering` は宣言形（環境より余計な空きが出ない）、引用は quote 系 |
| D9 | そのまま打てない 10 文字 | # `\#` $ `\$` % `\%` & `\&` _ `\_` { `\{` } `\}` ~ `\textasciitilde` ^ `\textasciicircum` \ `\textbackslash` | この 10 文字は打つと別の意味になる。`\` は `\\` ではなく `\textbackslash`（`\\` は改行） |
| D10 | `\ ~ ^` は本文と数式で違う | 本文 `\textbackslash` `\textasciitilde` `\textasciicircum`<br>数式 `\backslash` `\sim` `\hat{x}` | 数式モードでは別の命令。`\verb\|\ ~ ^\|` ならどちらでもそのまま出せる |
| D11 | `% _ &` の落とし穴 | `50\%` … 行末の `%` から後ろはコメント<br>`file\_name.txt`<br>`A \& B` … 表の中の `&` は列区切り | `%` のエスケープ漏れはその行の残りが消えるだけでエラーにならず気づきにくい |
| D12 | ファイル名・URL・パス | `\url{https://example.com/a_b~c}`<br>`\path{~/work/data_1.csv}`<br>`\verb\|data_1.csv\|` | url パッケージ。`_ ~ # %` を含む文字列をエスケープせず書ける。`\verb` の区切りは `{ }` 以外の記号 |
| D13 | 引用符とダッシュ | ``` `シングル' ``` ``` ``ダブル'' ```<br>`-` `--` `---` | 欧文の引用符は開きがバッククォート。`"` 直打ちは使わない。`-` は語をつなぐハイフン、`--` は範囲（en ダッシュ）、`---` は文中の挿入（em ダッシュ） |
| D14 | 本文で使う記号 | \| `\textbar` < `\textless` > `\textgreater` • `\textbullet` … `\ldots` § `\S` ¶ `\P` † `\dag` ‡ `\ddag` © `\copyright` ® `\textregistered` ™ `\texttrademark` ° `\textdegree` ± `\textpm` × `\texttimes` ÷ `\textdiv` € `\texteuro` ¥ `\textyen` ‰ `\textperthousand` | 数式モードに入らずに出せる。± × ÷ は数式なら `\pm` `\times` `\div` |
| D15 | アクセント付きの欧文字 | `é ü ñ ç ß`（そのまま書ける）<br>`\'e` `\"u` `\~n` `\c{c}` `\ss` | upLaTeX は UTF-8 がそのまま通る。コマンド形は古い環境やログを読むときの保険 |
| D16 | 行頭の `[ ]` に注意 | `\\ [注] 本文` … `[注]` が `\\` のオプション扱い<br>`\\ {[}注{]} 本文` … `{ }` で囲めば文字として出る<br>`\item[{[注]}]` | `\\` や `\item` の直後の `[ ]` はオプションと解釈される。文字として出したい `[ ]` は `{ }` で囲む |
| D17 | 全角文字の落とし穴 | `全角スペース　全角英数ＡＢＣ`<br>`〜（U+301C / U+FF5E）` `−（U+2212）` | 和文の中では見分けにくいが、妙な空き・数式のエラー・コードの不一致の原因になる |

**計 17 項目**

---

## E. 箇条書き（オリーブ）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| E1 | 3 つの基本環境 | `itemize`（記号）/ `enumerate`（番号）/ `description`（語句） | `\begin{itemize} \item … \end{itemize}` |
| E2 | 項目とラベル | `\item 本文` / `\item[→] 本文`<br>`\item[用語] 説明`（description） | `[ ]` でラベルを上書き |
| E3 | ネスト | `\begin{itemize}` の中にもう一度 `\begin{itemize}` | 入れ子は 4 段階まで。記号・番号は段ごとに自動で変化（• – * · / 1. (a) i. A.） |
| E4 | enumitem で書式指定 | `\begin{enumerate}[label=(\arabic*),`<br>`leftmargin=*, itemsep=0pt, topsep=0pt]` | ラベル書式と上下左右の空きをその場で指定 |
| E5 | ラベル書式 | `label=\alph*` `label=\Roman*` `label=\arabic*` | a,b,c / I,II,III / 1,2,3。`*` がカウンタの位置 |
| E6 | 余白を詰める | `nosep` / `noitemsep` | `nosep` は項目間と前後の空きを全部ゼロに |
| E7 | 文書全体の既定を変える | `\setlist[itemize]{nosep, leftmargin=1.5em}`<br>`\setlist[enumerate,1]{label=(\arabic*)}` | プリアンブルで一括設定。`[環境,階層]` で対象を絞れる |
| E8 | 番号の継続 | `\begin{enumerate}[resume]` | 中断した番号の続きから再開する |

**計 8 項目**

---

## F. 数式（赤）※ 紙面を最も大きく取る

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| F1 | インライン数式 | `$x^2+y^2=z^2$` / `\(x+y\)` | 本文中に埋め込む。`$$…$$` は使わない（LaTeX では非推奨） |
| F2 | ディスプレイ数式 | `\[ E = mc^2 \]` | 別行立て。番号が要らないときの基本形 |
| F3 | 番号付き数式 | `\begin{equation}\label{eq:x} … \end{equation}`<br>`equation*` は番号なし | `*` 付きは amsmath が必要 |
| F4 | 番号の制御 | `\tag{A.1}` / `\notag` / `\nonumber` | 任意の式番号を付ける／その行だけ番号を消す |
| F5 | 式番号を節ごとに | `\numberwithin{equation}{section}`<br>`\numberwithin{figure}{section}` | amsmath。`(2.3)` のように「節.通し番号」になる。章のある文書なら `{chapter}` |
| F6 | 複数行（揃える） | `\begin{align} a &= b \\ &= c \end{align}` | `&` の位置で縦に揃う。`align*` は番号なし |
| F7 | 複数行（その他） | `gather`（中央揃え）/ `multline`（長い式を分割）<br>`split`（1 つの番号で複数行）/ `aligned`（部分揃え） | `split` `aligned` は `equation` の中に入れて使う |
| F8 | 場合分け | `\begin{cases} 1 & (x>0) \\ 0 & (x\le 0) \end{cases}` | 左の大括弧付き。`\begin{equation}` の中に入れる |
| F9 | 分数・根号 | `\frac{a}{b}` `\dfrac{a}{b}` `\tfrac{a}{b}`<br>`\sqrt{x}` `\sqrt[3]{x}` | `\dfrac` は常にディスプレイ寸法、`\tfrac` は常に小さく |
| F10 | 添字 | `x^{2}` `a_{ij}` `x_i^2` `{}^{t}\!A` | 2 文字以上の添字は必ず `{ }` で囲む |
| F11 | 大型演算子 | `\sum_{i=1}^{n}` `\prod_{i=1}^{n}` `\int_a^b`<br>`\iint` `\oint` `\lim_{x\to 0}` `\max_{i}` | インラインでは上下に付かない。`\limits` で強制できる |
| F12 | 括弧の自動伸縮 | `\left( … \right)` `\left\{ … \right.`<br>`\bigl \Bigl \biggl \Biggl` | `\right.` は閉じ括弧なし。手動サイズは `\bigl` 系 |
| F13 | 括弧・絶対値の種類 | `\langle x \rangle` `\lvert x \rvert`<br>`\lVert x \rVert` `\lfloor \rfloor \lceil \rceil` | 山括弧／絶対値／ノルム／床・天井 |
| F14 | 関数名（立体） | `\sin \cos \tan \log \ln \exp`<br>`\max \min \arg \det \dim \gcd` | 用意されていない関数名は `\operatorname{sgn}` のように自分で作る。立体で組まれ、前後の空きも関数名として扱われる |
| F15 | 演算子・関係子 | `\cdot \times \div \pm \mp \leq \geq \neq \approx`<br>`\simeq \equiv \sim \propto \ll \gg \in \notin`<br>`\subset \subseteq \cup \cap \setminus \emptyset`<br>`\forall \exists \neg \land \lor \infty \partial \nabla`<br>`\to \mapsto \Rightarrow \Leftrightarrow \therefore` | 1 カードにミニグリッドでまとめる |
| F16 | ギリシャ文字（小文字） | `\alpha \beta \gamma \delta \epsilon \varepsilon \zeta`<br>`\eta \theta \vartheta \iota \kappa \lambda \mu \nu \xi`<br>`\pi \rho \sigma \tau \upsilon \phi \varphi \chi \psi \omega` | o（オミクロン）はラテン文字の `o` を使う |
| F17 | ギリシャ文字（大文字） | `\Gamma \Delta \Theta \Lambda \Xi \Pi`<br>`\Sigma \Upsilon \Phi \Psi \Omega` | 大文字は既定で立体。斜体にするなら `\varGamma` 系（amsmath） |
| F18 | アクセント | `\hat{x}` `\bar{x}` `\vec{x}` `\dot{x}` `\ddot{x}` `\tilde{x}`<br>`\overline{AB}` `\underline{x}` `\overrightarrow{AB}`<br>`\widehat{ABC}` `\widetilde{ABC}` | 2 文字以上には `\wide…` / `\over…` 系を使う |
| F19 | 数式内の書体 | `\mathrm{d}` `\mathbf{A}` `\bm{x}` `\mathit{}`<br>`\mathcal{F}` `\mathbb{R}` `\mathsf{}` | 単位や微分の d は立体 `\mathrm`、ベクトル太字は `\bm` |
| F20 | 数式内の日本語 | `\text{ただし }x>0` | `\text{}` は amsmath。数式中に和文を直書きしない |
| F21 | 行列 | `pmatrix`( ) `bmatrix`[ ] `vmatrix`\| \|<br>`Vmatrix`‖ ‖ `matrix`(括弧なし) `array` | `array` は列指定が要る。他は amsmath で括弧付き |
| F22 | 行列の省略記号 | `\cdots` `\vdots` `\ddots` `\dots` | 横／縦／斜めの三点。文脈任せなら `\dots` |
| F23 | 数式内の空き | `\,`（細） `\quad` `\qquad` `\!`（負） | 記号の詰まり具合を手で微調整する |
| F24 | 単位（siunitx v3） | `\num{1.2e3}` `\unit{\kilo\gram}`<br>`\qty{9.8}{\meter\per\second\squared}`<br>`\qtyrange{10}{20}{\celsius}`<br>`\sisetup{range-phrase={〜}}` | 数値と単位の間を自動で正しく空ける。旧 `\SI` `\si` も互換で動くが新記法を推奨。`\qtyrange` の区切りは既定が英語の to なので、和文では `range-phrase` を指定する |

**計 24 項目**

---

## G. 図・表（橙）

見出しの `[図]` は図だけ、`[表]` は表だけに関わるカード。両方に関わるもの（G2 配置指定 / G4 幅の基準 / G9 キャプションの位置）は無印。

### 図

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| G1 | [図] 図の基本形 | `\begin{figure}[htbp]`<br>`\centering`<br>`\includegraphics[width=0.8\linewidth]{fig.pdf}`<br>`\caption{説明}\label{fig:x}`<br>`\end{figure}` | `\label` は必ず `\caption` の後に置く |
| G2 | 配置指定 | `h`（ここ）`t`（上）`b`（下）`p`（独立ページ）`!`（制約緩和） | `[H]`（絶対ここ）は `float` パッケージが必要 |
| G3 | 図表が思った位置に出ない | `\usepackage{float}` + `[H]` / `\usepackage{placeins}` + `\FloatBarrier` / `\clearpage` | figure / table は「浮動体」で、収まる場所まで後ろへ流れる。`[H]` はその場に固定、`\FloatBarrier` はここより後ろへ流さない |
| G4 | [図] includegraphics オプション | `width=` `height=` `scale=` `angle=`<br>`trim=10 20 10 20, clip` `keepaspectratio` | `trim` は左下右上の順に切り取り。`clip` を付けないと効かない |
| G5 | 幅の基準 | `\linewidth` `\textwidth` `\columnwidth` | 2 段組や minipage の中では `\linewidth` が安全 |
| G6 | [図] 画像の探索パス | `\graphicspath{{./figs/}}` | 末尾のスラッシュと二重波括弧に注意 |
| G7 | [図] dvipdfmx で使える画像 | PDF / EPS / JPEG / PNG | ベクタは PDF 推奨。拡張子は省略しても良い |
| G8 | [図] 図を横に並べる | `\begin{subfigure}{0.48\linewidth}`<br>`… \subcaption{(a)}\label{fig:a}`<br>`\end{subfigure}` | `subcaption` パッケージ。参照は `\subref{fig:a}` |
| G9 | キャプションの位置 | 図 = `\includegraphics` の**下**<br>表 = `tabular` の**上** | 和文の組版作法。`\caption` を書く位置で決まる |

### 表

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| G10 | [表] 表の基本形 | `\begin{table}[htbp]`<br>`\centering`<br>`\caption{説明}\label{tab:x}`<br>`\begin{tabular}{lcr} … \end{tabular}`<br>`\end{table}` | `table` が浮動体、`tabular` が中身。キャプションは先に書く |
| G11 | [表] 列指定 | `l` `c` `r` `p{30mm}` `\|` `@{}` `*{3}{c}` | 左／中央／右／折り返し幅指定／縦罫線／列間の空き指定／繰り返し |
| G12 | [表] セルと行 | `A & B & C \\` | `&` で列区切り、`\\` で行末 |
| G13 | [表] 罫線（標準） | `\hline` / `\cline{2-3}` | 全幅の横罫／2〜3 列目だけの横罫 |
| G14 | [表] 罫線（booktabs） | `\toprule` `\midrule` `\bottomrule` `\cmidrule{2-3}` | 太さが整った 3 本線。**縦罫線は使わない**のが作法 |
| G15 | [表] セルの結合 | `\multicolumn{2}{c}{見出し}`<br>`\multirow{2}{*}{縦結合}` | 横結合は標準、縦結合は `multirow` パッケージ |
| G16 | [表] 幅を指定する表 | `\begin{tabularx}{\linewidth}{lXr}`<br>`… \end{tabularx}` | `X` 列が残り幅を自動で吸収する |
| G17 | [表] ページをまたぐ表 [longtable] | `\begin{longtable}{lcr}` … `\endfirsthead` / `\endhead` / `\endfoot` … `\end{longtable}` | table 環境には入れない（浮動体ではない）。`\endfirsthead` と `\endhead` で各ページの見出しを繰り返す。幅も自動にしたいなら ltablex |
| G18 | [表] 数値を小数点で揃える | `\begin{tabular}{l S[table-format=2.3]}`<br>`試料 & {質量 [g]} \\`<br>`A & 12.345 \\  B & 7.2 \\`<br>`\end{tabular}` | siunitx の `S` 列。見出しは `{ }` で囲んで数値解釈を止める。`table-format` で整数部・小数部の桁を指定 |

**計 18 項目**

---

## H. 参照・文献・コード・日本語・トラブル（ティール）

### 相互参照・脚注

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| H1 | ラベルと参照 | `\label{sec:x}` → `\ref{sec:x}`<br>`\eqref{eq:x}` `\pageref{}` `\autoref{}` | `\eqref` は括弧付きの式番号、`\autoref` は「図 3」のように種別付き |
| H2 | ラベル命名の作法 | `sec:` `fig:` `tab:` `eq:` | 接頭辞で種別が分かるようにする |
| H3 | 種別付きで参照する [cleveref] | `\usepackage{cleveref}`（hyperref の後）<br>`\crefname{equation}{式}{式}`<br>`\crefname{figure}{図}{図}`<br>`\crefname{table}{表}{表}`<br>`\creflabelformat{equation}{(#2#1#3)}`<br>`\cref{eq:x}` → 式 (2) | `\ref` と違い「図 3」「式 (2)」のように種別ごと出す。和文では種別ごとに `\crefname` を定義する。定義を忘れた種別は `eq. (1)` のように英語で出る |
| H4 | 参照が ?? になる | もう一度コンパイルする | 1 回目は `.aux` に書き出すだけ。`latexmk` なら自動 |
| H5 | 脚注 | `\footnote{注}`<br>`\footnotemark` + `\footnotetext{注}` | 表や minipage の中では後者に分けると確実 |

### 参考文献

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| H6 | BibTeX | `\bibliographystyle{junsrt}`<br>`\bibliography{ref}` | 処理は **`upbibtex`**（`bibtex` や `pbibtex` ではない） |
| H7 | 日本語向け文献スタイル | `junsrt`（引用順）`jplain` `jalpha` `jabbrv` | `junsrt` は出現順に番号を振る。和文論文で最も使われる |
| H8 | natbib | `\usepackage{natbib}`<br>`\citep{key}` `\citet{key}` | 括弧付き引用／著者名を本文に出す引用 |
| H9 | 索引 | `\usepackage{makeidx}` `\makeindex`<br>`\index{項目}` `\printindex` | 処理は **`upmendex`**（日本語索引の読み仮名に対応） |

### ソースコード

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| H10 | そのまま出す（インライン） | `\verb\|printf("%d", n);\|` | 区切り文字は中身に出てこない記号なら何でも良い |
| H11 | そのまま出す（ブロック） | `\begin{verbatim} … \end{verbatim}` | 整形なしで等幅出力。中で命令は効かない |
| H12 | listings の設定 | `\lstset{basicstyle=\ttfamily\small,`<br>`frame=single, numbers=left,`<br>`breaklines=true, language=C}` | 枠・行番号・自動折り返し・言語指定 |
| H13 | listings の使用 | `\begin{lstlisting} … \end{lstlisting}`<br>`\lstinputlisting{code.c}` | 直書きと外部ファイル読み込み |
| H14 | 日本語を含むコード | `\usepackage{jvlisting}` | `listings` 単体では和文が化ける。`jvlisting` は jlisting の後継 |

### 日本語組版

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| H15 | 文字コード | `\usepackage[utf8]{inputenc}` ← 不要<br>`\usepackage[T1]{fontenc}` ← 不要 | upLaTeX は内部 Unicode で UTF-8 がそのまま通る。この 2 行は pdfLaTeX 用で、書かなくてよい（TeX Live 2024 では書いても通るが、意味が無く事故のもと） |
| H16 | 和欧文間の空き | `\xkanjiskip=.25zw plus 1pt minus 1pt`<br>`\kanjiskip=0pt plus .1zw` | 和文と欧文の間／和文同士の間の空き。`\inhibitglue` で局所的に抑止。`zw` は全角幅の単位（`\zw` という命令は無い） |
| H17 | ルビ | `\usepackage{pxrubrica}`<br>`\ruby{漢字}{かん\|じ}`（モノルビ）<br>`\ruby[g]{漢字}{かんじ}`（グループルビ） | ルビ側を `\|` で区切って各文字に対応させる。`[g]` は全体に 1 つ |
| H18 | 縦書き | `\documentclass[uplatex,dvipdfmx,tate,paper=a4]{jlreq}`<br>`\tate` / `\yoko` | jlreq は `tate` オプションで縦組（旧来のクラスなら `utarticle`）。`\tate` `\yoko` での切替はページ先頭か箱の中（`plext` の `\parbox<t>{}`）でのみ可 |
| H19 | 多ウェイト和文 | `\usepackage[deluxe]{otf}`<br>`\ajMaru{1}` `\ajKakko{1}` `\UTF{9DD7}` `\CID{1481}` | 細字・中字・太字を使い分けられる。`\aj…` 系で丸数字・括弧数字、`\UTF` `\CID` で異体字。（`\ajLabel` は引数の取り方が特殊なので `\ajMaru` 系を推奨） |

### トラブルシューティング

| # | 症状 | 対処 | 一言説明 |
|---|---|---|---|
| H20 | Overfull \hbox | `\sloppy` / `\-` / `\raggedright` | 行が右にはみ出す。単語間を緩める／分割位置を教える／右を揃えない |
| H21 | Undefined control sequence | パッケージの読み込み漏れ・綴り間違い | ログの行番号の直前を見る |
| H22 | パッケージが見つからない | ``! LaTeX Error: File `xxx.sty' not found.``<br>`kpsewhich xxx.sty` / `sudo tlmgr install xxx` | TeX Live Manager で足りないパッケージを入れる。`.sty` 名とパッケージ名が違うことがある（jvlisting など）。共用環境では管理者に依頼する |
| H23 | 目次・図表番号が古い | `latexmk main.tex` | 目次やページ番号は 2〜3 回回さないと揃わない。`latexmk` が必要回数を判断する |
| H24 | 画像が出ない・ずれる | `dvipdfmx` オプション不一致／BB 不足 | ドライバをクラスオプションで統一、`extractbb` で `.xbb` を作る |
| H25 | しおりが文字化け | `\usepackage{pxjahyper}` を `hyperref` の後に | upLaTeX + hyperref + dvipdfmx の定番対策 |
| H26 | 提出前にフォント埋め込み確認 | `pdffonts main.pdf` | `emb` 列がすべて `yes` なら埋め込み済み。`no` があると提出先の環境で和文が出ない・別の字になる |
| H27 | .aux 破損・原因不明のエラー | `latexmk -C` 後に再コンパイル | 中間ファイルを全部消してやり直す |

### 自作マクロ（最小限）

| # | 見出し | コマンド例 | 一言説明 |
|---|---|---|---|
| H28 | 引数なしマクロ | `\newcommand{\R}{\mathbb{R}}` | 既存の名前と衝突するとエラーになる |
| H29 | 引数付きマクロ | `\newcommand{\abs}[1]{\left\|#1\right\|}` | `[1]` が引数の個数、`#1` が 1 番目の引数 |
| H30 | 環境を自作する | `\newenvironment{point}[1]{\begin{quote}\textgt{#1}\par}{\end{quote}}` | `{開始時}{終了時}` の 2 つを書く。`#1` が使えるのは開始側だけ。既存環境の上書きは `\renewenvironment` |
| H31 | 再定義と演算子定義 | `\renewcommand{\labelitemi}{\textbullet}`<br>`\DeclareMathOperator{\argmax}{arg\,max}` | 既存命令の上書き／立体の新しい数式演算子 |

**計 31 項目**

---

## I. 数学記号の入力（マゼンタ）※ 5 ページ目の逆引き

記号から引くページ。`\usepackage{amsmath,amssymb}` を前提とし、amssymb が要る記号には ★ を付けている。

| # | 見出し | 記号 → コマンド | 一言説明 |
|---|---|---|---|
| I1 | このページの読み方 | `記号 → 入力するコマンド` `★ … amssymb が必要` | \usepackage{amsmath,amssymb} が前提。記号は $…$ か別行立ての数式の中でのみ使える |
| I2 | ギリシャ文字（小文字） | α `\alpha` β `\beta` γ `\gamma` δ `\delta` ϵ `\epsilon` ε `\varepsilon` ζ `\zeta` η `\eta` θ `\theta` ϑ `\vartheta` ι `\iota` κ `\kappa` λ `\lambda` μ `\mu` ν `\nu` ξ `\xi` π `\pi` ϖ `\varpi` ρ `\rho` ϱ `\varrho` σ `\sigma` ς `\varsigma` τ `\tau` υ `\upsilon` ϕ `\phi` φ `\varphi` χ `\chi` ψ `\psi` ω `\omega` | o（オミクロン）はラテン文字の o をそのまま書く |
| I3 | ギリシャ文字（大文字） | Γ `\Gamma` Δ `\Delta` Θ `\Theta` Λ `\Lambda` Ξ `\Xi` Π `\Pi` Σ `\Sigma` Υ `\Upsilon` Φ `\Phi` Ψ `\Psi` Ω `\Omega` | A B E… はラテン大文字で代用。斜体にするなら \varGamma 系（amsmath） |
| I4 | 四則・二項演算子 | ± `\pm` ∓ `\mp` × `\times` ÷ `\div` ⋅ `\cdot` ∗ `\ast` ⋆ `\star` ∘ `\circ` ∙ `\bullet` ⊕ `\oplus` ⊖ `\ominus` ⊗ `\otimes` ⊘ `\oslash` ⊙ `\odot` † `\dagger` ‡ `\ddagger` ∪ `\cup` ∩ `\cap` ∨ `\vee` ∧ `\wedge` ∖ `\setminus` ⊎ `\uplus` ⊔ `\sqcup` ⊓ `\sqcap` | 掛け算の点は \cdot。全角の ＋ − × ÷ は数式に書かない |
| I5 | 関係子（大小・等号） | ≠ `\neq` ≤ `\leq` ≥ `\geq` ≪ `\ll` ≫ `\gg` ≡ `\equiv` ≈ `\approx` ≅ `\cong` ≃ `\simeq` ∼ `\sim` ≍ `\asymp` ∝ `\propto` ≐ `\doteq` ≺ `\prec` ≻ `\succ` ≼ `\preceq` ≽ `\succeq` ⊥ `\perp` ∥ `\parallel` | 不等号は <  > をそのまま打てる。≤ ≥ はコマンドが要る |
| I6 | 和文の教科書で使う記号 | ≦ `\leqq★` ≧ `\geqq★` ≒ `\fallingdotseq★` ∴ `\therefore★` ∵ `\because★` ∠ `\angle` ⊥ `\perp` ∥ `\parallel` △ `\triangle` ∽ `\backsim★` ≡ `\equiv` ° `^\circ` | 日本の教科書の ≦ ≧ は \leqq \geqq（★は amssymb）。合同は \equiv、相似は \backsim |
| I7 | 集合 | ∈ `\in` ∉ `\notin` ∋ `\ni` ⊂ `\subset` ⊃ `\supset` ⊆ `\subseteq` ⊇ `\supseteq` ⊊ `\subsetneq★` ∅ `\emptyset` ∅ `\varnothing★` ℕ `\mathbb{N}★` ℤ `\mathbb{Z}★` ℚ `\mathbb{Q}★` ℝ `\mathbb{R}★` ℂ `\mathbb{C}★` | 数の集合は \mathbb（amssymb）。空集合は丸い \varnothing の方が読みやすい |
| I8 | 否定（斜線付き） | ≠ `\neq` ∉ `\notin` ≰ `\nleq★` ≱ `\ngeq★` ∤ `\nmid★` ⊄ `\nsubseteq★` ∄ `\nexists★` | 専用コマンドが無い記号は \not を前に置く（例 \not\equiv） |
| I9 | 矢印 | → `\to` ← `\leftarrow` ↔ `\leftrightarrow` ⟶ `\longrightarrow` ⇒ `\Rightarrow` ⇐ `\Leftarrow` ⇔ `\Leftrightarrow` ⟹ `\Longrightarrow` ↦ `\mapsto` ↑ `\uparrow` ↓ `\downarrow` ↗ `\nearrow` ↘ `\searrow` ⇀ `\rightharpoonup` ⇌ `\rightleftharpoons` | 写像は \to、含意は \Rightarrow。矢印の上に字を乗せるなら \xrightarrow{f}（amsmath） |
| I10 | 大型演算子 | ∑ `\sum` ∏ `\prod` ∐ `\coprod` ∫ `\int` ∬ `\iint` ∭ `\iiint` ∮ `\oint` ⋃ `\bigcup` ⋂ `\bigcap` ⨆ `\bigsqcup` ⋁ `\bigvee` ⋀ `\bigwedge` ⨁ `\bigoplus` ⨂ `\bigotimes` | 範囲は \sum_{i=1}^{n}。インラインでは上下に付かないので \limits で強制 |
| I11 | 論理・証明 | ∀ `\forall` ∃ `\exists` ∄ `\nexists★` ¬ `\neg` ∧ `\land` ∨ `\lor` ⇒ `\Rightarrow` ⟺ `\iff` ∴ `\therefore★` ∵ `\because★` ⊢ `\vdash` ⊨ `\models` □ `\square★` ∎ `\blacksquare★` | 証明の終わりは \blacksquare か amsthm の \qedhere |
| I12 | 微分・解析 | ∂ `\partial` ∇ `\nabla` ∞ `\infty` ′ `'` ″ `''` ℓ `\ell` ℏ `\hbar` ℜ `\Re` ℑ `\Im` lim `\lim` sup `\sup` inf `\inf` ∫ `\int` | 微分の d は立体で \mathrm{d}x。極限は \lim_{n\to\infty} |
| I13 | 省略記号 | … `\dots` ⋯ `\cdots` ⋮ `\vdots` ⋱ `\ddots` … `\ldots` | \dots は前後から高さを判断（amsmath）。横一列は \cdots、行列の縦は \vdots |
| I14 | 括弧・絶対値 | ⟨ `\langle` ⟩ `\rangle` \| `\lvert` ‖ `\lVert` ⌊ `\lfloor` ⌋ `\rfloor` ⌈ `\lceil` ⌉ `\rceil` { `\{` } `\}` | 中身に合わせて伸ばすなら \left( … \right)。片側だけなら \right. |
| I15 | 文字の上下に付ける | `\hat{x}` `\bar{x}` `\vec{x}` `\dot{x}` `\ddot{x}` `\tilde{x}` `\check{x}` `\acute{x}` `\grave{x}` `\widehat{ABC}` `\widetilde{ABC}` `\overline{AB}` `\underline{x}` `\overrightarrow{AB}` `\overbrace{}^{}` `\underbrace{}_{}` | 2 文字以上に掛けるときは \wide… / \over… 系。ベクトルは \vec か太字 \bm |
| I16 | 数式用の書体 | `\mathrm{}` `\mathit{}` `\mathbf{}` `\mathsf{}` `\mathtt{}` `\mathcal{F}` `\mathbb{R}★` `\mathfrak{g}★` `\bm{x}` `\boldsymbol{x}` | 単位・関数名・微分の d は立体 \mathrm。ベクトル・行列の太字斜体は \bm（bm） |
| I17 | 角度・単位・パーセント | `30^\circ        25^\circ\mathrm{C}` `50\%            \qty{9.8}{\meter\per\second\squared}` | 度は ^\circ。単位付きの数値は siunitx の \qty が確実（数値と単位の間を自動で空ける） |
| I18 | 記号の間隔がおかしいとき | `a \mathbin{\odot} b     （演算子扱い）` `a \mathrel{:=} b        （関係子扱い）` `\operatorname{sgn} x    （関数名）` | 自作記号は種類を宣言しないと前後の空きが崩れる。f\colon A\to B の : は \colon |
| I19 | 本文の中に記号を出す | `気温は $25^\circ\mathrm{C}$ だった。` `\textpm   \textdegree   \texttimes` | 記号は数式モード専用。本文に 1 字だけ出すなら $…$ で囲むか \text… 系を使う |
| I20 | 記号が見つからないとき | `texdoc symbols` `texdoc amssymb` `detexify.kirelabs.org` | texdoc symbols は約 1 万 4 千個の記号一覧。Detexify は手書きした形からコマンドを探せる |
| I21 | 記号の読み方（名前で探す） | ∈ `属する` ∀ `任意の` ∃ `存在する` ∂ `偏微分` ∇ `ナブラ` ∞ `無限大` ∝ `比例` ≡ `合同` ⊂ `含まれる` ∴ `ゆえに` ∵ `なぜなら` ∑ `総和` ∏ `総乗` ∫ `積分` ⊥ `垂直` ∥ `平行` ≒ `ほぼ等しい` | 名前がわかればコマンドも探せる。記号一覧は英語名で並ぶので forall・partial などの語で引く |
| I22 | コピペした数式が通らない | `−（U+2212）  ×  ÷  ′  ”  全角空白` `↓ 半角のコマンドに直す` `-  \times  \div  '  ''  （半角空白）` | Web や Word からコピーすると全角記号・特殊記号が混じる。エラーか文字化けの原因で見つけにくい |
| I23 | ベクトル・行列でよく使う記法 | `A^{\top}        \lVert x\rVert` `\langle x,y\rangle   \operatorname{rank} A` `\bm{x}          \overline{z}` | 転置は A^{\top}（\mathsf{T} を使う流儀も）。ノルムは \lVert、内積は \langle（amsmath） |
| I24 | 確率・統計でよく使う記法 | `\bar{x}   \hat{\theta}   \sigma^{2}` `X \sim N(\mu, \sigma^{2})` `\mathbb{E}[X]   \Pr(X \leq x)` | 標本平均は \bar{x}、推定値は \hat{}。「従う」は \sim |
| I25 | 和文の記号 | `※ 〒 ℃ ○ △ □ ★ 〜 ・ …` `\ajMaru{1}    \ajKakko{1}` | 和文記号はそのまま打てる。丸数字・括弧数字は otf の命令で出す（①②は環境依存なので避ける） |
| I26 | 異体字・キーボードに無い字 | `\UTF{9DD7}   （鷗）` `\CID{1481}` | otf パッケージ。Unicode の符号位置を 16 進で指定する。髙・﨑 などの人名用の字に |
| I27 | エディタで楽に入力する | `VS Code + LaTeX Workshop` `  \ を打つ → コマンド候補` `  数式にカーソル → プレビュー` | よく使う記号はスニペット登録が早い。数式プレビューで括弧の対応も確認できる |
| I28 | \text と \mathrm の使い分け | `\text{ただし }x>0      （和文・文章）` `\mathrm{d}x  \mathrm{km}   （単位・立体）` `\operatorname{sgn} x   （関数名）` | 数式の中の和文は \text、単位や微分の d は \mathrm。直に打つと斜体になり空きも崩れる |
| I29 | よくある入力ミス | `$$ … $$        → \[ … \]` `x_12           → x_{12}` `\left( だけ    → \right) と対で` | 添字・べき乗は 2 文字以上なら必ず { }。\left と \right は必ず対にする（片側は \right.） |

**計 29 項目**

---

## 項目数まとめ

| カテゴリ | 項目数 |
|---|---|
| A 土台とコンパイル | 5 |
| B 文書クラスとプリアンブル | 17 |
| C 文書構造と見出し | 13 |
| D 文字装飾・段落・特殊文字 | 17 |
| E 箇条書き | 8 |
| F 数式 | 24 |
| G 図・表 | 18 |
| H 参照・文献・コード・日本語・トラブル | 31 |
| I 数学記号の入力 | 29 |
| **合計** | **162** |

各カテゴリの箇条書きを 1 カード = 1 トピックに分解し、重複・陳腐化した項目を整理し、実務で要る項目を足した結果、合計 162 枚になっている。

---

## 掲載しないもの（意図的な除外）

- `\usepackage[utf8]{inputenc}` / `\usepackage[T1]{fontenc}` … pdfLaTeX 用。upLaTeX では不要・有害
- `fontspec` / `luatexja` … LuaLaTeX 用
- `bibtex` / `pbibtex` / `mendex` … upLaTeX では `upbibtex` / `upmendex` を使う
