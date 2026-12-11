---
name: principle-simple-unless-complexity-is-intended
description: Apply after placing the expression, when checking by removing elements. Unless there is a clear intent to make the design complex, remove elements one at a time, and leave each one out if the purpose is still met without it. Do not apply when choosing a form.
disable-model-invocation: true
---

# Simple Unless Complexity Is Intended

Unless there is a clear intent to make a design complex, remove elements and keep it simple.

- Once the expression is decided, try removing elements one at a time. If both parts of the purpose, and what is essential to meeting the purpose, are still met without an element, leave it out.
- Writing "keep it simple" as a policy does not remove any elements. Remove each element and check.
- Complexity is allowed only when you can state in one sentence an intent for it that comes from one of the two parts of the purpose. If you cannot, remove it.
- Do not apply this when choosing a form. If you drop parts there for the sake of fewer elements, the range disappears before it reaches the expression. Choose the form by how well it serves what is essential to meeting the purpose (design-mode's "See the range before choosing a form").
- This asks a different question from principle-justify-every-element. That one asks whether you can state the role in one sentence; this one asks whether the purpose is still met without the element. Even if you can write an element's role, remove it if the purpose is met without it. When removing explanatory text, use the technique drop-redundant-instructions.
- For UI, check principle-discover-predict-learn on the form after removal. Put back any element whose removal makes an interaction undiscoverable.

Source: the author's view. "Simple is King" also applies to design, and the part "unless there is a clear intent to make it complex, remove elements and keep it simple" restates the author's words. The form of removing elements one at a time after placing the expression is one the author decided on: the author saw a proposal and chose to add it in this form. Removing only during this check, and not applying it when choosing a form (convergence), is also the author's decision. Requiring that the intent for complexity can be stated in one sentence from the two parts of the purpose, the split from principle-justify-every-element, and checking UI after removal are interpretation, and the author has not confirmed them.
