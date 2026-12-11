---
name: design-mode
description: Use when composing any design, such as a screen, a component, or an announcement banner or pop-up. Decide the form and expression by working back from the purpose, and make decisions by drawing on the collected expression techniques and the principles. Use on /design-mode, or when asked to work "with design-mode" or to "build the design with these principles".
disable-model-invocation: true
---

# Design mode

Decide the expression of a design (color, copy, layout, components, decoration) as a result of working back from the purpose. Use this so that no element is placed without a reason and no decoration is added only to look original.

Principles are at `../principle-<name>/SKILL.md`, relative to this file. The index of expression techniques is at `../../techniques/README.md`. Neither can be opened with the Skill tool, so read them with Read. Read in full only the ones that apply. When adding motion to a UI, the technique motion-explains-the-change applies; the values for duration, easing, springs, and inertia are there.

## Goal

- The purpose has two parts: the state you want viewers and users to reach, and what the image and tone of the product or brand aim for. Neither comes before the other. The thinking behind this is in **principle-work-back-from-purpose**, so read it first.
- Choose the form (what carries the message: not only app UI, but also notifications, email, print, video, and so on) from the purpose, and derive the expression from the purpose and the form. Do not place an expression that comes from neither.
- Get originality from combining and rearranging existing patterns. Do not aim for it with color or decoration.

## Where order is fixed

Only these three things have a fixed order. The rest of the process is up to you.

- **Purpose first.** If the request does not make either part of the purpose clear, do not fill it in with a guess and move on to form or expression. Narrow down what to ask, ask the requester, and stop in that reply without proposing a form or expression. If you build on a guessed purpose and the guess is wrong, everything has to be redone.
- **See the range before choosing a form.** Working back settles only what is necessary; the rest is chosen after laying out a range. If you choose only from your first idea and rewordings of it, you miss forms that fit. The range comes less from the number of ideas than from the kinds of difference between them (structure, order of presentation, medium, number of elements, the expression that largely decides the look, and so on). Keep only ideas for which you can say which part of the purpose they came from.
  - When choosing, go by what is essential to meeting the purpose and by the tendencies you saw across the ideas. You do not have to take one idea whole; you can take parts across ideas.
  - Do not drop an idea here for having many elements. If you drop ideas for having more elements, the range disappears before it reaches the expression. Remove things after the expression is placed.
  - Splitting idea generation across separate subagents helps when your own ideas keep leaning toward the first one, or when you want a wide range for a form with few precedents. For a request where the form is mostly settled (such as fixing part of an existing screen), you do not need to split. When you split, write in the prompt what to make, the purpose, and which kinds of difference to explore, and ask for ideas only. Do not include the worker.md line (an agent that reads worker.md carries the design through to the end).
- **Check after the expression is in place.** If you check while still placing, elements added later get missed.

## Completion criteria

- Every remaining element is one whose removal would leave the purpose, or something essential to meeting the purpose, unmet. Check by removing elements one at a time (**principle-simple-unless-complexity-is-intended**).
- The design has been rendered in the medium and conditions where it will actually appear (display width, light and dark appearance, during and after any motion, and so on) and checked by eye, and it looks and moves as the decided expression says. How it looks depends on what displays it, so reading the code and guessing does not count as checking. After a fix, render again.
- For UI, it has been checked and passes in the order function → value → brand (**principle-function-before-value-and-brand**). Where it does not pass, fix the form or the expression, not the purpose.
- No fact that is not in the request (names, numbers, conditions, and so on) has been invented. Where something is unknown, mark it as needing confirmation and continue.
- Nothing that could not be judged has been passed on a guess. When there is no rule, or the screen and the request do not tell you (how many people use it, how often, whether it can be undone, and so on), mark it as "not evaluated" and say what was missing. If you pass it on a guess, no one notices when the guess is wrong.

## When rules conflict

Trying to meet both rules a little tends to produce a form that meets neither. For the pairs below, take the one written first.

