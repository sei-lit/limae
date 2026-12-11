---
name: setup
description: Write ~/.claude/rules/limae.md so that limae's principles apply even when only pstack's /poteto-mode is typed. Use with /limae:setup.
disable-model-invocation: true
---

# Setup

Write `~/.claude/rules/limae.md`. Claude Code loads the .md files in `~/.claude/rules/` into each new session, so, as with pstack's setup-pstack, placing one rule file avoids editing pstack's files.

## Steps

1. If `~/.claude/rules/` does not exist, create it.
2. Write the "Rule content" below to `~/.claude/rules/limae.md` without changing a single character. Do not add frontmatter. If the file exists, overwrite the whole file. Do not write to `CLAUDE.md` or `AGENTS.md`.
3. Tell the user the following.
   - Where the file was written, and that it takes effect from new sessions.
   - To remove it, delete `~/.claude/rules/limae.md`. Only disabling the plugin leaves the rule in place.
   - If `~/.claude/rules/design-stack.md` exists, it is a rule placed under the previous name, so it can be deleted.

## Rule content

<!-- Do not write the absolute install path: it changes with each version. Searching the cache folders also finds old versions, so have the agent read installed_plugins.json, which points to exactly one current version. design-mode has disable-model-invocation, so it cannot be opened with the Skill tool. -->

```
# limae (written by /limae:setup; delete this file to remove)
When following poteto-mode to create or change UI, screens, or on-screen text, do the following. For any other work, do not read limae.
- Look up `installPath` for `limae@limae` in `~/.claude/plugins/installed_plugins.json`, and read `<installPath>/skills/design-mode/SKILL.md`. The user asked for this rule to be placed, so open it with Read, not with the Skill tool. If it cannot be found, write one line saying so and continue the work.
- From its Principles index, choose the principles that apply, and read each leaf SKILL.md in full.
- As with pstack's principles, write in the reply the name of each principle you applied and the decision it changed.
- To hand a whole design task to another agent, put `Read <installPath>/skills/design-mode/worker.md before anything else.` on the line after pstack's worker.md line in the prompt. Do not add it when asking only for ideas.
```
