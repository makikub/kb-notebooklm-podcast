# AIの発表を「検証できる知識」に変える――証拠の場所と権限の境界

2026-12-02｜KB読書ノート

AIエージェントが論文を読み、脆弱性を調べ、長いタスクを動かすようになるほど、「出力がもっともらしい」だけでは判断できない。今日の三つの公式発表を、KBの[証拠の品質マップ](https://github.com/makikub/knowledge-base-llm)の問い――主張の根拠はどこか、どこまで再検証できるか――に沿って読む。以下は原典を直接たどれる独立した解説であり、製品の有効性を実測した報告ではない。

## 抽出値から原典の位置まで戻れるか

Google DeepMindはAntigravityのScientific LiteratureプラグインにDataset CuratorとCitation Checkerを追加した。前者はPDF本文・図・補足資料から数値やカテゴリを集め、元の表現とページ・表・セルなどの位置を残す。後者は参考文献の実在だけでなく、その本文が引用した主張を支えるかを確認する。値が資料に存在することと、その値から文章の結論が導けることは別の検査だ。[Google DeepMind公式記事](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

Googleの自社評価は12の専門家キュレーション済みデータセット、1,036論文を対象に、Carbon平均F1 0.65（論文あたり約1.05ドル）、Neon 0.63（約0.38ドル）とする。費用は指定時点のAPI定価ベースで、ハーネス費用は除外される。別領域の精度保証や実際の研究費総額として使ってはいけない。[同記事](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

## 脆弱性の「発見」と修正の「採用」は別のゲート

OpenAIはAWS re:Inventで、DaybreakのCyberモデルのBedrock提供と、AWS Continuumが示す脆弱性の到達可能性や権限の証拠をCodex/Daybreakに渡す構想を発表した。発見の優先順位付けとパッチ提案の後も、開発者がコードを調整しテストし、マージを判断する流れを記す。GPT-6.2 CyberのBedrock提供は「近日」であり現時点の提供とは書かれていない。[OpenAI公式発表](https://openai.com/index/openai-aws-reinvent-2026/)

## 長期実行の責任主体を確かめる

Anthropicの12月1日付Platformリリースノートでは、Claude Managed AgentsのAmazon Bedrockベータを発表。AWSが運用と請求を担い、IAMがアクセスを制御すると明記する。ただし短い変更履歴だけから、一般提供やネイティブ環境との機能同等性までは判断できない。[Anthropic公式リリースノート](https://platform.claude.com/docs/en/release-notes/overview)

## 実務に引く三本の線（ここから推論）

1. データ抽出には「値→原文→ページ/セル」の追跡経路を残し、文章の主張と引用元の整合は別に点検する。
2. 脆弱性の検知・修正提案は、そのまま本番変更の承認にはしない。到達可能性の証拠とテスト結果を人が確認する。
3. マネージドエージェントの導入では、操作を許すIAM権限、データの置き場所、請求主体を別々に確認する。

この三つは異なる製品・用途の公式説明を横断した運用上の仮説。精度、費用削減率、脆弱性検出率や事故率をこのKBが再現測定したわけではない。

## 原典
- Google DeepMind, “Accurate scientific data curation and citation verification with Google Antigravity” (2026-12-01): https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
- OpenAI, “OpenAI and AWS expand partnership at re:Invent” (2026-12-01): https://openai.com/index/openai-aws-reinvent-2026/
- Anthropic, Claude Platform release notes, 2026-12-01 entry: https://platform.claude.com/docs/en/release-notes/overview
