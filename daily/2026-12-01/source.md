# 長時間エージェントは「止める・見張る・確かめる」を分ける

2026-12-01｜KB読書ノート

エージェントを長く動かすとき、費用、実行中の逸脱、生成物の品質は一つの「監視」で解決しない。背景となる知識マップは、三つの境界を分けている。以下では原典だけでも読めるよう要点と限界を記す。

## 1. 資源：セッションを残し、計算を休ませる
Googleの設計記事は、会話/作業状態としてのsessionと実行workerを分離し、アイドル時にactorをsuspendして計算資源を返す方法を説明する。resume時にはファイルを復元するが、プロセスは再起動する。100エージェントでnode費用が40%下がる例は、2 prompts/hourなどを固定した試算であり、組織一般の実測値ではない。[Google Developers Blog](https://developers.googleblog.com/agents-are-sessions-not-requests-size-gke-node-pools-for-ai-agent-sessions/)

## 2. 行動：事後検知を権限管理と混同しない
GoogleのAgent Anomaly Detectionは、traceで想定外のツール操作を調べるPrivate Preview。公式ハンズオンの模擬ケースでは過剰権限のデータ取得を検知する。デモの判定は本番での検出率ではなく、検知が既存の最小権限や機密の隔離を代替するわけでもない。telemetryの保管地域と内容も導入前に確認する。[Google Developers Blog](https://developers.googleblog.com/securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection/)

## 3. 成果：最新コミットを実行して確認する
Claude Codeチームの実践記事は、生成したテストだけに頼らずE2E、性質テスト、旧実装との差分テスト、実アプリでの確認を組み合わせる。レビュー規則は変更対象ブランチではなくbase側から読み、古いコミットでの合格を成果としない。内部の改善値はそのチームの報告で、他組織に一般化できない。[Claude developer blog](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

## 使い方：三つのゲートを別々に測る（ここから推論）
1. アイドル時のみ駐車し、ピーク時の要求量と同じCPU保証の下で費用を比べる。
2. 監視は逸脱の発見、権限は逸脱の予防と区別する。アラートの欠損も監視する。
3. 変更ごとに最新コミットのE2Eと権限境界の確認を残す。失敗時は人へ引き継ぐ。

削減率、検出率、レビュー効果をこのKBでは実測していない。導入判断は自分たちの負荷・データ・失敗例での小さな試験から始める。

## 原典
- Google Developers Blog, “Agents are sessions, not requests” (2026-11-16): https://developers.googleblog.com/agents-are-sessions-not-requests-size-gke-node-pools-for-ai-agent-sessions/
- Google Developers Blog, “Securing your agents” (2026-11-16): https://developers.googleblog.com/securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection/
- Claude developer blog, “How the Claude Code team thinks about verification” (2026-11-16): https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
