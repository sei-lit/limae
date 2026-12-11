---
name: principle-discover-predict-learn
description: Apply when deciding the expression of a UI (screens and components that people look at and operate). Check each interaction on three points, discoverable, predictable, and learnable. Do not apply to designs without interaction.
disable-model-invocation: true
---

# Discover, Predict, Learn

Make a UI something people can operate without reading instructions. Once the expression is decided, check each interaction on these three points.

- Discoverable: people who look at the screen can tell at a glance what to do. The main action can be told apart from the other actions.
- Predictable: before pressing, people can imagine what will happen. Button copy and icons describe what happens after pressing.
- Learnable: after using it once, people can use it next time without instructions. Interactions of the same kind have the same order and the same look on every screen.
- If you see any of the following on screen, the point is not met.
  - Not discoverable: there is no clear place to look first (things of the same size and weight sit side by side). The main action looks the same as the other actions. Things you can operate cannot be told apart from decoration you cannot.
  - Not predictable: a button says only "Yes", "OK", or "Next", and its copy does not tell what pressing it will do. An action cannot be undone, but that is not visible before pressing. An icon-only button uses an icon with no established meaning.
  - Not learnable: interactions of the same kind differ in placement, order, or look from screen to screen.
- Fix any expression that fails one of the three until it passes. Do not make up for it by adding explanatory text.
- Look up techniques for the fix in the index at `../../techniques/README.md`. For discoverable, one-filled-primary-action and one-action-per-step; for predictable, choices-name-the-outcome; for learnable, arrange-in-the-order-of-use; for reducing explanatory text, drop-redundant-instructions.
- Do not apply this to designs without interaction (print, video, in-store signs, picture-only announcements, and so on).
- Where checks overlap, use the other one. The role of each element is principle-justify-every-element; whether people can imagine what they can do is principle-no-forced-novelty; keeping familiar forms of interaction is principle-originality-in-the-arrangement.
- Meeting all three only makes the UI better as a function; it does not yet tell you whether the UI is good. Check the remaining value and brand with principle-function-before-value-and-brand.

Source: restated from the slides "『いいUI』とは？". The three principles and their meanings, and the point that meeting them only makes the UI better as a function, come from the slides. The slides cite the three principles as someone else's definitions. Being able to tell the main action apart, copy that describes what happens after pressing, keeping interactions of the same kind consistent, and not making up for problems with explanatory text are interpretation that generalizes the slides' improvement examples. Writing it as "if you see this on screen, the point is not met" is interpretation that follows the idea in "AIが迷わず読めるデザインドキュメントの作り方" (https://note.com/nakaj1_man/n/nfb0ab51c0f7a ) of writing down "what you can see that means NG"; the content was written here. Applying it only to UI, and the mapping to the existing principles, are also interpretation, and the author has not confirmed them.
