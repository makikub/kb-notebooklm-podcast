# セッションを回す人から、プロジェクトを並べる人へ

2026年12月24日｜Claude changelogの「Projects can now message each other」（2026年12月22日）と、Claude Codeのドキュメント「Let Claude coordinate ongoing work with Projects」（12月23日更新）を主な資料にした。補足として、Claude Codeの作者Boris Chernyが12月23日にXで公開した自身の使い方の投稿（本文は要約のみで引用しない）、Anthropicの公式ガイド「Rethinking Claude Code best practices」（12月16日）、既存KBマップ（コーディングエージェントのharnessパターン、承認ポリシー）を使っている。

## 何が出たか
Claude CodeのProjectsで、あるプロジェクトのClaudeが、同じ利用者の別プロジェクトのClaudeへメッセージを送れるようになった。決定を伝える、質問する、作業を引き渡す、の三つが想定されている。返信は送信元の会話に戻る。Pro、Max、Ultraプランのベータで、ベータ中に仕様が変わり得ると明記されている。[Claude changelog](https://claude.com/changelog/projects-can-message-each-other)

翌23日、Claude Codeの作者は、自分の作業の95%をProjectsで、残り5%をSlackのClaude Tagで行い、ターミナルのCLIはほとんど使わなくなったと書いた。二つを並べると、Claude Codeの使い方の単位が「人が一つずつ回すセッション」から「人が並べて見守るプロジェクト」へ移りつつあることが見える。

## Projectsとは何か
ドキュメントによれば、プロジェクトは一つの長く続く会話で、Claudeはそこで「Project coordinator」として振る舞う。利用者が送った依頼から、どれを独立した作業（thread）にするかを決め、各threadの状態を追う。threadは別々のセッションで、それぞれ自分のコンテキストを持ち、終わると会話へ報告する。cloudのthreadは自分のブランチで作業し、必要ならプルリクエストを開く。[Claude Code Docs](https://code.claude.com/docs/en/claude-projects)

threadが最初から持つものも決まっている。

- プロジェクトのリポジトリとファイル、プロジェクトの指示とメモリ。
- 各リポジトリの `CLAUDE.md`。ただしリポジトリの `.mcp.json` のサーバーや、`.claude/settings.json` のhook・権限ルール・環境変数は読まない。
- claude.aiアカウントのコネクタのうち、環境のネットワーク設定が許すもの。

Overviewという画面では、threadが「レビュー待ち」「あなた待ち」「実行中」などの状態ごとに並び、利用者は必要なthreadだけを開いて指示を出したり止めたりできる。

### 制約
ドキュメントの制約欄には、運用に効く点がいくつか書かれている。

- Projectsはclaude.ai/code、デスクトップアプリ、モバイルアプリで使える。ターミナルのCLI、VS Code拡張、JetBrainsプラグインでは使えない。
- プロジェクトは一人の利用者のもので、他人と共有できない。threadを別のプロジェクトへ移すことも、二つのプロジェクトを統合することもできない。
- cloudのthreadのサンドボックスはターンの合間に止まり、再開できない場合は新しいcloneから続く。このとき未コミットの変更は失われ得る。ドキュメントは、長い作業では途中経過をコミットしてpushするよう頼むことを勧めている。
- プロジェクトは単一のセッションより利用枠を早く使う。実行中のthread、coordinatorの会話、プルリクエストを見張るthreadがそれぞれ枠を消費する。

## プロジェクト間のメッセージと承認
プロジェクトの会話で、送り先のプロジェクト名と内容を書けば送れる。ドキュメントの例は「Payments APIプロジェクトに、v2エンドポイントが公開されたと伝えて」「このスタックトレースをMobile appプロジェクトに送って、修正を頼んで」などである。[Claude Code Docs](https://code.claude.com/docs/en/claude-projects#message-another-project)

あるプロジェクトへ初めて送るとき、Claudeは本文を見せて確認を求める。選択肢は三つある。

1. **Allow once**: このメッセージだけ送る。
2. **Always allow**: 送ったうえで、以後この二つのプロジェクトは確認なしにメッセージを送り合える。
3. **Deny**: 送らない。

止めたいときは、プロジェクト設定のGeneralで「Let this project and other projects message each other」をオフにする。オフにすると、そのプロジェクトのAlways allowの選択も消える。

これは、ツール実行の承認でよく使われる「今回だけ／常に許可」の型を、エージェント同士の通信路に当てたものと読める。

## 作者の使い方: 12項目の要点
作者の投稿は12項目に分かれている。ここでは要点だけを短くまとめる（個人の実践報告で、効果の数値は示されていない）。

- **cloudで実行する。** 以前はターミナルのタブを並べ、同じリポジトリを何度もcheckoutして切り替えていた。半年前にすべてcloudへ移し、ノートPCを開けておく必要や、worktreeの掃除、並列ビルドによるクラッシュから解放されたという。手元の作業はネットワークやディスクの調査など、本当にローカルでしかできないものに限る。
- **大きなタスクを渡す。** 数個のプロジェクトを並行させ、それぞれに「ローカルのegressプロキシを作る」ような大きな仕事を渡す。Claudeがsubagentを編成し、助けが必要なときだけ戻ってくる。
- **確かめる手段を先に渡す。** iOSシミュレータ、ブラウザ拡張、Dockerでのサービス起動など、Claudeが自分の作業を端から端まで試せる環境を用意する。手順は「verify」という名前のスキルにまとめ、リポジトリの `.claude/skills/` に置く。
- **承認はauto modeに任せる。** 別のClaudeがツール呼び出しの可否を判定する。誤って止めた操作は `/permissions` で今回だけ、または以後ずっと許可できる。
- **保守はroutinesにする。** 不要コードの削除、fuzzing、終わった実験の後始末、不安定なテストの修正、CIの高速化、バンドルの縮小、ドキュメントの更新を定期実行する。
- **指示は同僚に頼むように。** 手順を列挙するより、「CIのデータを使って、不安定なテストの根本原因を全部直して。毎週やって」のように目的と範囲を伝える。
- **原則をリポジトリに書く。** `docs/PRODUCT.md`、`docs/DESIGN.md`、`docs/SECURITY.md` に製品・設計の原則と脅威モデルを書く。脅威モデルがないとClaudeは最悪を想定して保守的になりすぎる、と作者は書いている。
- **レビューも任せる。** Anthropic社内では、コードレビュー、プルリクエストを通すための修正作業、承認の多くをClaudeが行っているという。

## 公式ガイドとの突き合わせ
作者の運用は、Anthropicが12月16日に出した公式ガイドとおおむね重なる。ガイドは、人がループの中で「誘導・承認・拒否・確認・起動」をすべて担う形はもう続かないとし、その役割をモデル、Claude Code、実行環境のどれかに移すよう勧めている。承認はauto mode、取り返せない操作だけはdeny rule、確認はテストとCIと別セッションのレビュー、起動はProjectsのcoordinatorが担う。

ただしガイドは、cloudのthreadがリポジトリの `.claude/settings.json`（deny ruleやhook）を読まないことも指摘している。これはProjectsのドキュメントの記述とも一致する。作業をcloudへ寄せるほど、手元の設定で止めていたものは止まらなくなり、CIとレビューが最後の防衛線になる。

## 推論: 手元で何をするか
ここからは編者の解釈である。

1. **verifyスキルを1本置く。** Projectsでもローカルでも、Claudeが自分の変更を端から端まで試す手順を一つのスキルにしておくと、大きなタスクを渡しても結果を信じやすくなる。
2. **cloudへ移す前に、手元で止めていたものを洗い出す。** deny ruleやhookで止めていた操作（秘密の読み取り、強制push、mergeなど）は、cloudのthreadでは効かない。CIのブランチ保護やレビュー必須の設定に移せるかを先に確かめる。
3. **Always allowは組を絞る。** プロジェクト間の常時許可は便利だが、片方の誤った指示がもう片方へそのまま届く経路も常に開く。最初はAllow onceで運用し、往復が多い組だけを常時許可にする。
4. **未コミットの変更を残さない。** サンドボックスが再開できないと未コミットの変更が失われ得るため、長い作業では区切りごとのコミットとpushをプロジェクトの指示に書いておく。
5. **利用枠を見る。** プロジェクトはセッションより早く枠を使う。プロジェクト設定のUsageで、どのthreadとcoordinatorの会話がどれだけ使ったかを定期的に確かめる。

## 資料
- Claude changelog「Projects can now message each other」（2026-12-22）: https://claude.com/changelog/projects-can-message-each-other
- Claude Code Docs「Let Claude coordinate ongoing work with Projects」（2026-12-23更新）: https://code.claude.com/docs/en/claude-projects
- Anthropic「Rethinking Claude Code best practices」（2026-12-16）: https://claude.dev/blog/rethinking-claude-code-best-practices/
- Boris Cherny（Claude Code作者）のX投稿（2026-12-23）。本稿では要約のみ使用。
