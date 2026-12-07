# 共有エージェントは誰の権限で動くのか――指示・承認・秘密の境界

2026年12月7日 JST。Cursorの公式changelog、OpenAI API・Anthropic Platformの更新と、非公開KBの権限・デプロイゲートのマップを照合した読み物。製品の発表内容と筆者の運用提案を分ける。実環境での独立した権限試験ではない。

## 共有すると、実行者と指示者が分かれる

Cursorは12月7日、クラウドエージェントを共有画面でマルチプレイヤー操作できると発表した。Slack、Teams、Linear、GitHub、Jiraなどからチームメンバーが途中で指示を追加できる。共有画面で始まる実行の土台はチーム所有のサービスアカウントだが、作業を方向付ける人の認証・帰属・請求を使い、承認要求はその本人に非公開で届けると説明している。[Cursor公式changelog](https://cursor.com/changelog/multiplayer-slack)

同社の説明では、同じCursorチームに属し、対象リポジトリに自分でもアクセスできる人だけが参加できる。共有実行では個人の秘密・ファイル・スキルを読み込まない。一方、個人のself-hosted環境などでは個人アカウントにフォールバックする。したがって「サービスアカウントだから常に個人の秘密は使われない」という一般化はできない。[Cursor公式changelog](https://cursor.com/changelog/multiplayer-slack)

## 前段の設定と入力の検査

OpenAI APIの12月4日更新は、Admin APIキーで組織のプロフィールとオプションのservice tier、ユーザー所有・サービスアカウントのAPIキー作成設定を取得・変更できるとする。キーを誰が作れるかという**構成時の権限**に関わる変更であり、個々の共有エージェントの実行主体を自動で保証する話ではない。[OpenAI API changelog](https://developers.openai.com/api/docs/changelog)

Anthropicの12月4日更新はClaude Enterprise向けInference hooksのベータで、claude.aiへアップロードされる**一部のファイル**について、組織のセキュリティサーバーが保存前に許可・拒否できるという。対象を「一部」と明記する以上、すべての入口がカバーされるとは推測できない。[Anthropic Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)

## KBのマップから引いた運用上の問い

非公開KBの「Approval Policy Patterns and Escalation」「Agent Deployment Gates and Operational Risk」「Private MCP Boundaries」は、権限設定、危険操作の人間へのエスカレーション、実行後の監視を別の境界として扱う。三社の発表をこの枠で照らしたのは筆者の整理であり、共同仕様ではない。

- **誰が指示できるか**: チーム所属とリポジトリアクセスを変更したとき、動作中の実行にも反映されるか。
- **誰が承認するか**: 方向付ける人が交代した直後、危険な操作の承認要求は誰に届くか。
- **どの秘密が見えるか**: 共有実行と個人環境へのフォールバックで、参照できる秘密・MCP接続・ファイルに差があるか。
- **失敗をどう見るか**: 事前のキー作成制限やファイル検査を通過しても、実行ログと差分の監査が残るか。

これらは導入前のテスト案であり、製品の不具合を確認したという意味ではない。まず権限の異なる二人とテスト用リポジトリだけで、指示者交代・承認拒否・個人環境フォールバックを再現する。通過条件は「予期しない人の権限や秘密を使わず、拒否を監査記録から確認できること」と置く。

## 原典と読み方

- [Cursor, “Multiplayer agents wherever you work” （2026-12-07）](https://cursor.com/changelog/multiplayer-slack) — 発表された共有実行の仕様。実環境での独立検証ではない。
- [OpenAI API changelog（2026-12-04項目）](https://developers.openai.com/api/docs/changelog) — 組織設定の管理範囲。
- [Anthropic Claude Platform release notes（2026-12-04項目）](https://platform.claude.com/docs/en/release-notes/overview) — 一部のアップロードファイル検査のベータ。

非公開KB参照: `wiki/maps/approval-policy-patterns-and-escalation.md`、`wiki/maps/agent-deployment-gates-and-operational-risk.md`、`wiki/maps/private-mcp-boundaries-2026-11-23.md`。本文はこれらの参照がなくても一次資料と運用上の問いを追えるよう構成した。
