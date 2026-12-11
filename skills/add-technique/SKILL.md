---
name: add-technique
description: After design work, add one entry to techniques/ for an expression you used and the purpose it worked for, and open a PR. If the same technique already exists, do not add it. Use on /limae:add-technique, or when asked to "save this expression as a technique".
disable-model-invocation: true
---

# Add Technique

Save one expression used in the work to `techniques/`, so that design-mode can draw on it when placing expression in the next design.

## Steps

1. Decide on one expression to add. From this conversation, pick up the expression and the purpose and form it worked for. If the conversation does not make clear which expression to add or whether it worked, ask the user.
2. Decide where to work. The plugin's install location is a cached copy, and edits there cannot become a PR. Work in a clone of the repository named in `repository` in `.claude-plugin/plugin.json`. If there is no local clone, ask the user where it is or get one with `gh repo clone`. Update main to the latest and create a `technique/<name>` branch.
3. Read the index in `techniques/README.md` and check whether the same technique exists. If both the purpose and state in "When to use" and the "Technique" are the same, treat it as the same technique.
   - The same technique exists → do not add it; tell the user so and finish.
   - It does not exist → go to step 4.
4. Create `techniques/<name>.md` in English. `<name>` is English kebab case and says what the technique does. Write it with the same three items as the existing files (for example, `techniques/pitch-surface-custom-look.md`).
   - When to use: what state you want viewers and users to reach, and the situation at that time.
   - Technique: what to do and how. Also say what not to do.
   - Source: if it is the author's comment or example, say so. Mark anything the agent or the user worked out and decided as "interpretation".
5. Add one line, `- [<name>](<name>.md) — <When to use>`, to the index in `techniques/README.md`.
6. Add the Japanese version as well. Write the same content in Japanese to `docs/ja/techniques/<name>.md` (with the item names 使うとき / 手法 / 出どころ), and add the matching line in Japanese to `docs/ja/techniques/README.md`. The English file is authoritative; if the two differ, change the Japanese to match the English.
7. Do not include company names, product names, people's names, internal links, or local paths. Do not write about a specific initiative or screen (its copy, dates, color values, and so on) either; rephrase it so that it applies to any screen. If a technique cannot be put in general terms, do not add it; tell the user so. Grep the added files and the indexes to check.
8. Commit, push, and open a PR to main with `gh pr create`. In the body, write the name of the technique added and the purpose it worked for. Do not merge.

## What to write in the reply

- The name of the technique added. If you did not add it because the same technique existed, the name of that technique.
- The URL of the PR.
