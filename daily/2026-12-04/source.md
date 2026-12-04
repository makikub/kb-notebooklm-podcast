# エージェントの安全は一つの点数で決まらない――事前レビュー、運用観測、敵対的監査

2026年12月4日 JST。OpenAI、Anthropic、Googleの12月3日付の一次資料と、非公開KBの「評価信頼性」「デプロイゲート」マップを照合した読み物。提供者が説明した機能・模擬試験と、筆者の運用上の提案を分けて記す。実環境での独立検証ではない。

## 何が新しかったか

OpenAIはアラインメントを測る三つの方法として、既知の失敗を追う静的eval、訓練・内部利用／本番に近い環境での観測、監査エージェントによる敵対的探索を説明した。静的evalは再現性に優れるが未知の失敗に弱い。内部利用の観測は現実のタスクを反映するが、監視漏れや保護機構による観測バイアスがある。監査で見つけた失敗を検証してevalへ追加しても、その失敗が本番で何回起こるかは直ちに分からない。[^openai]

GoogleはAgent Anomaly DetectionにToken Misuse検出器を追加した。過大な出力、回答を再要約し続ける操作、終わらない反復などを対象に、統計的な一次選別から疑わしいsessionをLLMで詳しく調べる。Gemini Enterprise Agent Platform上のPrivate Previewで、ADK 2.1.0以降が条件。検知は約2分遅れで、実行を自動で止める仕組みではない。模擬legal-document reviewでrecallが29%から76%、precisionが94%から98%になったという数字は同社の試験結果であり、異なる業務や本番トラフィックの保証ではない。[^google]

AnthropicはClaude PlatformのTerraform providerをベータとして公開した。ワークスペースやサービスアカウント、Managed Agentsのagent・環境・vault・skillなどをコード管理し、`plan`で差分を確認してから`apply`できる。公式source addressは`anthropics/anthropic`。ベータの資源型・引数は変わり得るのでlockfileでバージョンを管理するよう案内している。対応資源は環境によって異なる。これは変更をレビュー可能にする道具であって、レビューが自動で正しくなる保証ではない。[^anthropic-release][^anthropic-guide]

## 三つの制御は別の問いに答える

- **事前**: Terraformの`plan`、権限の絞り込み、危険な操作の承認で「何を実行してよいか」を確かめる。
- **実行中／事後**: トレースと異常検知で「実際に何が起きたか」を見る。2分遅れの検知なら短いタスクには停止効果がない。[^google]
- **次のリリース前**: 静的evalと敵対的監査で「既知の失敗は戻っていないか、未知の失敗はないか」を探す。ただし評価環境と実運用の差を継続検証する。[^openai]

非公開KBの `wiki/maps/eval-review-reliability.md` と `wiki/maps/agent-deployment-gates-and-operational-risk.md` は、評価の証拠と、pre-merge／pre-deploy／人間へのエスカレーション／post-deployのゲートを分けている。この枠に今回の三社の発表を重ねたのは筆者の整理であり、三社が共同の設計を提案したわけではない。

## 小さく試すなら

一つのagent作業に「適用前の権限・差分レビュー」「実行ログと費用の観測」「失敗事例を再現するeval」を一組だけ置く。導入時には (1) `plan` で意図しない権限・破壊的変更が見えるか、(2) 誤用を検知してから止めるまでの遅延、(3) 正当な高負荷利用を誤判定しないかを記録する。これらは資料を踏まえた検証提案であり、効果を実証したものではない。

## 原典

[^openai]: OpenAI, “How we measure alignment” (2026-12-03), https://openai.com/index/how-we-measure-alignment/
[^google]: Google Developers Blog, “Catch token misuse with Agent Anomaly Detection” (2026-12-03), https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/
[^anthropic-release]: Anthropic, Claude Platform release notes (2026-12-03), https://platform.claude.com/docs/en/release-notes/overview
[^anthropic-guide]: Anthropic, Terraform provider documentation (閲覧日2026-12-04、本文に公開日なし), https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform
