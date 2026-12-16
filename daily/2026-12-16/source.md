# AIにPRを通させる条件は「低リスク」だけでは足りない

2026年12月16日｜OpenAI・Anthropic・Googleの一次資料と既存KBマップから編纂した独立した読み物。公式の記述と、運用上の推論を分けて書く。

## 何が出たか
12月15日、OpenAIはインドのEC事業者Meeshoの事例「How Meesho lets AI clear low-risk pull requests」を公開した。MeeshoはGPT‑6.1 SolとCodex SDKでコードレビュー基盤mReviewを作り、一部のプルリクエスト（PR）をAIが自動で承認する。[OpenAI公式](https://openai.com/business/customer-stories/meesho-code-review-codex/)

同じ日、Anthropicは「Policy principles for embedding independent evaluators in frontier AI companies」を公開した。AIを作る企業の中に、外部の独立した評価者を常駐させる法律の原則をまとめた政策提言だ。[Anthropic公式](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

一方は現場のコードレビュー、もう一方は国の制度の話だが、どちらも「誰が、何を根拠に、通してよいと判断するのか」を扱っている。

## mReviewの仕組み：広く拾い、証拠で絞る
記事によると、mReviewは三つの段階で動く。

1. 変更した行だけでなく、その周りのコードも読む。正しさ、セキュリティ、性能のそれぞれを見るエージェントが、確信がなくても問題の候補を挙げる。この段階では、誤検知より見逃しの方が高くつくと考えているからだ。
2. 別のエージェントが、候補ごとに変更を呼び出し元や依存するサービスまでたどる。候補を裏付けるコードを示せなければ、その指摘はPRに書かない。
3. 重複をまとめ、重要なもの（blockerとwarning）だけをPRにコメントする。

さらに、PRごとにリスクを判定し、迷ったら高く付ける。自動で承認するのは「低リスクと判定され、かつ全コメントが解決済み」のPRだけだ。低リスクの変更は速く進み、人のレビュアーは他のサービスに影響し得る変更に時間を使う。

記事が挙げる例が分かりやすい。分析レポートに商品価格を追加したPRに、各価格が正しい商品に対応しているかを確かめるテストが付いていた。ところがテストは全商品に同じ価格を与えていたので、商品の順番が入れ替わっても通ってしまう。mReviewはこれを「失敗できないテスト」としてblockerに指定し、開発者はマージ前に修正した。何も壊れないので、人のレビューでは見落としやすい種類の問題だ。

## 信頼をどう測っているか
Meeshoは二つの数字を追っている。mReviewが単独で見つけたバグの割合と、開発者が解決したコメントの割合だ。Principal EngineerのVibin Reddy氏は後者を信頼の最も明確な兆候とし、「開発者がコメントを解決している場合にだけ、ツールを信頼していると分かる」と述べる。

ただし、記事にはどちらの数値も載っていない。誤検知率や、自動承認したPRで後から障害が起きたかどうかも書かれていない。これはベンダーの顧客事例で、効果の大きさは確かめられない。[OpenAI公式](https://openai.com/business/customer-stories/meesho-code-review-codex/)

## 評価の正しさを支える「独立」と「公開」
Anthropicの提言は、フロンティアAI企業を外から評価する独立検証機関（IVO）の条件として7つの原則を挙げる。このうち、レビューや評価一般にも通じるのは次の点だ。[Anthropic公式](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

- 評価者は、内部の安全チームとほぼ同じアクセスを持つ。社内で使うモデルやツール、記録、従業員との面談を含む。
- 評価者は、企業が自社の方針を守っているかだけでなく、その方針が実際にリスクを減らしているかも自分で判断する。基準がまだない分野では判断が主観的になるため、証拠と確信度をはっきり書く。
- 報告は企業の編集なしに公開できる。企業は事実誤りを指摘し、反論を公開できるが、不利な発見を隠すことはできない。
- 企業が自分で評価者を選んで払うと、甘い評価者を選ぶ誘因が生まれる。理想は共同の基金と中立的な割り当てだ。

これは法制度への提言で、運用の実績報告ではない。記事自身も、Anthropicが既に受け入れている評価者の条件は推奨と完全には一致しないと書いている。

## 前日の評価記事とつなげると
12月14日にGoogle Developers Blogが公開した評価の記事は、人の判定と75/76で一致した評価基準が、決済の失敗2件のうち1件を見逃していた例を挙げた。一致率の高さは、まれな失敗の見逃しを隠す。[Google Developers Blog](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)

Meeshoの「確信がなくても拾う」設計は、この見逃しを減らす方向に寄せたものと読める。そのうえで、裏付けのない指摘を捨てることで、開発者に届くノイズを抑えている。

## 運用への示唆（推論）
ここからはKBとしての推論で、記事が述べていることではない。

- **自動承認の条件を二つに分ける。** 「変更のリスクが低い」と「指摘が裏付けられ、すべて解決された」は別の条件だ。前者だけで通すと、リスク判定の誤りがそのまま事故になる。
- **見逃しとノイズを別々に数える。** 検出したバグの割合と、問題のないPRへの余計な指摘を分けて記録する。解決されたコメントの割合は信頼の手がかりになるが、見逃しは測れない。
- **テストの検出力もレビュー対象にする。** エージェントがテストを書く量が増えるほど、「壊れたら本当に落ちるか」を確かめる価値が上がる。
- **評価する側を、評価される側から離す。** 同じモデル・同じ指示で生成と評価を行うと、同じ盲点を共有しやすい。制度の話ほど大げさでなくても、評価者の選び方と結果の扱いを先に決めておく。

## 残る問い
- Meeshoの捕捉率、解決率、自動承認後の障害率はどの程度か。記事は数値を示していない。
- リスク判定はどんな基準で行い、誤って低リスクと判定したPRをどう見つけるのか。
- 独立評価者の制度は実際にどの国で、どの範囲で法制化されるのか。Anthropicは2027年の立法を求めている。

## 出典
- OpenAI, "How Meesho lets AI clear low-risk pull requests"（2026-12-15）: https://openai.com/business/customer-stories/meesho-code-review-codex/
- Anthropic, "Policy principles for embedding independent evaluators in frontier AI companies"（2026-12-15）: https://www.anthropic.com/news/policy-principles-embedded-evaluators
- Google Developers Blog, "Tuning evaluation metrics to your agent's domain"（2026-12-14）: https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/
- 非公開KB内の関連マップ: コーディングエージェントのレビュー容量、評価とレビューの信頼性（いずれも上記一次資料のsource noteから編纂）
