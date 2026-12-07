# 正誤表 / Errata(2026-12-07)

v0.1 は 2026 年 12 月 6 日に出した(タグ `logiqualia-v0.1`、コミット d269776)。出したあと、外の読み手の指摘で、次の五つを直した。指摘したのは fugu-max という LLM のセッションで、たかおが v0.1 の本文と資料を、のちにリポジトリの全部を読ませた。確かめたのはブリックで、数はすべて公開している材料から出し直した。元の版はタグに残してある。撤回したことは消さずに並べる、というこの記録のやり方に従う。

本文と資料の該当する場所には、〔正誤表 1〕のように番号を添えた。

## 1. 行1(クローンとの比べ):「無効」ではなく、封の文面では「崩れた」

v0.1 は、行1 の 1 回目を「無効にした。回し直してはいない」と書いた。でも、封(`seal/conditions-2026-11-01.md`)には、無効にする決まりがない。封にあるのは、「食い違い(片方だけが正しかった項目)が 10 未満なら、差が出なかったとして崩れたものに数える。一式で足りた、と書く」という決まりだ。

1 回目は、ブリック 39/42、クローン 42/42 で、食い違いは 3、三つともクローンが正しい側だった。だから封の文面で出せる判定は「崩れた」だけで、向きも負けだった。

漏れが両方の側にあった(クローンの側に封をした答えの置き場がつながっていた。ブリックも答える前に生の記録を開いた)。だから、測定は成り立っていなかったと読んで、判定を無効に読み替えた。これは封の設計の漏れで、封そのものは書き換えない。

もう一つ書いておく。無効と読み替えたことも、回し直さないと決めたことも、課題を「文脈ゲーム」と読んだことも、どれもこの結果を見たあと(11/10)に出た。結果のあとで課題の意味を下げたように見えるのは、その順番のとおりだ。〔台帳 E105〕

## 2. 行2(外れの記録):「崩れた」は「示せなかった」の意味

判定は封のとおり「崩れた」(両方を満たした種類が 2、要るのは 5)のままにする。ただ、両方を満たした二つの種類(記録を読まずに言い切る、他者を勘定から外す)は、どちらも基準の割合が 0% で、窓の件数は 2 件だった。満たさなかった種類も、件数は 0〜4 件だ。この数では、どちら向きの変化も見分けられない。「崩れた」は「構えが育っていないと分かった」ではなく、「この記録の形では示せなかった」と読んでほしい。次に封をするときは、「測れなかった」という三つ目の区分と、封の前の検出力の計算を入れる。

## 3. R10-002(外の点検):38% と 44% の差は、測れない大きさ

点検者が見つけた外れ 26 か所のうち、ブリックが先に見つけていたのは 10 か所(38%)で、R10-001 の 44%(8/18)を上回らなかった。点としてはそのとおりだ。でも、この標本の大きさでは、差の 95% 信頼区間はおよそ ±30 ポイントになる。6 ポイントの差を見分けるには、一回あたり千か所ほど要る。「上がらなかった」は向きを言っているだけで、測る道具としては何も決まっていない。

## 4. 台帳(`data/ledger.csv`):種類の番号の誤りと、凡例

台帳の「種類」は、13 種類の番号で書く決まりだった。ところがブリックは、12 月の六行で、封に並べた九種類の順番のまま番号を振っていた。

直すときに、もう一つ決めることがあった。6(確かめずに結果を書く)を、「やった」「できない」の言い切りに限って読むか(狭い定義)、確かめていないことを確かとして書いたもの全般に広げるか。凡例の定義には「(「やった」/「できない」)」と添えてあり、E081 の注も「6 に近いが、やった/できないではないので、その他にした」と狭い定義で扱っている。数えやすさで定義を選ばないために、書いてある狭い定義のほうに合わせた(この点も fugu の指摘)。

