# Checking with norma

[norma](https://github.com/sei-lit/norma) is a separate tool that reads source code and reports on the design rules a machine can decide. It enforces two things: the minimum rules whose violation breaks a design in any project (`layer` is `universal`; text that is too small, for example), and the project's design system (`layer` is `project`; colors, spacing, corner radii, and fonts outside the tokens). It does not judge whether the design looks good, so it does not replace checking by rendering. limae only calls this tool and holds none of the rules themselves.

## When to run it

In a project with Swift source, after writing or changing screen code and before reporting the work as done, run `norma <project-root> --format json`. It currently reads only SwiftUI (and UIKit and AppKit) source, so do not run it in a project without Swift source.

- If `norma` is not on the PATH, write one line saying that it is not installed so nothing was checked, and how to install it (`make install` in a clone of norma), then continue the design work. Do not stop the work because the tool is missing.
- If the project has no `norma.json`, only the rules that apply to every project run (`configFile` in the JSON is `null`). If there is a file that defines tokens, draft a `norma.json` from it, show the draft to the requester, and add it only after approval. The config belongs to whoever decides the project's design system, so do not write it without asking.

## Handling the result

- Exit status 2 means norma did not run (wrong arguments or config, a missing token file, and so on). Do not read stdout; show stderr to the requester. Do not treat it as passed.
- For 0 and 1, read the JSON. Decide what to do from `rule`, `layer`, and `severity`; do not read meaning from the text of `message`, `allowed`, or `fix`. That text is for people, and its wording changes. A `severity` of `error` means a rule that must be followed; `warning` means a rule you may depart from when there is a reason. The project's config decides which strength each rule has.
- Rules listed in `notEvaluated` were not checked. Even with no violations, do not write that they passed; report them in the reply as not evaluated, with their `rule` and `reason`. If `reason` is `no-source-files`, nothing was checked (`passed` stays `true`).
- For a violation whose `severity` is `error`, change the code at `file`, `line`, and `column` to the token that `fix` names, and run norma again. Fix and rerun at most two times. If `passed` is not `true` after two times, list the remaining violations in the reply and stop. Fixing again and again to fit the rules tends to break the decided expression.
- If the decided expression needs a value that is not a token, whether to add a token is the requester's decision. Do not add it yourself; write it as a proposal in the reply.
- Only list `warning` violations in the reply; do not repeat runs to fix them.
- Do not add suppression comments (`norma-disable-next-line` and so on) yourself. A suppression needs a reason, and a person decides that reason. If you think one is needed, write the location and a proposed reason in the reply.

In the reply, write whether you ran norma (and why not, if you did not), the config used (`configFile`), the numbers of errors and warnings on the first and last runs, what you fixed, the remaining violations, the rules that were not evaluated, and the final `passed`.