- Do not invent facts that are not in the request > everything else. Do not add names or numbers for the sake of the look.
- The project's design system (the tokens that norma checks) > the decided expression. If you need a value that is not a token, do not use the value; propose adding a token to the requester. The side that owns the design system decides.
- Function > value > brand (**principle-function-before-value-and-brand**). A screen that cannot be used cannot deliver a good change or a sense of the brand.
- Interactions can be discovered > fewer elements. Put back any element whose removal makes an interaction hard to find (**principle-simple-unless-complexity-is-intended**).
- First-time viewers do not get lost > fewer steps. The steps people retrace after getting lost tend to outnumber the steps you saved.
- Confirmation before an action that cannot be undone > less effort. If the action can be undone, you may let people undo it afterward instead of asking for confirmation.
- Familiar forms of interaction > originality (**principle-originality-in-the-arrangement**). Get originality from combinations.

For conflicts not listed here, take the side closer to the two parts of the purpose, and say in the reply which side you took. If the requester wants the other side, only that part needs to change.

## Reply

Write so that the requester can look at the result and decide whether to accept it or ask for changes. Include the two parts of the purpose as you read them, facts that need confirmation, and the media and conditions you could not check by rendering. If anything was marked not evaluated, say what was missing that prevented a judgment. Name a principle or technique only if you read it in full in this session, together with the decision it changed.

## Review without the work's context (optional)

Showing the rendered screen to a subagent that has no context of the work makes it easier to catch gaps the maker has stopped noticing (places where first-time viewers get lost, missing states or screens). It costs less than reviewing again with all the rules in hand, and it does not lean toward the rules' point of view. Whether to use it is up to you. You do not need it when there is one screen with a clear purpose, or when you only fixed part of an existing screen.

- In the prompt, write only the paths of the rendered images and who uses the screen for what. Do not pass design-mode, principles, techniques, worker.md, or the history of the work. If you pass them, the subagent sees the screen the same way the maker does.
- The feedback that comes back is input; you do not have to follow all of it. Decide what to fix by the purpose and the completion criteria. After a fix, render again.

## Handing off to another agent

To hand a whole design task to another agent, make the first line of its prompt `Read <path>/worker.md before anything else.` `<path>` is the absolute path of this file's folder. The receiving agent does not know this file, so without that line it does not go through design-mode.

## Connecting to pstack

For design-mode's principles to apply even when only `/poteto-mode` is typed, the user runs `/limae:setup` once.

If pstack is installed, read the pstack skill named for each situation below. If pstack is not installed, skip this section. pstack skills are at `skills/<name>/SKILL.md` in the pstack plugin. If `/poteto-mode` has also been typed, they are under the same `skills/` folder as its SKILL.md.

