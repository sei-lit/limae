# limae

English | [日本語](README.ja.md)

A Claude Code plugin that packages the rules an agent follows when it makes design decisions, together with a collection of expression techniques. Use it so that every expression is decided by working back from the purpose, and so that the design has no element placed without a reason and no originality that is only decoration. Its structure follows [pstack](https://github.com/cursor/plugins/tree/main/pstack). It has one entry mode; ten principles, each holding one rule; a `techniques/` folder that collects expression techniques; add-technique, which adds a technique; research-existing-designs, which collects existing designs and turns them into patterns; one worker.md for handing work to another agent; and one setup for using the plugin with pstack.

## Install

```sh
/plugin marketplace add sei-lit/limae
/plugin install limae@limae
```

To try it without installing, run `claude --plugin-dir <path to this repository>`.

## Usage

Type `/limae:design-mode`, then write what to make and the state you want viewers and users to reach. The mode gives the agent the goal, the places where order is fixed and why, and the completion criteria. It leaves the method to the agent.

- Goal: decide every expression by working back from the purpose. The purpose has two parts: the state the viewer or user should reach, and what the image and tone of the product or brand aim for. Originality comes from combining patterns that already exist.
- Order: the purpose comes first. If the request does not make the purpose clear, ask and stop. Before choosing a form, look at the range of kinds of difference between options. Check only after all expression has been placed. Split idea generation across subagents only where that helps, for example when the ideas keep leaning toward the first one.
- Completion criteria: no remaining element can be removed while the purpose is still met. The design has been rendered in the real medium and conditions (width, light and dark appearance, motion, and so on) and checked by eye. For UI, it passes function → value → brand, in that order. No fact that is not in the request has been invented. Anything that could not be judged has not been passed on a guess; it is written down as not evaluated.
- When rules conflict: design-mode says which one wins (facts > design system > function > value > brand, and so on).
- The agent may show only the rendered screen to a subagent that has none of the work's context, and have it point out what was missed. Whether to do this is up to the agent.

The reply includes the purpose as the agent read it, facts that need confirming, conditions that could not be checked by rendering, and anything marked as not evaluated. Expression techniques are looked up in the index in `techniques/`.

Principles have `disable-model-invocation: true`, so the model does not open them on its own. The agent reads in full only the principles that apply, chosen from the index in the mode. When it names a principle, it names only ones it has read in full, together with the decision each one changed.

When an expression worked well in a task, `/limae:add-technique` adds it to `techniques/` as one entry, and the addition can be opened as a PR. If the same technique already exists, nothing is added. Entries do not describe a specific product, initiative, or screen.

To hand a whole design task to another agent, make the first line of its prompt `Read <absolute path to skills/design-mode>/worker.md before anything else.`

## How it relates to pstack

limae does not edit pstack's files. The section of design-mode about pstack names pstack skills for the situations below. If pstack is not installed, that section is skipped.

| Situation | pstack skill |
|---|---|
| Deciding whether to add a feature, an action, or an option | principle-experience-first |
| Deciding on UI that has no precedent | principle-exhaust-the-design-space |
| A choice that a prototype can settle | poteto-mode/playbooks/prototype.md |

limae works on its own and together with `/poteto-mode`. Its principle names do not overlap with pstack's principles.

## Using it with pstack

To have limae's principles apply even when you type only `/poteto-mode`, run this once:

```sh
/limae:setup
```

This writes `~/.claude/rules/limae.md`. Claude Code loads the .md files in that folder into each new session. The rule makes the agent read design-mode only when it is following poteto-mode to create or change UI, screens, or on-screen text. pstack's files are not edited.

- The rule looks up the install location in `~/.claude/plugins/installed_plugins.json`, so you do not need to rewrite it when the plugin is updated. It looks up the `limae@limae` entry that the steps under "Install" above create, so the rule does not work if you only loaded the plugin with `--plugin-dir` or installed it from a different marketplace.
- The rule reads `~/.claude/plugins/`, which is outside the working folder. Allow it when asked for permission. Where the agent cannot ask, as with `claude -p`, add `Read(~/.claude/plugins/**)` to `permissions.allow`. Without permission, the agent only writes that it could not open the file, and no principle is applied.
- To rewrite the rule, run the command again. It overwrites the file with the same content.
- To remove the rule, delete `~/.claude/rules/limae.md`. Disabling or uninstalling the plugin leaves this file in place.

## Using it with norma

[norma](https://github.com/sei-lit/norma) is a tool in a separate repository. It checks, from source code, the design rules that a machine can decide: the minimum every project must meet, and the project's own design system. limae only calls it and holds none of those rules. Rules that can be decided by a number or an exact match (tokens, spacing, color, text size, and so on) go in norma, and limae holds only criteria that need a person's judgment. If you want to add a machine-decidable rule to limae, first see whether it can be added to norma instead.

- If `norma` is on the PATH, design-mode runs it in projects that have Swift source, after writing or changing screen code and before reporting the work as done, and fixes error-severity violations (up to two times). If it is not on the PATH, design-mode writes one line saying it is not installed and continues. How design-mode handles norma is set out in `skills/design-mode/norma.md`.
- To install it, run `make install` in a clone of norma (it installs to `~/.local/bin`).
- A rule that norma could not check (`notEvaluated` in the JSON) is reported as not evaluated, not as passed.
- The config file, `norma.json`, goes in the project being checked. Without it, only the rules that every project must meet run. design-mode does not write the config without asking; it shows a draft and waits for approval.

## Skills

| Skill | When it applies | Source |
|---|---|---|
| design-mode | The entry point. The goal, the order, the completion criteria, and the index of principles | Working back from the purpose and the two parts of the purpose are the author's view. Seeing the range before choosing, checking by removing, and checking by rendering are the author's view, decisions, and interpretation. The 2026-12 rewrite is interpretation |
| setup | When writing the rule for using limae with `/poteto-mode` | — |
| add-technique | When saving an expression that worked in a task to `techniques/` | — |
| research-existing-designs | Before choosing a form, when collecting patterns from existing designs as candidates to combine | The author's decisions and interpretation |
| principle-work-back-from-purpose | Always, when starting any design | The author's view |
| principle-function-before-value-and-brand | After deciding the expression of a UI, when finishing it | Restated from the slides |
| principle-simple-unless-complexity-is-intended | After placing the expression, when checking by removing elements | The author's view, decisions, and interpretation |
| principle-function-to-experience | When restating a requested feature as the state the user should reach | Restated from the slides |
| principle-justify-every-element | When placing, keeping, or adding an element | The author's remarks and examples |
| principle-copy-from-the-role | When writing text | The author's examples and review comments |
| principle-originality-in-the-arrangement | When trying to make a design original | Restated from the talk |
| principle-pair-theme-and-mechanic | When choosing the theme and the interaction | Restated from the talk |
| principle-no-forced-novelty | When trying to catch the eye with strong words or decoration | Restated from the talk |
| principle-discover-predict-learn | When deciding the expression of a UI (not for designs without interaction) | Restated from the slides |

Expression techniques are listed one per line in `techniques/README.md`. Building a custom look for the visible part of promotional UI (banners, pop-ups) is covered by the technique pitch-surface-custom-look, not by a principle. The source is given in the last line of each principle, each technique, and research-existing-designs, and in the section on sources in design-mode. Parts marked as interpretation either read the original remarks, talk, or slides as applying to UI, or fill in what the author has not decided. The author has not confirmed them.

## Sources

- The author's remarks and examples: what the author said in UI design reviews, and screens the author made.
- The talk: ゲームメーカーズ, "オリジナリティとは“奇をてらう”ことにあらず" (an article about a talk at IDC2026) https://gamemakers.jp/article/2026_12_02_152567/ . It is about planning games, and limae reads it as applying to UI design. The talk's figures and text are not included.
- The slides: "『いいUI』とは？" (a 30-slide deck made for the public). Used as the core of the thinking about UI. The slides' text and examples (screens of specific devices and apps, names of services) are not included.
- The article: usagimaru, "UIアニメーションを心地よくするための匙加減" https://clickandmagic.com/notes/the_art_of_ui_animation . The source of the technique motion-explains-the-change. The article's examples use UIKit and Core Animation, so the CSS and SwiftUI values were converted here. The article's text and figures are not included.
