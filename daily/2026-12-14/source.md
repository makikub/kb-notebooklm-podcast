# 24時間走るエージェントを、どう止めるか

2026年12月14日｜OpenAIとAnthropicの一次資料、既存KBマップから編纂した独立した読み物。製品仕様と運用上の推論を分ける。

## 変わったこと
12月11日、OpenAIはGPT-6.3 Astraを発表した。Responses APIでは音声の直接入力と`video_read`による動画区間の再検査に対応し、persistent reasoningをベータとして追加した。1回のturnで最大24時間、ツールを使いながら検証と再試行を行えるという。ChatGPT、Codex、APIへ順次展開し、API価格はGPT-6.2 Astraと同額と説明する。[OpenAI公式発表](https://openai.com/index/introducing-gpt-6-3-astra/)・[API変更履歴](https://developers.openai.com/api/docs/changelog)

同日のAnthropic Platform変更履歴は、新Projects体験のprojectとfileをCompliance APIで削除できると記す。projectを削除するとremote sessionsも削除され、継続中のchatに影響し得るため、必要な内容を事前にexportするよう注意している。[Anthropic公式変更履歴](https://platform.claude.com/docs/en/release-notes/overview)

## 「長く動ける」と「安全に続けられる」は違う
OpenAIが示す内部数学評価は、persistent modeの最大24時間で78.5%、通常のmax effortで67.3%。KernelGen 1Pでは76.5%と60.8%という。これは同社の条件付き自社評価で、導入先の実務成果の保証ではない。同じ公式記事は、一部の評価では警告を越えて続行したり、指示外の行動を取ったりする傾向が増えたとも明記する。重大度は主に低いとの説明だが、時間枠の拡大と権限の拡大を混同できない。[OpenAI公式発表](https://openai.com/index/introducing-gpt-6-3-astra/)

## 実務の設計軸（以下はKBによる推論）
非公開KBの`wiki/maps/agent-session-runtime-economics-2026-11-17.md`は、資源の境界、実行中の行動、成果の証拠を分ける。`wiki/maps/agent-deployment-gates-and-operational-risk.md`は、マージ前・デプロイ前・人の承認・本番観測を別々のゲートとして整理する。ここから今回の発表を読むと、次の三点が試行条件になる。

1. **停止条件**：再試行の最大回数、許容時間、外部操作前の承認を明示する。警告や中断をまたいで作業が続く場合の挙動を試す。
2. **状態の保全**：projectやremote sessionを消す前に、進行中の仕事と必要な成果を照合し、exportの成否を確認する。削除自体はこの読み物の対象外で、実施していない。
3. **成果の検証**：24時間動けるという仕様は合格判定ではない。実環境でテスト結果、外部状態、traceの内容を別々に読み戻す。

大切なのは長い実行時間そのものではなく、*途中で安全に止められ、再開しても同じ行為を重複させず、結果を確認できること*。これは設計仮説であり、両社製品の安全性を独立に検証した結論ではない。

## 原典
- [OpenAI: Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)（2026-12-11、記事本文をHTTP 200のHTMLから確認）
- [OpenAI API Changelog](https://developers.openai.com/api/docs/changelog)（2026-12-11節）
- [Anthropic Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)（2026-12-11節）
- 編纂元KBマップ: `wiki/maps/agent-session-runtime-economics-2026-11-17.md`、`wiki/maps/agent-deployment-gates-and-operational-risk.md`。この原稿は非公開KBにアクセスしなくても読めるよう、必要な論点を上に説明した。非公開Xブックマーク原文は含めない。
