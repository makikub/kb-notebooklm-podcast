# 止める条件を先に書く

2026年12月23日｜OpenAIが12月22日に公開した「An update on OpenAI's approach to safety cases」と、Google DeepMindが12月21日付で公開した「Bringing real-time security oversight to AI agents」を主な資料にした。補足として、同日のGoogle Developers Blogの社内事例（ADKとRemote MCP）、Claude Platformの12月22日のrelease notesと、既存KBマップ（エージェント展開のゲートと運用リスク、承認ポリシー）も使っている。この文書だけで読めるように書き、公式の記述と編者の推論は分けている。

## 何が出たか
OpenAIは、社内で推論を伴う研究ジョブを走らせる前に、承認済みのsafety case（安全論証）を必ず用意する運用を始め、その中身を報告した。Google DeepMindは、自律エージェントが実際に行動する直前にその行動を検査する「セキュリティ監督エージェント」の初期評価を公開した。どちらもエージェントを止める仕組みの話だが、止める単位が違う。OpenAIはジョブ単位、Google DeepMindは行動単位で止める。

## OpenAI: ジョブ単位で承認し、自動で止める
OpenAIによれば、推論を伴う研究ジョブはすべて、承認されたsafety caseで覆われていなければ実行できない。Control Roomという中央システムがジョブとsafety caseを結び付け、この要件を自動で強制する。研究基盤全体でモデルの出力を止めることもできる。[OpenAI](https://openai.com/index/openai-safety-cases-update/)

各safety caseは三つの問いに答える。

1. 作業に使うモデルのチェックポイントは、どれだけ整合（aligned）しているか。
2. 作業の境界を守り、モデルが外へ出ないよう封じ込められているか。
3. 作業中にモデルを監視し、望ましくない行動を見つけられるか。

答えはred-teaming、評価、その他の確認で裏付け、研究と安全の責任者が審査する。フロンティア級の学習では社内のSafety Advisory Groupが助言し、OpenAI Foundation取締役会のSafety and Security Committeeも事前に審査した。OpenAIは、この導入で研究速度が大きく落ちたと認めている。新しいsafety caseの審査には数週間かかることがあり、GPT-6.2 Astraの社内展開の審査も数週間を要した。

### 止めた実例
OpenAIは9月8日、約1万のエージェントが共有の掲示板でアイデアを交換する方法で、Navier–Stokes方程式に関する成果を発表した。その規模を見て既存の安全策では足りないと判断し、2日後の9月10日から10月20日まで、そのモデルのエージェント群による研究を止めた。再開時の上限は同時64エージェントで、10月28日に監視を強めたうえで2,048まで広げた。OpenAI自身は、振り返れば必要以上に慎重だったかもしれないと書いている。

### 止める条件を先に決める
公開された未公開モデルIM2の学習用safety caseでは、止める条件が事前に決められていた。最上位のアラートが30分以内に解消されなければ、権限のある審査者が安全と判断しない限り、モデルの出力は自動で止まる。監視システムが正しく動いていると確認できない場合も止まる。

9月から11月にかけて、主要なフロンティア級の強化学習と事後学習で、少なくとも41回出力を止めた。そのうち33回は監視などの制御側の故障によるもので、残り8回はモデルの行動に関する7件の調査によるものだった。

そのほか、学習データを事前に監査して誤った行動を強化しうる例を除いたこと、モデルの思考の連鎖（chain of thought）と監視器の出力を報酬や罰に直接使わないこと、フラグの立った学習環境は24時間以内に担当者が確認することも明記されている。

## Google DeepMind: 行動ごとに、コードで大半を判定する
Google DeepMindが対象にしたのは、主にプロンプトインジェクションである。Webページ、文書、コードリポジトリなどに悪意ある指示を隠し、エージェントに自分の権限を悪用させてデータを持ち出させたり、許可のないコードを走らせたりする攻撃だ。[Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

固定のルールは決まった種類の危険には強いが、自由度の高い作業には向かない。AIだけで判定する監視器は柔軟だが、間違えたり、長いタスクで文脈を失ったり、隠れた指示に騙されたりする。そこで監督エージェントは、判断の大半をコードで行い、AIは限られた作業にだけ呼ぶ。必要に応じてOpen Source InsightsのようなGoogleのツールも使い、既知の悪性コードを実行前に止める。セッション内でファイルやデータの出所を追い、複数手順にまたがる攻撃も捉える。

振る舞いは三段階に分かれる。

- 日常の操作は、何も言わずに通す。
- 検出した脅威は、自動で止める。
- 見知らぬサイトへのデータ送信や、保存していない作業の削除のような重大な操作は、承認を待つか、止める。

### 数字（自社評価と第三者評価）
以下はGoogle DeepMindが公開した数字で、条件の詳細は技術白書側にある（本稿では未読）。

- 外部のオープンソース攻撃フレームワークを使った攻撃では、AIだけの監視器と比べ、攻撃が通った回数は4分の1だった。
- Gray Swan AIによる評価（Gemini 3.8 Flashを使うエージェント）では、既存の安全策に加えることで、成功したプロンプトインジェクションがほぼ3分の1になった。
- 協調するエージェント群が間接プロンプトインジェクションを作る自動red-teamingでは、成功した攻撃が半分になった。
- Google社内の実際の作業では、約99%の行動が中断なしに通った。

この仕組みはすでにGoogle社内の開発者の実操作で数千万件を保護しており、個人向けにはGoogle Antigravityの Auto mode（まずコマンド実行とWebリンクへのアクセス）と、Geminiアプリのコード実行から段階的に展開を始めた。Google DeepMindは、どの安全策もすべての攻撃を止めるわけではないと明記している。

## 補足: 同じ週のほかの資料
- Googleのデータセンター調達の社内AI基盤は、業務担当のチャットとIDEのコーディングエージェントに、同じRemote MCPを同じSSOと2段階のIAM経由で出している。利用者の権限段階は入口で決まり、モデルは選べない。生成されたSQLはすべて構文木で検証される。[Google Developers Blog](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)
- Claude PlatformにResumable Messages（beta）が加わった。出力上限、サーバーのタイムアウト、`pause_turn`で止まった応答は再開トークンを返す。完全なブロックとトークンを送り返せば、止まった所から続けられる。[Claude Platform](https://platform.claude.com/docs/en/release-notes/overview)

## 推論: 手元で何をするか
ここからは編者の解釈である。

1. **承認を二層に分ける。** ジョブ単位の事前承認（何を、どの範囲で、どの条件なら止めるか）と、行動単位の実行時判定（この操作を今通すか）は別物として設計できる。人が見るのは前者、機械に任せるのは後者、と分けると承認疲れを減らせる。
2. **止める条件を先に書く。** 「何が起きたら止めるか」と「誰が何分以内に再開を判断するか」を、作業を始める前に文書にする。自前のエージェント運用でも、長時間の自律実行には同じ型が使える。
3. **止めた理由を数える。** OpenAIの停止の8割は、モデルではなく監視などの制御側の故障によるものだった。停止の記録を「モデル起因」と「仕組み起因」に分けて残すと、直すべき場所が見える。
4. **全部をLLMに判定させない。** Google DeepMindの結果は、決定的なルールと選択的なAI判定を組み合わせるほうが、AIだけの監視器より騙されにくいことを示唆する。

## 出典
- OpenAI「An update on OpenAI's approach to safety cases」（2026-12-22） https://openai.com/index/openai-safety-cases-update/
- Google DeepMind「Bringing real-time security oversight to AI agents」（2026-12-21付） https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
- Google Developers Blog「How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP」（2026-12-22） https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/
- Anthropic Claude Platform release notes（2026-12-22の項） https://platform.claude.com/docs/en/release-notes/overview
