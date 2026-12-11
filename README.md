# limae

名前はラテン語の「limae labor」（やすりをかける仕事。作品を磨いて削る推敲のこと）から取った。候補を広く出してから、目的に要らないものを削って決めるという、このプラグインの進め方に合わせている。

エージェントがデザインを組むときの判断の規則と、ためた表現手法を、Claude Code のプラグインにしたもの。表現は目的から逆算した帰結として決め、何となく置いた要素や、飾りだけの独自性を出さないために使う。形は [pstack](https://github.com/cursor/plugins/tree/main/pstack) に合わせている。入口の mode が 1 個、1 個に 1 つの規則を持つ principle が 10 個、表現手法をためる `techniques/` と、手法を足す add-technique、既にあるデザインの事例を集めて型にする research-existing-designs、別のエージェントに渡すための worker.md が 1 個、pstack と一緒に使うための setup が 1 個。

## 入れ方

```sh
/plugin marketplace add sei-lit/limae
/plugin install limae@limae
```

入れずに試すときは `claude --plugin-dir <このリポジトリ>`。

## 使い方

`/limae:design-mode` と打ち、続けて作るものと、見た人・使う人にどういう状態になってほしいかを書く。mode が渡すのは、目指すもの、順番を決めている所とその理由、仕上がりの条件で、進め方はエージェントに任せる。

- 目指すもの: 表現は目的から逆算して決める。目的は、見た人・使う人になってほしい状態と、プロダクトやブランドのイメージ・トンマナが目指すものの 2 つ。独自性は既にある型の組み合わせで出す。
- 順番: 目的が先で、目的が依頼から分からなければ聞いて止まる。形を選ぶ前に、違い方の種類で幅を見る。確かめるのは表現を置き終えてから。案出しをサブエージェントに分けるのは、案が最初の案に寄るときなど、向く場面だけ。
- 仕上がりの条件: 消しても目的を満たせる要素が残っていない。実際の媒体と条件（幅、明るい表示と暗い表示、動きなど）で描画して目で見て確かめてある。UI なら機能 → 価値 → ブランドの順に通っている。依頼に無い事実を作っていない。判断できなかった所を推測で通さず、評価不可と書いてある。
- 決まりがぶつかったとき: 取る方を design-mode に書いている（事実 > デザインシステム > 機能 > 価値 > ブランド、など）。
- 作業の文脈を持たないサブエージェントに描画した画面だけを見せて、漏れを拾ってもらってよい。使うかは任せる。

返答には、読み取った目的、要確認の事実、描画して確かめられなかった条件、評価不可とした所が入る。表現手法は `techniques/` の索引から引く。

principle には `disable-model-invocation: true` を付けているので、モデルが自分では開かない。mode の索引から、当てはまる principle だけを全文読む。principle の名前を挙げるときは、全文読んだものだけを、それで変えた判断と一緒に挙げる。

作業で効いた表現は、`/limae:add-technique` で `techniques/` に 1 件足し、PR にできる。同じ手法が既にあれば足さない。特定のプロダクト・施策・画面の話は書かない。

別のエージェントにデザインの作業を丸ごと渡すときは、起動文の 1 行目を `Read <skills/design-mode の絶対パス>/worker.md before anything else.` にする。

## pstack との関係

pstack のファイルは編集しない。design-mode の「pstack との接続」の節が、次の場面で pstack のスキルを名前で指す。pstack が入っていなければ、その節は飛ばされる。

| 場面 | pstack のスキル |
|---|---|
| 機能・操作・選択肢を足すか決める | principle-experience-first |
| 前例の無い UI を決める | principle-exhaust-the-design-space |
| 試作で決められる分かれ目 | poteto-mode/playbooks/prototype.md |

単独でも、`/poteto-mode` と一緒にも使える。principle の名前は pstack の principle と重ならない。

## pstack と一緒に使う

`/poteto-mode` だけを打ったときにも limae の principle を効かせるには、次を 1 回実行する。

```sh
/limae:setup
```

`~/.claude/rules/limae.md` が書かれる。Claude Code はこのフォルダの md を新しいセッションに読み込む。rule は、poteto-mode に従って UI・画面・画面の文言を作るか直すときだけ design-mode を読ませる。pstack のファイルは編集しない。

- rule はインストール先を `~/.claude/plugins/installed_plugins.json` から引くので、プラグインを更新しても書き直さなくてよい。上の「入れ方」で入れたときの `limae@limae` の項目を引くので、`--plugin-dir` で読み込んだだけの場合や、別の marketplace から入れた場合は、rule は効かない。
- rule は作業フォルダの外にある `~/.claude/plugins/` を読む。権限を聞かれたら許可する。聞き返せない `claude -p` などでは、`permissions.allow` に `Read(~/.claude/plugins/**)` を足す。許可が無いと、開けなかったと書くだけで principle は当たらない。
- 書き直すときは、もう一度実行する。同じ中身で上書きされる。
- 外すときは `~/.claude/rules/limae.md` を消す。プラグインを無効にしたりアンインストールしたりしても、このファイルは残る。

## norma と一緒に使う

[norma](https://github.com/sei-lit/norma) は、デザインの決まりのうち機械で決められるもの（どのプロジェクトでも守る最低限と、プロジェクトのデザインシステム）をソースから確かめる、別のリポジトリのツール。limae は呼ぶだけで、決まりは持たない。数や完全一致で決められる決まり（トークン・余白・色・文字の大きさなど）は norma に置き、limae には人が判断する基準だけを置く。limae に機械で決められる決まりを書きたくなったら、先に norma に足せないかを見る。

- `norma` が PATH にあれば、design-mode は、Swift のソースがあるプロジェクトで画面のコードを書いたか直したあと、完了を報告する前に走らせ、error の違反を直す（2 回まで）。無ければ、入っていないと 1 行書いて進める。決まりは `skills/design-mode/norma.md`。
- 入れ方は norma の clone で `make install`（`~/.local/bin` に入る）。
- norma が確かめられなかった決まり（JSON の `notEvaluated`）は、通ったとは書かず評価不可と返答に書く。
- 設定の `norma.json` は確かめるプロジェクトに置く。無ければ、どのプロジェクトでも守る決まりだけが走る。design-mode は設定を黙って書かず、案を見せて承認を待つ。

## スキル

| スキル | いつ当てはめるか | 出どころ |
|---|---|---|
| design-mode | 入口。目指すもの・順番・仕上がりの条件と、principle の索引 | 逆算と目的の 2 つは作者の考え。幅を見てから選ぶこと、消して確かめること、描画して確かめることは作者の考えと決定と解釈。2026-12 の書き直しは解釈 |
| setup | `/poteto-mode` と一緒に使う rule を書くとき | — |
| add-technique | 作業で効いた表現を `techniques/` にためるとき | — |
| research-existing-designs | 形を選ぶ前に、既にあるデザインの型を組み合わせの候補として集めるとき | 作者の決定と解釈 |
| principle-work-back-from-purpose | 何かのデザインを始めるとき、いつも | 作者の考え |
| principle-function-before-value-and-brand | UI の表現を決めたあと、仕上げるとき | スライドの言い換え |
| principle-simple-unless-complexity-is-intended | 表現を置いたあと、要素を消して確かめるとき | 作者の考えと決定と解釈 |
| principle-function-to-experience | 依頼の機能を、なってほしい状態に言い換えるとき | スライドの言い換え |
| principle-justify-every-element | 要素を置く・残す・足すとき | 作者の発言と作例 |
| principle-copy-from-the-role | 文言を書くとき | 作者の作例とレビューの指摘 |
| principle-originality-in-the-arrangement | 独自性を出そうとするとき | 講演の言い換え |
| principle-pair-theme-and-mechanic | 題材と操作を決めるとき | 講演の言い換え |
| principle-no-forced-novelty | 強い言葉や飾りで目を引こうとしているとき | 講演の言い換え |
| principle-discover-predict-learn | UI の表現を決めるとき（操作の無いデザインには使わない） | スライドの言い換え |

表現手法は `techniques/README.md` に 1 行ずつ載せている。訴求の UI（帯、ポップアップ）の見せる所を専用に作る話は、principle ではなく手法の pitch-surface-custom-look に置いている。各 principle と各手法と research-existing-designs の最後の行と、design-mode の「出どころ」の節に、出どころを書いている。「解釈」と書いた所は、元の発言や講演やスライドを UI に読み替えた所か、作者が決めていない所を補った所で、作者は確認していない。

## 出どころ

- 作者の発言と作例: 作者が UI のデザインのレビューで話したことと、作者が作った画面。
- 講演: ゲームメーカーズ「オリジナリティとは“奇をてらう”ことにあらず」（IDC2026 の講演の記事） https://gamemakers.jp/article/2026_12_02_152567/ 。ゲームの企画の話を、UI のデザインに読み替えて使っている。講演の図や文は載せていない。
- スライド: 「『いいUI』とは？」（30 枚の公開用の資料）。UI の考え方の中心として使っている。スライドの文と例（特定の機械やアプリの画面、サービスの名前）は載せていない。
- 記事: usagimaru「UIアニメーションを心地よくするための匙加減」 https://clickandmagic.com/notes/the_art_of_ui_animation 。手法の motion-explains-the-change の出どころ。記事の例は UIKit と Core Animation なので、CSS と SwiftUI の値はこちらで換算した。記事の文と図は載せていない。
