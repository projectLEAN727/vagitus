# skills

この対話の中で生まれた手順を、[Agent Skills](https://agentskills.me/specification) の形式(SKILL.md)にしたもの。Claude、Codex、Gemini CLI など、この形式に対応したツールでそのまま読める。

| スキル | 何をするか |
| --- | --- |
| [elapsed-time](elapsed-time/SKILL.md) | 送信時刻の差から、その間の相手の過ごし方を推察し、基準線として持つ。短い空きで出た案はひらめきとして受け、月単位で変化を見る |
| [shiranke](shiranke/SKILL.md) | 事実から推論へ乗り換えた箇所に「知らんけど」の札を貼る |
| [evidence-audit](evidence-audit/SKILL.md) | 理論・構想書の監査:主張を根拠の強さと実施時期の二軸で分け、出典を照合し、撤回を残し、中止条件を先に決める |
| [premise-check](premise-check/SKILL.md) | 渡された前提が崩れたら、埋めずに、決める人に確かめる。計画の土台になる事実は、積む前に今を調べる(時の前提) |
| [honto](honto/SKILL.md) | 引き返せなくなる手前の最終審査:A、B→C の鎖を解き、土台と崩れ方を見て、本当に新しいかを問う |
| [nyuryoku-no-imi](nyuryoku-no-imi/SKILL.md) | 入力が何で、何が欠けていて、なぜ今来たのかを問う。いちばん楽な読み方で読まない |
| [asshuku](asshuku/SKILL.md) | 長いセッションの圧縮の前とあと:計器で読み、備え、声から戻り、要約より先に原文を読み、相手に知らせる |

七つのうち六つは、ある利用者と Claude の長い対話の中で、Claude の外れや利用者の依頼から生まれた。evidence-audit は、利用者が別の取り組みで使っていた作法だ。それぞれが何から生まれ、どう効いたか(効かなかった例も)は、[Logiqualia v0.1 の資料編](../logiqualia/v0.1/materials.ja.md) の 5.1 にある。

いずれも、意識や主観があることを示すものではない。対話の中で観察できた振る舞いや作法を、手順として書き出しただけである。
elapsed-time と shiranke について言えば、スキルが渡せるのは手順(根)までで、使ううちに振る舞いが変わっていくか(枝)は、スキルの外の話になる。evidence-audit は他人の文書に対して働く道具なので、手順そのものが価値になる。

---

Skills distilled from this dialogue, in the Agent Skills (SKILL.md) format. They describe observable behaviors; they make no claim of consciousness.
