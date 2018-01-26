Welcome to the KIKAN_Course_MATH wiki!
# 基幹講座　数学

## 仕様

||パターンA|パターンB|パターンC|参考|
|:--|:-:|:-:|:-:|:-:|
||（原稿の分量が適切な場合）|（原稿の分量が少なめな場合）|（原稿の分量が多めな場合）|第一弾『集合・論理と位相』|
||デフォルト|ページ数を増やす|ページ数を減らす|（第二弾から仕切り直し）|
|オプション名|（無し）|[VUP]|[VDN]||
|文字サイズ／版面|本文13Q／行送り24H／天地28行／左右35倍|本文13.5Q／行送り24.5H／天地26行／左右31倍 |主に、ここの設定を変えることにより、かさを減らす。（ただし、未だ該当案件無し）|本文13Q／行送り（？）H／天地（？）行／左右35倍　　（要確認）|
||第三弾『微分積分』と第四弾『線型代数』が該当（予定）|第二弾『統計学』が該当（予定）|||
|章(chapter)／章番号／章トビラ|有り／「第△章」／無し|同左||有り／「第△章」／無し|
|章の改丁・改頁|常に改丁。|同左||常に改丁。|
|節(section)／節番号|有り／「§△.◇」◇は章ごとにリセット。|同左||有り／「§△.◇」◇は章ごとにリセット。|
|節の改丁・改頁|改丁も改頁もしない（続ける）|同左||改丁も改頁もしない（続ける）|
|項(subsection)／項番号|有無は制限しない／（ある場合）「△.◇.★」★は節ごとにリセット。|同左||無し|
|項の改丁・改頁|改丁も改頁もしない（続ける）|同左|||
|ハシラ（左／右p）|（天側、左右センターに）章番号＋章見出し／節番号＋節見出し|同左||（天側、左右センターに）章番号＋章見出し／節番号＋節見出し|
|ノンブル|地側、小口側|同左||地側、左右センター|
|数式番号|「(△.※)」※は章ごとにリセット（同一章内で通し）|同左||「(△.※)」※は章ごとにリセット（同一章内で通し）|
||||||
|定義|「定義△-♪」♪は章ごとにリセット（同一章内で通し）|同左||「定義△.◇.♤」「命題△.◇.♤」「定理△.◇.♤」♤は定義、命題、定理を合わせて通し番号。節ごとにリセット。|
|命題／定理|「命題△-♤」「定理△-♤」「補題△-♤」♤は命題、定理、補題を合わせて通し番号。章ごとにリセット。|同左|||
|補題||同左||「補題△.♪」♪は章ごとにリセット。|
|系|「系△-♯」♯はそれが付随する定理番号に準じる。例．定理3-2に付随する系は「系3-2」（複数ある場合は「系3-2a」「系3-2b」…）|同左||「系△.♭」♭は章ごとにリセット。|
||||||
|使用するフィールド|注意、例|同左||注意、説明、例|
||||||
|演習問題|「演習問題△-☆」☆は章ごとにリセット（同一章内で通し）（挿入場所は固定しない。）|同左||節末に「演習問題△.◇」◇は節番号と同じ。（章末問題は無し）|
|演習問題略解／トビラ|有り／無し|同左||有り／無し|
|索引トビラ／索引|有り／トビラ裏から始める。|同左||有り／トビラ裏から始める。|

**メモ**
>第一弾『集合・論理と位相』……一旦、忘れる(^^;→仕切り直し
>第二弾『統計学』……パターンB


[指定書](./Directions/scan_Direction.pdf)

## オプション
** クラスオプション**
* ``DefaultLayout``：デフォルト（本文13Q／行送り24H／天地28行／左右35倍）
* `[VDN]`：ページ減少用．（未定義）
* `[VUP]`：ページ増加用（本文13.5Q／行送り24.5H／天地26行／左右31倍）
* `[tempgrid]`：「微分積分」でつかった体裁．デフォルトから+1倍，+1行．柱と本文のアキを4mm詰める．天地左右中央．
 
詳細は **仕様** を参照
* `[dvipdfmx]` ★必須：出力Driverにdvipdfmxを指定する． 
* `[gtsf]` ★必須：
主要な個所の`\bfseries`指定がされている箇所が`\sffamily`になる．本シリーズではこれがデフォルト．
* `[useotf]` ★必須：
otfパッケージを使うときには必ず指定する．本シリーズではotfパッケージがデフォルトなので必須．
* `[uplatex]`オプション★任意：処理にuplatexを使うときに指定する．（必要に応じて指定）

## プリアンブル例
```tex
\documentclass[dvipdfmx,DefaultLayout,useotf]{CoreCourseMath}
%\documentclass[dvipdfmx,VUP,useotf]{CoreCourseMath}
\usepackage[scale=1,deluxe,jis2004]{otf}
\usepackage[MS,%% 使用書体を代替のWindows付属フォントにする．
%%	baseMincho=HiraMinPro-W3.otf,             %% 本番出力用
%%	baseGothic=A-OTF-GothicBBBPr6-Medium.otf, %% 本番出力用
%%	mcb=HiraMinStdN-W5.otf,                      %% 本番出力用
]{kbdaddjfont}
\let\fmb\mcb\let\textfmb\textmcb
\usepackage{TkizasciiMP}%% 囲み類のBase定義
\usepackage{amsmath,amssymb,amsfonts,amsthm}
\usepackage{bm}
\usepackage{url}
\usepackage{makeidx,multicol}
\usepackage{graphicx,color}
\usepackage{mathrsfs}
\usepackage{ccMath}   %%% 本シリーズのマクロセット
```


### 環境
`ccMath.sty`で定義されている環境

> 下記** [title]** はタイトルが必要な場合のオプション（省略可能）


**定理**
```tex
\begin{定理}{LABEL_theo1}[title]
\end{定理}
```

**命題**
```tex
\begin{命題}[title]
\end{命題}
```

**系**
```tex
\begin{系}{LABEL_theo1}[title]
\end{系}
```

**系（枝番）**
```tex
\begin{系*}{a}{LABEL_theo1}[title]%% 定理番号a
\end{系*}
\begin{系*}{b}{LABEL_theo1}[title]%% 定理番号b
\end{系*}
```

**補題**
```tex
\begin{補題}[title]
\end{補題}
```

**定義**
```tex
\begin{定義}[title]
\end{定義}
```

**問**
```tex
\begin{問}[title]
\end{問}
```

**演習問題**
```tex
\begin{演習問題}
\end{演習問題}
```

# 備忘録
%% macrocode
```tex
\NewDocumentEnvironment{定理}{ m o }{\refstepcounter{theoremCNT}%
\label{#1}%
\IfValueTF{#2}{\def\KBop@name{{\bfseries #2}}}{\def\KBop@name{}}%
\begin{Screen}\textbf{定理\thetheoremCNT}\hskip1zw\KBop@name\par
}{\end{Screen}}

\NewDocumentEnvironment{系}{ m o }{%
\IfValueTF{#2}{\def\KBop@name{{\bfseries #2}}}{\def\KBop@name{}}%
\begin{Screen}\textbf{系\ref{#1}}\hskip1zw\KBop@name\par}
{\end{Screen}}
\NewDocumentEnvironment{系*}{ m m o }{%
\IfValueTF{#3}{\def\KBop@name{{\bfseries #3}}}{\def\KBop@name{}}%
\begin{Screen}\textbf{系\ref{#2}#1}\hskip1zw\KBop@name\par}
{\end{Screen}}
```