- Deciding whether to add a feature, an action, or an option → **principle-experience-first**
- Deciding the interaction or layout of UI that has no precedent → **principle-exhaust-the-design-space**. Use it when prototyping the ideas and comparing them side by side.
- A choice that depends on look or feel and that a prototype can settle → `poteto-mode/playbooks/prototype.md`. For the pairing of theme and mechanic (Pair Theme and Mechanic), settle about 70% at the planning stage, and settle the rest by fixing the frustrations the prototype reveals (restated from the talk: https://gamemakers.jp/article/2026_12_02_152567/ ).

## Connecting to norma

In a project with Swift source, after writing or changing screen code and before reporting the work as done, read `norma.md` in the same folder as this file with Read, and run norma as described there. norma is a separate tool that checks by machine the minimum rules whose violation breaks a design, and the project's design system. If it is not installed, say so in one line and continue.

## Principles

Each entry says when to apply it. Each SKILL.md is named **principle-<title>**, where the title is written in kebab case. The entries are grouped by whether they check decisions about the purpose, the form, or the expression. Name as principles only the ones listed here and in the Connecting to pstack section.

### Overall

- **Work Back from the Purpose.** Always, when starting any design. Work back in the order purpose → form → expression, and place no expression that comes from none of them.
- **Function Before Value and Brand.** After deciding the expression of a UI, when finishing it. Check in the order function → value → brand, and improve value and brand only after function is met.

### Purpose

- **Function to Experience.** When working out the state you want people to reach, if the request is written as features or as names of things to make. Restate each feature in the request in the order function → benefit → value → experience, and turn the experience into the state. Ask the requester about anything you cannot restate.

### Form

- **Pair Theme and Mechanic.** When deciding the theme of a feature or initiative and its interaction or motion. Look for one from the other by asking questions, and choose a pair in which each gives the other a reason.
- **Originality in the Arrangement.** When trying to make a design original, or when trying to stand out with color or decoration. Get originality from combining and rearranging existing patterns. To collect patterns from existing designs, use `../research-existing-designs/SKILL.md`.

### Expression

- **Justify Every Element.** When placing, keeping, or adding an element on screen. For each element, check that you can say in one sentence whom it is for and what it gets them to do, and do not place an element you cannot.
- **Copy from the Role.** When writing the copy for headings, labels, descriptions, and buttons, and when told the text is too long. Work the copy back from the one sentence that states the element's role.
- **No Forced Novelty.** When trying to catch the eye with strong words, eye-catching decoration, or surprising combinations. Remove anything that has no reason to belong to the theme, and anything that does not let people imagine what they can do.
- **Discover, Predict, Learn.** Only when deciding the expression of a UI (screens and components that people look at and operate). Do not apply to designs without interaction. Check each interaction for whether it is discoverable, predictable, and learnable.
- **Simple Unless Complexity Is Intended.** After placing the expression, when checking by removing elements. Unless there is a clear intent to make it complex, remove elements to keep it simple. Do not apply when choosing a form.

## Sources

Working back in the order purpose → form → expression, and giving the purpose two parts, are the author's view (principle-work-back-from-purpose).

Seeing the range before choosing a form: the author's view is that in divergence you generate many ideas with reasons and look at the range (kinds, patterns of expression, the number of expression techniques), and in convergence you sort out the tendencies, what must be achieved, and what is absolutely necessary, choose what to adopt and what not to, and raise the quality. The author has also said that this is a process for people who design, so it does not necessarily apply to AI as it is. Laying out the range by kinds of difference (axes), choosing only after the range is fully laid out, and, when choosing, not using fewer elements as a reason and removing things only during the removal check, are the author's decisions. Taking parts across ideas is interpretation, and the author has not confirmed it.

Removing elements one at a time after placing the expression, and checking by rendering, are the author's decisions. The example rendering conditions, not counting reading and guessing as checking, rendering again after a fix, and including the function → value → brand check in the completion criteria are interpretation, and the author has not confirmed them.

Marking what cannot be judged as "not evaluated", writing in the principles what you can see on screen that shows a check failed, writing which side to take when rules conflict, and showing the screen to a subagent with no context of the work (a "fresh review") are interpretation that follows two articles (a feature article on design-harness.com, https://design-harness.com/features/layerx/ , and "AIが迷わず読めるデザインドキュメントの作り方", https://note.com/nakaj1_man/n/nfb0ab51c0f7a ), and the author has not confirmed them. Which side to take in each conflict was decided here.

The 2026-12 rewrite: the three-stage procedure, the rules about numbers, and the reply format were rewritten as the goal, where order is fixed and why, and the completion criteria. This is interpretation that follows the idea in the article "Unhobbling agent harnesses" (https://claude.dev/blog/unhobbling-agent-harnesses/ ) of giving the purpose, the reasons, and the completion criteria instead of a procedure, and the author has not confirmed it. Three of the author's decisions changed form. Splitting divergence into one subagent per axis (now it only says when splitting helps). Writing a one-line reason for each idea (only the substance remains: keep only ideas you can trace to the purpose). In convergence, writing down what is needed and the tendencies first, and keeping a one-line reason for each idea not adopted (only what to go by when choosing remains; writing it down is no longer required).
