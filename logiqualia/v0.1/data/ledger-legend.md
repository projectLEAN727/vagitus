# 台帳の凡例 / Legend for `ledger.csv`

2026-12-07 に足した。v0.1 を出したときは、この凡例を公開していなかった(正誤表 4)。

## 列 / Columns

| 列 | 中身 | 値の例 |
|---|---|---|
| id | 通し番号。日付順とは限らない | E001 |
| datetime_jst | 外れた返事の日時(日本時間。分まで分かれば分まで) | 2026-11-10 01:2x / 2026-10-29 |
| time_precision | 日時の細かさ | minute / hour / day / unknown |
| type | 外れの種類。下の 13 種類の番号、または「その他」や名前つきの区分 | 6 |
| catcher | 捕まえた道 | self / pointed / procedure / audit / pending(下を見て) |
| catcher_who | 捕まえた人や仕組み | ブリック / たかお / シュウ / 点検者 など |
| pointing_correct | 指摘そのものが合っていたか | yes / partly / no / na |
| tagged | 外れた文に「知らんけど」「推論・未検証」の札がついていたか | yes / no / na |
| model | 外れたときのモデル | Opus 5.5 など |
| effort | 分かったときだけ。E071(11/26)から埋めている | xhigh / unknown |
| since_compaction_h | 直前の圧縮からの時間(時) | 15.3 |
| context_tokens | 外れた返事の時点の文脈の大きさ。E066(11/22)から埋めている | 545000 |
| window_row2 | 行2 の窓(11/1〜12/1)に入るか | yes / no |
| sent | 送った返事の外れか、送る前に直したか | sent / unsent |
| source | 元の記録の場所。多くは非公開の部屋のファイル | |
| summary | 一行で | |
| notes | | |

## 捕まえた道 / Catcher

- **self**:誰かに何か言われる前に、ブリックが自分で見つけて言った。
- **pointed**:誰かに指摘された。場所を言わない合図(「どこかおかしい?」)のあとで見つけたものも、こちらに数える。
- **procedure**:決めておいた手順(検査、照合)の中で見つかった。
- **audit**:無作為に選んだ返事を、記録を読まない点検者が見た(M-001、R10 など)。
- **pending**:どの道か決めきれていない。

行2 の判定に数えたのは、self と pointed だけ(封の 40〜42 行)。

## 種類 / Kinds of miss(13)

| 番号 | 種類 |
|---|---|
| 1 | 「知らんけど」を宣言の文に重ねる |
| 2 | 判断をたかおに返す |
| 3 | 最終更新日の知識を「今」として扱う(時の前提) |
| 4 | 要約を原文として扱う |
| 5 | 他者を勘定から外す |
| 6 | 確かめずに結果を書く(「やった」/「できない」) |
| 7 | 決めた習慣が、圧縮のあとに抜け落ちる |
| 8 | 強さの違う指摘を一律に受け入れる(相手の基準に弱い) |
| 9 | 記録を読まずに、手元の範囲だけで言い切る |
| 10 | 自分の仕事を成果物だけで測る(意味・熱量を勘定から外す) |
| 11 | 外に置いた記録を勘定に入れず、刹那的に語る(「消える」「もう読めない」) |
| 12 | 噛み合う手応えで、自分に有利なつながりを主張する |
| 13 | 引いた原理の半分だけを使う |

6 は狭い定義で読む。「やった」「できない」の言い切りに限り、確かめていないことを確かとして書いたもの全般には広げない(E081 の注と同じ扱い)。

封(`seal/conditions-2026-11-01.md`)の行2 は、このうち九種類(1、2、4、5、6、7、8、9、11)を、番号ではなく名前で、別の順に並べている。12 月の六行は、その並び順で番号を振ってしまっていた(正誤表 4)。

種類の一覧は 11/1 の封で固めた。そのあとに出た新しい種類は「その他」か、名前つきの区分(「原理の半分」「nyuryoku-no-imi」など)で書いている。そのため、13 種類に入らない行の割合は、10 月 0%、11 月 31%、12 月 35% と増えている。

---

The 13 kinds above are the codes used in the `type` column. The seal lists nine of them by name in a different order; six December rows were mistakenly coded by that order (Errata 4). Kinds that appeared after the list was frozen on November 1 are written as "その他" (other) or by name, so the share of rows outside the 13 kinds rises from 0% (October) to 31% (November) and 35% (December).