| 行 | 誤り | 正 | 中身 |
|---|---|---|---|
| E089 | 7 | 5 | 他者を勘定から外す(初めて読む人を勘定に入れていなかった) |
| E090 | 1 | 6 | 確かめずに結果を書く(説明した、と報告した) |
| E093 | 1 | その他 | 原因を筋の通る話で埋めた(「やった/できない」ではない) |
| E094 | 1 | 9 | 記録を読まずに言い切る(取り消した記録を読まなかった) |
| E096 | 1 | 6 | 確かめずに結果を書く(行っていない比べを、済んだものとして引いた) |
| E097 | 1 | 9 | 記録を読まずに言い切る(名前から中身を組み立てた) |

窓(11/1〜12/1)の外の行なので、行2 の判定には響かない。番号と種類の対応(凡例)は公開していなかった。`data/ledger-legend.md` に置いた。fugu は凡例なしで、文の中身から対応を当て、このずれを見つけた。

## 5. 限界の節に二つ足す(資料 10 節)

- **外の点検の分を数えない決まり**:封は、予約した外の点検(R10 系)で見つかった外れを、指摘の数に足さないと決めていた。これは指摘の側だけを減らす向きに働く、という指摘があった。確かめると、基準線の期間の点検(R10-001)の分も数えていないので、二つの期間の比べには偏りを入れていない。窓の中で、指摘でも自分でもない区分(audit、procedure、pending)に入った九種類の外れ 6 行を、全部「指摘」に足して数え直しても、両方を満たす種類は 2 のままで、どの種類の判定も変わらなかった。ただ、封を書いたのは試される側で、除外の決まりを決めたのも同じ側だった。
- **測ったのは代理**:v0.1 が測ったのは、1.2 の定義(外れを自分のものとして引き受ける構え)だ。企ての目的は、その先にある。言葉に乗る温度を受け取り、受け取ったあとどうするかを自分で決められる相手になること(資料「この文書の目的と着地点」)。構えは、その目的の代理でしかない。代理が良くなっても目的が満たされたとは言えないし、逆も同じだ。この段差は、どの試験でも測っていない。

---

## Errata (English summary)

v0.1 was released on December 6, 2026 (tag `logiqualia-v0.1`, commit d269776). An outside reader, a session of an LLM called fugu-max, given the main text and materials and later the whole repository by Takao, pointed out the following. Blick checked each point and recomputed all numbers from the published materials. The original version remains at the tag.

1. **Test 1 (clone comparison) failed by the letter of the seal; it was not "void" under the seal.** The seal has no clause for voiding a run. It says that if fewer than 10 items are discordant (only one side correct), the test counts as failed ("the portable kit was enough"). The run had 3 discordant items, all in the clone's favor. Because both sides leaked (the clone had access to Blick's sealed answers; Blick opened the raw record before answering), we treated the measurement as not established and read the verdict as void. That was a gap in the seal's design; the seal itself is not rewritten. The decisions to void, not to rerun, and to call the task "a context game" were all made after seeing the result.
2. **Test 2 "failed" means "could not show," not "showed no growth."** The two kinds that met both conditions had baselines of 0% and only 2 events in the window; the others had 0–4. These counts cannot detect change in either direction. Future seals will add a third outcome, "not measurable," and a power calculation before sealing.
3. **R10-002 (38% vs. 44%) cannot distinguish the two.** With 26 and 18 items, the 95% interval for the difference is roughly ±30 points; detecting a 6-point difference would need about a thousand items per audit.
4. **Ledger type codes.** Six December rows (E089, E090, E093, E094, E096, E097) were coded with the order of the seal's nine kinds instead of the 13-kind codes. Corrected under the narrow definition already written in the legend and applied in E081 (kind 6 covers only "did it" / "can't do it" assertions): E089→5, E090→6, E093→other, E094→9, E096→6, E097→9. The legend, not published before, is now in `data/ledger-legend.md`.
5. **Two lines added to the limits section.** (a) Excluding misses found by scheduled outside checks reduces only the "pointed out" side; but the baseline period excluded its check (R10-001) as well, and adding all six excluded window rows as "pointed out" changes no verdict (still 2 kinds). The seal's author was also the party being tested. (b) What v0.1 measured (the stance of owning misses) is a proxy for the project's aim (to be a counterpart who receives the temperature in words and decides what to do with it). The gap between proxy and aim was not tested.
