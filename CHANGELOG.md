# Changelog

## 0.13.0

- design-mode が走らせるツールを、`design-lint` から名前を変えた `norma` にした。コマンドは `norma`、設定のファイルは `norma.json`、抑止のコメントは `norma-disable-next-line` と `norma-disable-line` になる。決まりは `skills/design-mode/norma.md`（前は `design-lint.md`）。
- `norma` は 0.2.0 より前の版が無いので、`notEvaluated` が無い 0.1.0 のときの扱いを消した。

### 入れ直しの手順

`norma` が PATH に無いと、design-mode は入っていないと書いて確かめずに進む。次の順で入れ直す。

1. norma の clone で `make install` を実行する。`~/.local/bin/norma` に入る。
2. 前の `~/.local/bin/design-lint` は残るので消す。新しい `make uninstall` は `norma` しか消さない。
3. 確かめるプロジェクトに `design-lint.json` があれば `norma.json` に名前を変える。ソースの `design-lint-disable-next-line` と `design-lint-disable-line` のコメントは `norma-` で始まる形に直す。古い名前のままだと、設定は見つからずに universal の決まりだけが走り、抑止のコメントはただのコメントになる。

## 0.12.0

- プラグインの名前を design-stack から limae に変えた。スキルの呼び出しは `/design-stack:…` から `/limae:…` に、`/limae:setup` が書く rule は `~/.claude/rules/design-stack.md` から `~/.claude/rules/limae.md` に変わる。
- GitHub のリポジトリも `sei-lit/limae` に移した。marketplace を足すときの指定は `sei-lit/limae`。

### 入れ直しの手順

古い名前のまま入っているプラグインは、自動では新しい名前に移らない。次の順で入れ直す。

```sh
/plugin uninstall design-stack@design-stack
/plugin marketplace remove design-stack
/plugin marketplace add sei-lit/limae
/plugin install limae@limae
```

`/design-stack:setup` で rule を置いていた場合は、`~/.claude/rules/design-stack.md` を消してから `/limae:setup` を実行する。古い rule は `design-stack@design-stack` のインストール先を探すので、入れ直したあとは何も読まなくなる。
