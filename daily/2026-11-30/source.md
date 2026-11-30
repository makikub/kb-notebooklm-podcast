# AIの知識は、ファイルだけで持ち運べるか — Markdown WikiとOKFの境界

## なぜ「読めるMarkdown」だけでは足りないか

AIエージェントが参照する知識を、原資料、要点、概念、全体像の順に編む。これは毎回検索結果から考え直すより、判断の足場を残せる。ただし、別のエージェントへフォルダを渡したとき、「これは出典か、古い結論か、今も使ってよい手順か」はファイル名だけでは分からない。

この文章は、実際のMarkdown型KBにある `raw/ → wiki/sources/ → concepts/ → maps/ → navigation/` の経路を題材に、**持ち運びと信頼は別の課題**だと考える。以下は公開一次資料に基づく仕様の説明と、KBの運用に関する提案を分けて記す。

## OKFが共通化するもの

Google Cloudが2026年6月に発表したOpen Knowledge Format（OKF）v0.1は、MarkdownとYAML frontmatterを使う交換形式だった。概念ファイルの必須フィールドは `type`。ディレクトリとリンクを利用して、エージェントが読む経路を構成する。[1]

2026年11月18日発表のv0.3は、複数の作成者・消費者を意識して適合規則を明確化した。`type`のないMarkdownファイルはOKFコンシューマーがスキップし、古い検証は現在の信頼階層を押し上げない。出典、鮮度、ライフサイクルを扱う仕組みも拡充した。[2][3] **これはv0.1当時の仕様と同一ではない。**

## 小さく試すなら

以下は仕様の義務ではなく、KBへの適用案だ。

1. 新規・更新ノートから `type` を付ける。既存文書を一括で書き換えない。
2. 一つの概念から元資料まで辿れるリンクを検査する。リンクがあるだけで、主張の正しさを保証しない。
3. 検証日と変更履歴を区別する。内容を編集した後、古い人手確認を「現行の確認済み」と見なさない。
4. 別エージェントで小さな束を読み、未対応フィールドやリンクの扱いを確認してから範囲を広げる。

このKBには2026年6月17日時点のv0.1準拠状況を記録したmapがある。しかしその件数を現在のv0.3適合状況とは扱えない。**現行の準拠率は未測定**である。

## 結論

ファイルとして移せることは出発点。役割、出典、鮮度、変更後の再検証がそろって初めて、別のエージェントが安心して再利用できる。OKFを採用するなら、全面移行を宣言するより、まず一束のノートで読み書きと検証を試すのが堅実だ。

## 出典と限界

[1] Google Cloud, “How the Open Knowledge Format can improve data sharing,” 2026-06-12: https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing

[2] Google Cloud, “What’s new in OKF v0.3,” 2026-11-18: https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3

[3] Open Knowledge Format, specification v0.3: https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md

構成の題材: KB内 `wiki/maps/okf-adoption-for-knowledge-base-llm.md`（2026-06-17時点のv0.1判断）、`wiki/concepts/compiled-wiki.md`、`wiki/maps/research-os-query-paths.md`。これらは公開サイトへ原文転載せず、本文中で概念と時点のみ示した。現行KB全体のOKF適合率、異なるコンシューマー間の相互運用性は未検証。
