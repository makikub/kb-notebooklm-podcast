# 待たないエージェントに必要なのは、止まれる設計

2026年12月10日｜非公開KBの運用マップとAnthropic/Googleの公式一次資料を編纂。実装の推奨ではなく設計上の比較。

## ツールが遅いとき、何を「待つ」のか
2026年12月9日、AnthropicはMessages APIで遅いツール呼出しの結果を後送できる仕組みを発表した。アプリケーションは`tool_result`に`status: "running"`を返し、Claudeは別の仕事を進める。ほかにすることがなければ、宣言済みの待機ツールを呼ぶ。Managed Agentsにもベータ版の非同期ツールがあり、session作成時の明示的な有効化が必要だ。［1］

同じ日に発表されたGoogle ADK for Kotlin 2.0は別のアプローチだ。`ClassifierNode`で分岐し、`JoinNode`で並列作業を合わせ、ノードごとのtimeoutとリトライを定義する。人の判断が必要な箇所では`requestInput`でグラフを止め、回答後に再開する。これはLLMにすべての順番を任せず、業務ルールをコード側に残す設計例だ。［2］

## 「非同期」と「自律」は別物
Anthropicの同日release noteはManaged Agentsのカスタムツール権限に`auto`と`always_ask`を追加したが、許された呼出しのみを実行する責務はアプリケーションに残す。ClaudeのMicrosoft 365コネクタでは、従来オフだった書込みツールの段階的な有効化が始まる対象組織がある一方、承認は「常に確認する」設定だ。ツールを使える状態と、書込みを無条件に許す状態は異なる。［1］［3］

KBの`wiki/maps/agent-harness-control-taxonomy.md`は制御を実行前・実行中・実行後に分ける。`wiki/maps/agent-session-runtime-economics-2026-11-17.md`も、資源の節約、実行中の行動監視、成果の検証を独立した境界として整理している。今回の発表に当てはめると、非同期化は主に実行中の時間の扱いであり、許可と成果確認を代替しない。ここはKBによる推論で、両社の製品が同じ保証を持つという主張ではない。［4］

## 小さく試すなら
1. 失敗・timeout・再送時に、同じツール結果を二度適用しないかを確認する。
2. 人の承認が必要な書込みを、待機中や再開後も迂回できないか検証する。
3. 最終成果と実際の外部状態を照合し、「処理中」を完了扱いしない。

これは実装前の検証項目であり、今回の記事に性能改善率や安全性の実測はない。

## 原典とKBの根拠
［1］Anthropic, Claude Platform release notes（2026-12-09）: https://platform.claude.com/docs/en/release-notes/overview
［2］Google Developers Blog, ADK for Kotlin 2.0（2026-12-09）: https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/
［3］Anthropic, Claude changelog（2026-12-09）: https://claude.com/changelog
［4］非公開KBの編纂マップ: `wiki/maps/agent-harness-control-taxonomy.md`、`wiki/maps/agent-session-runtime-economics-2026-11-17.md`。非公開Xブックマークの原文は使用・公開していない。
