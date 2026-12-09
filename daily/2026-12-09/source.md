# エージェントに身分証を渡す前に、権限の境界を二重に見る

2026年12月9日｜AnthropicとGoogleの公式一次資料、非公開KBのデプロイゲート・マップに基づく読み物

## 共有鍵の問題は「誰が呼んだか」を曖昧にする
エージェントが人の代理でMCPサーバーや社内システムへアクセスするとき、全員で同じAPIキーを使えば、呼出元の区別や個別の失効が難しくなる。Anthropicが12月8日に紹介したWorkload Authorization Grant（WAG）は、この単位をエージェントごとに分ける提案だ。短命のcredentialを渡し、認可サーバーが信頼と権限範囲を確かめてaccess tokenを発行する。［1］

Claude Tagでpublic beta、Managed Agentsではprivate beta（hosted/self-hosted）という提供段階で、標準化済みの一般提供と混同しない。記事によるとIETF draftはAnthropicのほかOpenAI、Oktaなどの技術者が共同執筆している。［1］

## もう一つの境界：個別のエージェントを呼べるか
GoogleのGemini Enterprise実装記事は、同じアプリ内にあるIT担当と財務担当のエージェントを例に、機械呼出しへ二段階のIAMをかける。第一層はプロジェクトAPIへのDiscovery Engine User権限、第二層は対象エージェントへのAgent User権限。片方のエージェントを呼べても、他方には403を返すデモだ。広いEditor/Adminを与えるとrestricted sharingの境界を迂回し得る。［2］

GoogleはCloud Run等のService Account、外部workloadからの直接WIF、WIFからService Accountへのimpersonationという三通りを提示する。IAM policyの更新は全体置換なので、etag・version・既存bindingを保持する必要がある。手順の一部はPreviewだ。［2］

## 導入時に分けて確かめること
1. 誰の身元で実行するか：共有キーか、エージェント個別の短命credentialか。
2. どこまで触れるか：プラットフォームへの入口と、個別エージェント/ツールへの権限を分けて試す。
3. 無効化した後に止まるか：失効・監査・変更時の既存権限保持を実環境で測る。

この三点は非公開KBの `wiki/maps/agent-deployment-gates-and-operational-risk.md` と `wiki/maps/private-mcp-boundaries-2026-11-23.md` を今回の二つの資料に当てはめた整理である。WAGとGoogle IAMは別方式で、相互運用性や実運用でのリスク低減を記事だけで断定できない。［1］［2］

## 原典とKB内の根拠
［1］Anthropic, “Workload Authorization Grant: an open standard for secure agent access”, 2026-12-08: https://claude.com/resources/articles/workload-authorization-grant
［2］Google Developers Blog, “Securing machine-to-machine access to Gemini Enterprise agents”, 2026-12-08: https://developers.googleblog.com/securing-machine-to-machine-access-to-gemini-enterprise-agents/
［3］非公開KB: `wiki/maps/agent-deployment-gates-and-operational-risk.md`、`wiki/maps/private-mcp-boundaries-2026-11-23.md`、今回の二つのsource notes。原文の私的Xブックマークは含まない。
