# Changelog

## 0.14.0

- Rewrote the skill bodies in English (the 14 SKILL.md files with their frontmatter descriptions, design-mode's `norma.md` and `worker.md`, and the index and techniques in `techniques/`). The English version is authoritative, and Claude Code loads only the English files.
- Put the Japanese version under `docs/ja/`, with the same structure as `skills/` and `techniques/`. The Japanese version of the English file `X` is `docs/ja/X`. Its content is the same as the English version; where they differ, follow the English version.
- add-technique now adds a technique in English to `techniques/`, and adds a Japanese version with the same content to `docs/ja/techniques/`.
- The rule that `/limae:setup` writes is now in English too. If you ran `/limae:setup` before, `~/.claude/rules/limae.md` stays in Japanese. The Japanese rule still works, because it reads the same files. To switch it to English, run `/limae:setup` again (it overwrites the same file).

## 0.13.0

- Changed the tool that design-mode runs to `norma`, the new name of `design-lint`. The command is `norma`, the config file is `norma.json`, and the suppression comments are `norma-disable-next-line` and `norma-disable-line`. The rules for running it are in `skills/design-mode/norma.md` (previously `design-lint.md`).
- Removed the handling for 0.1.0, which had no `notEvaluated`, because `norma` has no version before 0.2.0.

### Reinstalling

If `norma` is not on the PATH, design-mode writes that it is not installed and continues without checking. Reinstall in this order.

1. Run `make install` in a clone of norma. It installs to `~/.local/bin/norma`.
2. The old `~/.local/bin/design-lint` is left in place, so delete it. The new `make uninstall` removes only `norma`.
3. If the project you check has a `design-lint.json`, rename it to `norma.json`. Change the `design-lint-disable-next-line` and `design-lint-disable-line` comments in the source to the forms that start with `norma-`. With the old names, the config is not found and only the universal rules run, and the suppression comments become plain comments.

## 0.12.0

- Renamed the plugin from design-stack to limae. Skills are now invoked as `/limae:…` instead of `/design-stack:…`, and the rule that `/limae:setup` writes moves from `~/.claude/rules/design-stack.md` to `~/.claude/rules/limae.md`.
- Moved the GitHub repository to `sei-lit/limae` as well. Use `sei-lit/limae` when adding the marketplace.

### Reinstalling

A plugin installed under the old name does not move to the new name on its own. Reinstall in this order.

```sh
/plugin uninstall design-stack@design-stack
/plugin marketplace remove design-stack
/plugin marketplace add sei-lit/limae
/plugin install limae@limae
```

If you placed a rule with `/design-stack:setup`, delete `~/.claude/rules/design-stack.md` and then run `/limae:setup`. The old rule looks for the install location of `design-stack@design-stack`, so after reinstalling it reads nothing.
