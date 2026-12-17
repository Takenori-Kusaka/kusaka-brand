# 05 スライドの意匠と識別性 ── 調査の要旨(2026-11-26)

BDR-0006 改訂 2 と BDR-0007 の根拠。5 つの調査(デザインシステムのスライド、識別資産と個人の視覚の一貫性、日本の伝統色の現代の使い方、カームテクノロジー、このブランドの内部文書)を要約し、出典を残す。【事実】【推論】【未検証】を分ける。

## 0. 結論

- 「既製に見えるのはブランドの色が少ないからだ」という診断(BDR-0006 改訂 1)は外れていた。このブランドの論理では、色の量を増やすほど既製に近づく
- 日下らしさは藍そのものではなく、**藍(機械)と丹(人が触る境界)という意味の対が、生成りの静かな地の上に、決まった形(ループ、ゲートの点、点線の環)で現れること**にある。その型は、すでに記事のキービジュアルに出ている
- スライドの仕事は新しい顔を作ることではなく、キービジュアルの文法を決まった位置で繰り返し、認知を 1 つの顔に集めること【推論】

## 1. 初版と改訂 1 が既製に見えた理由

- 【事実: 計算値】地の生成り paper.100 `#fbfaf5` は純白に対して 1.05:1 で、画面ではほぼ白に見える。象牙 paper.200 `#f8f4e6` は 1.10:1
- 【事実: トークン値】藍の淡 ai.100 `#e9edf5`・ai.200 `#d6dbe4` は、墨の淡 ink.100 `#e9edf6`・ink.200 `#d7dbe3` と 16 進で 1 しか違わない。OKLCH の明度を固定し、彩度を sRGB に入るまで落とす段の生成方式の帰結
- 【推論】初版は「白地・紺の文字・灰の罫」で Office や Bootstrap 系の既定に近く、丹がほとんど現れなかった。改訂 1 は紺の全面を足して、別の既定(企業の紺のテンプレート)に移った
- 【事実】ai.800 `#253d73` は和色大辞典の紺色を基準にしている。JIS 慣用色名では紺色が 6PB(紫寄り)、藍色が 2PB。文字と線に使う限り問題はないが、全面に塗ると「ネイビー」の連想が最も強く出る【推論】

## 2. デザインシステムのスライドと色の比率

- 【事実】成熟したブランドの多くは色の比率を数値で縛らず、役割で縛る。IBM は「グレーが支配的、青は主アクション色、その他は控えめに」と書き、パーセンテージを書いていない。よく引かれる「IBM 70/20/10」は公式資料で確認できなかった。Atlassian も比率を公開していない。GitLab は「白と Charcoal 以外の色を文や大量の本文に使わない」と用途で縛る
- 【事実】NN/g の 60-30-10 は、主色と二次色をニュートラル寄りにすることを前提にした経験則。起源や実証研究は確認できなかった
- 【事実】表紙と中扉をブランド色の全面にし、本文を白地にする型は広く使われている(IBM の Blue 60 の面、デジタル庁デザインシステムを資料に応用した実践例)
- 【事実】Duarte は読む資料(Slidedocs)に白か明るい地を勧め、暗い地を「よりフォーマルな」投影用として対比している。1 ページ 175 語まで、目次・ページ番号・セクション見出しを持つ
- 【事実】Fowler の Infodeck は、各ページに大きな一文の要旨(lede)と短い詳細を置き、図を主役にし、ビルドやトランジションを使わない

## 3. 識別資産

- 【事実】識別資産(Romaniuk / Ehrenberg-Bass)は「ブランド名以外で、カテゴリの買い手の記憶にブランドを呼び起こす要素」。どれだけ多くの人が結びつけるか(Fame)と、そのブランドだけを指すか(Uniqueness)で評価し、後者をより重視する
- 【事実】色は単独では弱い。計測会社の調査では、約 100 の単色・配色のうち正答率が 50% に届いたのは 2 つだけで、色は他の資産をつなぐ補助役になる
- 【事実】テックの青は「他のすべての技術ブランドについても同じことを言ってしまう」という論説がある(数値の根拠は無い)
- 【推論】個人は広告で Fame を買えない。少数の要素を全媒体で長く繰り返すしかない。繰り返す要素は、すでに露出しているキービジュアルの文法にする
- 【事実】Tufte は色の節約そのものを様式にしている(色は図版のためにとっておき、リンクも下線で示す)
- 【未検証】識別資産の枠組みを個人の技術資料に当てはめた研究は無い。識別性の効果も測っていない

## 4. 日本の伝統色の現代の使い方

- 【事実】東京2020 エンブレムは藍一色を白地に置いたインクとして使い、印刷の色の数値まで形の比率に結びつけた。虎屋(葛西薫)は「白餡と黒餡の二色」を守り続けることで表情ができると語っている
- 【推論】藍は「広い面を塗る色」ではなく、白地・紙の地に置く「インクの色」として使われる例が多い。意図して選んだ色に見えるかは、色そのものよりルールの一貫性で決まる
- 【事実】丹は辰砂の顔料で、縄文時代から魔を祓う神聖な色として使われ、鳥居などの境界に置かれた
- 【事実】和風テンプレートに見える典型は、くすみ和色の多色使い、金、背景の文様、毛筆書体の重なり。このブランドはこれらをすでに避けている
- 【事実: 計算値】丹 human.500 を藍 ai.800 の上に置くと 2.98:1 で、非文字の 3:1 に届かない。生成りの上では human.500 が 3.38:1、human.600 が 5.41:1、藍が 10.08:1

## 5. カームテクノロジー

- 【事実】Weiser & Brown(1995)の核は、注意の中心と周辺の往還と、"encalm and inform"。情報を減らせではなく、周辺を広げても情報過多にしないことを求める。"Open offices force too much to the center."
- 【事実】Amber Case の 8 原則。原則 4「機械は人のように振る舞わず、人は機械のように振る舞わない。それぞれの最良を増幅する」
- 【事実】Mankoff ほか(CHI 2003)のアンビエントディスプレイのヒューリスティクス: "just enough" の情報量、状態の意味の一貫、詳細へ移りやすく。草案の項目「意匠が環境とぶつかって気づかれてはならない」
- 【事実】Calm Tech Institute(2024 年設立)は 81 項目・6 カテゴリで製品を審査する。全文は非公開。「周囲より明るい青い光は落ち着かない」
- 【推論】画面では、中心を 1 つに絞り、出典・番号・現在地を周辺に小さく置く。高彩度の広い面を作らず、アクセントは点・線・小さな面で使う。動きは使わない。丹は「人が判定する」というデータの変化を表す信号にする
- 【事実】批判: Rogers(2006)は calm より人を能動的に関与させる体験を重視すべきだとした。【推論】丹で示す人の場所を静かな全体の中に限定して置くことで、両者を両立できる

## 6. 未検証のまま残るもの

- 改訂 2 がオーナーの「日下らしさ」に合うか(試作を見てもらうまで分からない)
- 面積の数字(キービジュアルの生成りは約 7 割、藍は 1 割強、丹は 1 割弱)は目視の概算で、画素で測っていない
- paper.100 と paper.200 の温度差が実際の画面(ノート PC、Docswell の表示)でどう見えるか
- 確かめる方法: QA の画像から生成り・藍・丹の画素の比を測る検査を足す。名前を伏せた表紙と内容の数枚を知人に見せ、誰の資料か当ててもらう(促さない想起)

## 出典

デザインシステムとスライド

- IBM Design Language – Color https://www.ibm.com/design/language/color
- IBM Workplace Design – Color https://www.ibm.com/design/workplace/interior-architecture/color
- IBM Developer Experience Guide – Color https://www.ibm.com/brand/experience-guides/developer/brand/color/
- Atlassian Design – Color https://atlassian.design/foundations/color
- GitLab Pajamas – Color(brand design) https://design.gitlab.com/brand-design/color
- NN/g, Using Color to Enhance Your Design https://www.nngroup.com/articles/color-enhance-design
- Microsoft Support, Keep your presentation on-brand with Copilot https://support.microsoft.com/en-us/powerpoint/copilot/keep-your-presentation-on-brand-with-copilot
- Duarte, Slidedocs(電子書籍) https://www.duarte.com/resources/books/slidedocs/
- Fowler, Infodeck https://martinfowler.com/bliki/Infodeck.html
- Tufte CSS https://edwardtufte.github.io/tufte-css/

識別資産

- The Drum, Five tips for identifying and managing your brand assets(2013) https://www.thedrum.com/opinion/2013/09/05/five-tips-identifying-and-managing-your-brand-assets
- Umbrex, Distinctive Brand Assets Framework https://umbrex.com/resources/frameworks/marketing-frameworks/distinctive-brand-assets-framework-ehrenberg-bass/
- Romaniuk, J. Building Distinctive Brand Assets(Oxford University Press, 2018)
- Distinctive BAT, Blue sky thinking: colour as a distinctive brand asset https://www.distinctivebat.com/blog/blue-sky-thinking-colour-as-a-distinctive-brand-asset
- Marketing Society, Any colour, as long as it's blue https://marketingsociety.com/the-library/any-colour-long-it’s-blue
- W3C, Understanding SC 1.4.1 Use of Color https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html

日本の伝統色

- 京都芸術大学 野老朝雄 特別講義レポート https://www.kyoto-art.ac.jp/production?p=90641
- ぱっけーじん(日本パッケージデザイン協会)葛西薫 https://packajin.jpda.or.jp/kasaikaoru-1
- 丹生都比売神社「丹」 https://niutsuhime.or.jp/worship/yakuyoke/ni
- JIS 慣用色名(Wikipedia) https://ja.wikipedia.org/wiki/JIS%E6%85%A3%E7%94%A8%E8%89%B2%E5%90%8D
- idealump, 和風サイトの配色の調査 https://idealump.com/service/lab/312

カームテクノロジー

- Weiser, M. & Brown, J. S. Designing Calm Technology(1995) https://calmtech.com/papers/designing-calm-technology
- Amber Case, Calm Technology の原則 https://calmtech.com/
- Calm Tech Institute, Certification https://www.calmtech.institute/calm-tech-certification ・ Tips https://www.calmtech.institute/calm-tech-certified-tips
- IEEE Spectrum, Calm tech(2025-01-21) https://spectrum.ieee.org/calm-tech
- Mankoff ほか, Heuristic Evaluation of Ambient Displays(CHI 2003) https://www.doi.org/10.1145/642611.642642
- Rogers, Y. Moving on from Weiser's Vision of Calm Computing(UbiComp 2006) https://www.doi.org/10.1007/11853565_24
