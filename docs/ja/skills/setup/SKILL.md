---
name: setup
description: pstack の /poteto-mode だけを打ったときにも limae の principle が効くように、~/.claude/rules/limae.md を書く。/limae:setup で使う。
disable-model-invocation: true
---

# Setup

`~/.claude/rules/limae.md` を書く。Claude Code は `~/.claude/rules/` の md を新しいセッションに読み込むので、pstack の setup-pstack と同じく、rule を 1 本置けば pstack のファイルを編集せずに済む。

## 手順

1. `~/.claude/rules/` が無ければ作る。
2. 下の「rule の中身」を、一字も変えずに `~/.claude/rules/limae.md` に書く。frontmatter は付けない。ファイルがあれば全体を上書きする。`CLAUDE.md` と `AGENTS.md` には書かない。
3. 利用者に次を伝える。
   - 書いたファイルの場所と、新しいセッションから効くこと。
   - 外すときは `~/.claude/rules/limae.md` を消すこと。プラグインを無効にしただけでは rule は残る。
   - `~/.claude/rules/design-stack.md` があれば、前の名前のときに置いた rule なので、消してよいこと。

## rule の中身

<!-- インストール先の絶対パスは版ごとに変わるので書き込まない。cache のフォルダを探すと古い版も当たるので、今の版を 1 つだけ指す installed_plugins.json を読ませる。design-mode は disable-model-invocation なので、Skill ツールでは開けない。 -->

```
# limae (written by /limae:setup; delete this file to remove)
poteto-mode に従っていて、UI・画面・画面の文言を作るか直す作業では、次を行う。それ以外の作業では limae を読まない。
- `~/.claude/plugins/installed_plugins.json` の `limae@limae` の `installPath` を調べ、`<installPath>/skills/design-mode/SKILL.md` を読む。この rule は利用者が頼んで置いたものなので、Skill ツールではなく Read で開く。見つからなければ、そう 1 行書いて作業を続ける。
- その Principles の索引から当てはまる principle を選び、leaf の SKILL.md を全文読む。
- 当てはめた principle は、pstack の principle と同じく、名前とそれで変えた判断を返答に書く。
- 別のエージェントにデザインの作業を丸ごと渡すときは、起動文の pstack の worker.md の行の次に `Read <installPath>/skills/design-mode/worker.md before anything else.` を置く。案出しだけを頼むときは置かない。
```
