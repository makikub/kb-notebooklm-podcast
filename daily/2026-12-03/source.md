# 常時稼働エージェントと音声AI――「何をできるか」より「どこで止まるか」

2026年12月3日 JST。OpenAIとGoogleが12月2日に公開した一次情報を、承認の配置、長時間稼働の運用、証拠の質という観点から読む。これは提供者の告知を整理した読み物であり、導入効果を実測したレポートではない。

## 発表されたこと

OpenAIはdotsをChatGPT Plus、Pro、Business Standard、Business Premiumで世界的に利用可能とし、Enterpriseではデフォルト有効と発表した。欧州経済領域・英国・スイスへの拡大も記載している。継続的な責務を引き受けるアシスタントが、特定の上位プランからより広いユーザーへ届く変化だ。ただしプランでの提供と、自分の地域・ワークスペースで利用できることは同義ではない。[^dots]

OpenAIのSalesforceプラグイン拡張はベータ。Sales Cloudに加えMarketing Cloud、Revenue Cloudの作業を扱い、dotsが継続タスクの準備・更新を支援する。管理者はプラグイン接続と書込可否を管理し、Salesforceは接続アカウントの権限・業務ルール・承認を適用する。提案されたレコード更新は利用者が画面上で確認・承認する。委任を始めた後も、CRMの記録変更まで無条件に委ねる設計ではない。[^salesforce]

GoogleはGemini 4 LiveとLive Translateを発表。前者は前世代3.8 Live比で初回音声までの時間を3倍超短縮したと報告し、後者は70以上の言語でライブ翻訳を扱う。Google AI StudioとGemini Live APIへの展開、開発者向け2,000以上のプリセット音声などを記す。ただし速度・品質の数値は提供者の試験によるもので、利用者の通信条件や実際の業務フローを代表するとは限らない。[^gemini]

## 運用の境界をどう見るか

継続作業には「始めてよい仕事」「参照できるデータ」「外部システムへ書ける範囲」「都度止めて確認する操作」の四つの境界がある。KBの承認ポリシーマップは、低リスクの読み取り、助言レビュー、ブロッキングレビュー、人間だけが実行する高影響操作を分けている。dotsの購入承認やSalesforceのレコード更新承認は、役割と対象が異なる個別のゲートだ。[^dots][^salesforce]

音声応答が速くなると作業の開始は容易になるが、ツール呼出しが速いことと権限設計が安全であることは別問題。導入検証では、応答開始時間だけでなく、利用者に承認を求める箇所、承認拒否時の復帰、操作ログ、誤更新の巻き戻しを同時に記録したい。この提案は発表からの推論であり、両社がその検証結果を提供したという意味ではない。[^gemini][^salesforce]

## 導入前に確かめる三点

1. 自社プラン・地域・管理者設定で対象機能が実際に有効か。
2. 接続先のアカウント権限と、購入・CRM更新などの個別承認はどこで適用されるか。
3. 自社タスクの通信環境・言語・承認を含めた実測で、低遅延が有効性につながるか。

[^dots]: OpenAI, "Bringing dots to more people in ChatGPT" (2026-12-02), https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
[^salesforce]: OpenAI, "OpenAI and Salesforce expand partnership" (2026-12-02), https://openai.com/index/expanding-our-salesforce-partnership/
[^gemini]: Google, "Introducing Gemini 4 Live and Gemini 4 Live Translate" (2026-12-02), https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
