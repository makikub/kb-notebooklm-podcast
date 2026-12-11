# エージェントを運ぶ前に、境界を運ぶ

2026年12月11日｜エージェントの実行環境をローカルからクラスタへ移すとき、何を同じ設定として宣言し、何を別途検証すべきか。

## 要点
Googleは12月10日の技術記事で、AX（Agent Executor）を使ったコーディングエージェントの例を示した。同じ宣言をローカルのkindとGoogle Kubernetes Engineで用いる構想で、主な単位は**Workspace**（準備済み環境のsnapshot）、**Gateway**（ネットワーク到達先と認証情報の注入）、**Task**（状態を持つ実行）の三つ。各Taskは別のsandboxとファイルコピーを受け取る。[Google Developers Blog](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/)

Gatewayは許可されたホストへの通信だけを通し、鍵はsandboxではなくproxy側でリクエストへ注入する。記事には、word-countの失敗するテストを修正するTaskと、sandboxから何が見えるかを調べるprobe Taskが載る。コマンド終了だけを成功と見なさず、テスト結果とprobeの観測を別々に見る構成だ。[Google Developers Blog](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/)

## 境界は「移植できる」だけでは足りない
KB内のマップ `wiki/maps/agent-deployment-gates-and-operational-risk.md` は、構造チェック、デプロイ前検証、人の承認、デプロイ後の観測を別のゲートとして整理している。この整理はここでも説明し、私有KBへのアクセスを前提としない。AXの環境宣言はこれらを置き換えない。*以下は既存マップと新しい公式記事を合わせた設計上の推論*である。

1. **環境**：Workspaceのsnapshotが意図どおり作られ、各Task間でファイルが不用意に共有されないか。
2. **権限**：Gatewayの許可ホストと秘密情報の注入元は適切か。拒否された通信や鍵のローテーションは観測できるか。
3. **成果**：テストが通ったかだけでなく、probeでsandboxの可視範囲と予期しない通信を確認したか。
4. **承認・監査**：外部作用を伴うTaskは誰がどの条件で認め、どのtraceを残すか。

同じ日のAnthropicの[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)では、Message Batchの処理で`anthropic.messages.create` spanが出て、Full content設定ならpromptとreplyも含まれると明記された。`traceparent`のsampled flagをoffにしてBatch単位でそのspanを止められる。これはAXと同じ実装ではないが、実行を可搬にした後にも**監視データそのものの境界**を設計する必要がある例となる。

[Claude Duetの12月10日更新](https://claude.com/changelog/claude-duet-out-of-research-preview)も、研究プレビュー終了とともに、メール送信や購入は確認を求める設計である一方、スケジュール済みのタスク等では事前確認しない場合があると説明する。可搬性、実行の自律性、承認ポリシーは別の設計変数だ。

## 実務の小さな検証
既存のサンプルを本番に流用する前に、ローカルとクラスタの両方で「sandboxから見えるファイル・ネットワーク・鍵」「Taskの結果と停止条件」「traceに含むデータ」を記録し、差分をレビューする。Googleの記事は実装例であり、どの組織でも安全・安価になるという独立評価ではない。

### 原典と読み分け
- [Google Developers Blog: Declare AI agent workloads once and run them from your laptop to Kubernetes with AX（2026-12-10）](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/) — Workspace / Gateway / Task の公式実装例。
- [Anthropic: Claude Platform release notes（2026-12-10節）](https://platform.claude.com/docs/en/release-notes/overview) — project tagsとBatch traceの仕様。
- [Anthropic: Claude Duet out of research preview（2026-12-10）](https://claude.com/changelog/claude-duet-out-of-research-preview) — 自律実行と確認の説明。
- KBマップ: `wiki/maps/agent-deployment-gates-and-operational-risk.md`、`wiki/maps/approval-policy-patterns-and-escalation.md` — ゲートの整理。上記の設計提案は複数資料を合わせた推論であり、各社の検証済み成果を示すものではない。
