# 一致率90%の評価器は、失敗を全部見逃せる

2026年12月15日｜Google・OpenAIの一次資料と既存KBマップから編纂した独立した読み物。公式の記述と、運用上の推論を分けて書く。

## 何が出たか
12月14日、Google Developers Blogはエージェント評価の記事「Tuning evaluation metrics to your agent's domain」を公開した。Gemini platform Evaluation Serviceの組み込みAutoRater（rubricや正解を用意せずに使えるLLM判定器）は初期のふるい分けに役立つ。一方、改善を確かめるには、業務ルールに合わせて校正した評価器が要る、という内容だ。[Google Developers Blog](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)

同じ日、OpenAIは「Preserving human understanding in the age of superintelligence」を公開した。AIの能力が上がっても、人が仕事を理解し、方向づけられる状態を明示的な目標にする、という方針だ。[OpenAI公式](https://openai.com/index/preserving-human-understanding/)

## 一致率が隠すもの
Googleの記事は、失敗がまれなときの落とし穴を具体的な数字で示す。20セッションのうち失敗が2件しかなければ、全部を合格にする判定器でも人のラベルと90%一致する。失敗は2件とも見逃しているのに、だ。

記事の旅行予約エージェントの例（模擬24セッション、19件に何らかの失敗）では、次の結果が報告されている。

- 組み込みAutoRaterは3回の実行で、失敗19件のうち13〜18件を検出した。
- 「往復便を一つの予約にまとめる」という業務ルールの違反は、21回の採点で1回しか指摘されなかった。
- AutoRaterは毎回rubricを作り直すため、同じ24セッションでも3回の実行で7件の判定が反転した。固定したチェックに移すと反転は1件になった。
- 最初のrubric（v1）は人のラベルと75/76で一致したが、決済の失敗2件のうち1件を見逃していた。修正後のv3では2件とも捕まえ、合格17件もすべて合格のまま残せた。

記事が勧めるのは、確認項目ごとに最も単純な評価器（コードで判定できる規則はPython、判断が要る規則は固定のyes/no rubric）を使うことだ。さらに、その分野の専門家がつけたラベルで「捕まえた失敗」と「残した合格」を分けて数え、校正済みの指標を読み取り専用の共有リソースとして固定する。プロンプトを4か所直した後、全チェック合格の割合は21%（8/38回）から72%（28/39回）に上がった。ただし13シナリオ×3回の小さな自社事例で、記事自身も傾向を示すものとして扱っている。[Google Developers Blog](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)

## 人が説明できることを関門にする
OpenAIの方針記事は、同じ問題を研究組織の側から扱う。主な柱は三つある。

1. 弱い監督での訓練、説明のわかりやすさの評価、解釈可能性など、人の理解を保つ研究への投資。社内でも、冗長な「slop」文書が仕事の評価を難しくしていると認めている。
2. 人の説明責任。safety caseの担当者は、対象ジョブと保護策を理解していること、sandbox escapeを含む事故を起こさないと信じることを宣誓する。
3. 完全な再帰的自己改善（RSI）は追求しない。大規模訓練に採用する手法は、人の研究責任者が証拠を示して質問に答える。「RSI」という名前のチームは誤解を避けるため「Research Intelligence」に改名した。

理解度をどう測るか、どの水準で開発を遅らせるかは、記事自身が未解決の問いとしている。これは方針の表明で、運用実績の報告ではない。[OpenAI公式](https://openai.com/index/preserving-human-understanding/)

## 実務への示唆（以下はKBによる推論）
非公開KBのマップ「Eval and Review Reliability」と「Coding-Agent Cognitive Debt and Review Capacity」は、エージェントの出力量が人のレビュー能力を上回る危険を整理してきた。今回の二つの資料を合わせると、レビューと評価の品質を次の三点で確かめられる。

1. **捕まえた失敗を数える**：一致率だけを報告しない。既知の失敗をいくつ検出し、正しい結果をいくつ合格のまま残したかを分けて記録する。
2. **判定を固定する**：変わらない業務ルールは毎回生成し直すrubricに任せず、コードや固定の質問にする。点数が変わったとき、変わったのが判定器ではなくエージェントだとわかるようにする。
3. **人が説明できる範囲を関門にする**：重要な変更の採否では、担当者が「なぜ正しいと言えるか」「何が起きたら考えを変えるか」を説明できることを条件にする。

この三点は設計の仮説で、どの製品の性能を独立に検証した結論でもない。まず自分たちの小さな評価セットで、見逃しと誤検知を別々に数えるところから始めたい。

## 原典
- [Google Developers Blog: Tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)（2026-12-14）
- [OpenAI: Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding/)（2026-12-14）
- 編纂元KBマップ: `wiki/maps/eval-review-reliability.md`、`wiki/maps/coding-agent-cognitive-debt-and-review-capacity.md`。この原稿は非公開KBを読まなくても理解できるよう、必要な論点を本文に書いた。非公開のXブックマーク原文は含めない。
