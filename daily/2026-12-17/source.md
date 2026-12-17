# 危ないAIの能力は「誰に渡すか」で絞る

2026年12月17日｜Google・OpenAI・Anthropicの一次資料と既存KBマップ（承認ポリシー、デプロイゲート）から編纂した独立した読み物。公式の記述と、運用上の推論を分けて書く。

## 何が出たか
12月16日、Googleはサイバー防御向けのモデル「Gemini Titanium」を発表した。脆弱性の発見、悪用可能性の検証、侵入テスト、パッチ作成、マルウェア解析などに特化したモデルだ。誰でも使えるわけではなく、新しく作られた「Fairwind Beacon」という提供ティアを通じて、承認されたパートナーだけに提供される。[Google公式](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

その前日の12月15日、GoogleはMac版Geminiアプリの「computer use」（AIが画面を見て、クリックや入力を代わりに行う機能）を、有料プラン以外の利用者にも広げた。対象は米国・インド・日本・韓国の18歳以上の個人アカウントで、英語での提供だ。[Gemini Apps release notes](https://gemini.google/us/release-notes/?hl=en)

一方は最も強い能力を最も狭い相手に、もう一方は日常の操作能力を最も広い相手に渡している。並べると、AIの危険な能力をどこで制御するかという設計の違いが見える。

## Titaniumはどう絞られているか
Googleの記事によると、Fairwind Beaconの対象は次の人々に限られる。

- 承認された重要インフラ事業者
- 同盟国の政府
- 認可されたred team（攻撃役として防御を試すチーム）とセキュリティ研究の提供者

これらは追加の審査基準を満たす必要がある。従来の「Fairwind」ティアは残り、審査済みの企業やセキュリティ運用チーム向けに、より広い防御用途を引き続き提供する。

制御の置き方も具体的だ。化学・生物・放射性物質・核（CBRN）の脅威に対する保護と、モデルの蒸留（出力を使って別のモデルを作ること）への対策はどのティアでも常に有効のまま。サイバー悪用を防ぐ制御だけが、Beacon内の認可されたテスト向けに設定を変えられる。価格は入力100万トークン当たり6ドル、出力30ドル。今後、自動パッチ作成エージェントCodeMenderでもBeaconの利用者向けに提供するという。

性能について、Googleは多くの数字を挙げている。ChromiumのコードベースでCodeMenderと組み合わせ、これまで知られていなかった脆弱性を140件見つけた。5組の研究者に48時間試してもらったところ、重要なシステムで100件を超えるゼロデイ（未公表の脆弱性）が報告され、責任ある開示の手続き中だという。ただしこれらはベンダー自身の発表で、第三者による検証は示されていない。

## 同じ形は他社にもある
「能力の強いモデルを、審査した相手にだけ渡す」という形は、Googleだけのものではない。KBには次の先行例がある。

- OpenAIの`gpt-6-cyber`（2026年11月）は、APIの変更履歴で認可環境での脆弱性調査を用途とし、公式モデルページはDaybreak Redへのアクセスと組織の承認を利用条件としている。[OpenAI API changelog](https://developers.openai.com/api/docs/changelog)・[モデルページ](https://developers.openai.com/api/docs/models/gpt-6-cyber)
- Anthropicは2026年10月、審査されたセキュリティ専門家向けのCyber Verification Programを3段階に拡張した。[Anthropic公式](https://www.anthropic.com/news/cyber-verification-program)

三社とも、危険になり得る能力の制御を「モデルが拒否するかどうか」だけに頼らず、「誰が、どのティアで使うか」という利用者の審査に置いている。

## 広げる側の制御：画面とアプリと確認
Mac版Geminiのcomputer useは逆に、無料の利用者まで広がった。release notesによると、制御は次のように置かれている。

- AIは専用の仮想ディスプレイで動き、利用者の画面とカーソルは占有しない。
- Geminiがアクセスできるアプリを利用者が選ぶ。
- チャットで動作をライブで見られ、ワンクリックでいつでも止められる。
- 機微な操作の前には確認を求める。

利用者を審査しない代わりに、操作できる範囲（どのアプリか）、見える化（ライブ表示）、止める手段（停止）、重要な操作の手前の確認を製品の側に組み込んでいる。

同じ週、OpenAIもChatGPTのrelease notesで、dot（ChatGPT上のエージェント）にメールアドレスを持たせる機能をPlusで公開した。本人に代わって他の人へメールを送ることもでき、送信先と内容をすでに承認していれば、再確認なしで送る。既定では本人をCCに残す。[OpenAI release notes](https://openai.com/products/release-notes/) 確認を毎回求めるのではなく、一度の承認で範囲を決めて、その後の監視をCCで残す設計だ。

## 推論：どこに承認を置くか
ここからは編者の推論である。

KBの承認ポリシーのマップは、「このエージェントに承認が必要か」ではなく「承認をどこに置くか」を問うべきだと整理している。取り返しのつかない操作の前、作業を止める時点、環境の準備段階、繰り返し失敗した後のエスカレーション、といった置き場所がある。

今回の二つの動きは、この置き場所の選び方の例として読める。

1. **能力が強く、被害が広く及ぶ場合は「渡す前」に置く。** Titaniumのように、利用者の審査とティアで入口を絞る。モデルの中の制御は、CBRNのように常に必要なものと、用途に応じて変えるものに分ける。
2. **能力を広く配る場合は「操作の手前」と「見える化」に置く。** computer useのように、操作できる範囲を選ばせ、動作を見せ、止められるようにし、機微な操作の前に確認を挟む。
3. **一度の承認で範囲を決めるなら、記録を残す。** dotのメールのように、承認済みの範囲では再確認を省き、その代わり本人をCCに残す。

自分の組織でエージェントに権限を渡すときも、同じ問いが使える。この能力の被害はどれだけ広く及ぶか。広いなら、使う人とティアを先に決める。狭いなら、操作できる範囲と止める手段を製品側で用意する。そして、確認を省く範囲には必ず記録を残す。

## 限界
- Titaniumの性能と発見件数はGoogle自身の発表で、第三者の検証は示されていない。Beaconの審査基準、監査ログ、違反時の停止手続きは記事から読めない。
- computer useの英語以外の言語対応は記載されていない。
- 推論の節は、公式資料にない編者の解釈である。

## 出典
- Google「Introducing Gemini Titanium for frontier cyber defense」2026年12月16日 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- Google「Gemini Apps release notes」2026年12月15日の項目 https://gemini.google/us/release-notes/?hl=en
- OpenAI「Release notes」2026年12月15日の項目 https://openai.com/products/release-notes/
- OpenAI「API changelog」2026年11月5日の項目 https://developers.openai.com/api/docs/changelog
- Anthropic「Cyber Verification Program」2026年10月6日 https://www.anthropic.com/news/cyber-verification-program
