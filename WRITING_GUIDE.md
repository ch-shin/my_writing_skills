# My academic writing style

Write so the reader can follow why the problem matters, why existing approaches leave it unresolved, and why the proposed idea can work. Make the scientific reasoning carry the story. Use this guide when drafting from research notes, methods, and experimental results, as well as when revising prose.

This guide distills recurring patterns in my RoboShot, OTTER, weak-to-strong generalization, and CARE papers. The examples are condensed adaptations; the dispreferred versions are constructed contrasts. Follow the patterns without forcing every paper into the same template.

## How to use the reference writings

- **Use `mywriting/` as the primary style reference.** Paths are relative to this guide, so this folder can be embedded in another paper project. Before drafting, read the corresponding sections from one or two relevant papers: abstracts for an abstract, introductions for motivation and storytelling, and method or theory passages for explanations and reasoning. Follow the active LaTeX text; ignore commented-out alternatives and obsolete drafts.
- **Learn from the passages in context.** Attend to paragraph purpose, order of ideas, level of detail, transitions, terminology, and sentence rhythm. Adapt these choices to the new paper's argument rather than copying sentences or importing the reference paper's claims, numbers, or assumptions. The current paper's research material determines its scientific content.
- **Prefer my originals over the model rewrites.** `astra6.0/` and `opus5.0/` contain comparison drafts, not approved replacements. Consult them only as secondary references when a particular passage needs clarification or correction. Do not assume a rewrite is better because it is shorter, smoother, or more conventional. Where this guide is too general to settle a stylistic choice, use the relevant original passages to guide it.
- **Preserve the style without reproducing substantive errors.** Depart from an original when there is a concrete problem, such as incorrect reasoning, an unsupported claim, inconsistent results, or ambiguity that changes the scientific meaning. Correct clear typos and grammatical errors locally. For substantive problems, use the underlying evidence to resolve them and briefly flag any unresolved issue for the author; a model rewrite alone is not evidence of a correction. Ordinary stylistic preferences are not grounds to override the originals.

## 1. Give the abstract a complete argument

A useful progression is **problem → specific limitation → key idea and mechanism → theoretical and empirical evidence**. Narrow quickly to the issue the paper addresses. Explain enough of the mechanism for the contribution to make sense before describing the results.

**Avoid:** “We introduce a novel and effective framework for improving weak-to-strong generalization.”

**Prefer:** “Points containing both easy and hard patterns allow weak predictions to supervise the learning of hard patterns by a stronger model.”

State what the theory establishes and what the experiments demonstrate. When reporting a numerical result, identify the metric and setting. End with substantive evidence or a meaningful extension; a generic statement of significance is unnecessary.

## 2. Make the introduction lead to the method

Begin with the relevant capability or problem, then make its limitation concrete. Discuss prior approaches through the requirements or assumptions that prevent them from solving the problem in the intended setting. Introduce the key observation that makes progress possible, then explain the method built on it.

For example, the RoboShot introduction develops this sequence:

> Zero-shot models avoid labeled data and training. Inherited correlations nevertheless hurt their robustness. Existing fixes require labels, training, or manual specification. Language models contain useful insights about these correlations. Those insights can be used to modify the representations.

Each step should create a reason for the next. Include background and related work where they help establish the problem, constraint, or opportunity. A research question can crystallize the challenge, provided the following text begins to answer it.

## 3. Explain the mechanism between the premise and the conclusion

Do not skip the step that makes an inference understandable. “Intuitively” should introduce an actual explanation. Describe what information is available, how it is used, and why that enables the desired outcome.

**Avoid:** “Intuitively, overlap improves generalization by facilitating knowledge transfer.”

**Prefer:** “A weak model can label points containing both easy and hard patterns using the easy pattern. A strong model can use these labels to learn the hard pattern, allowing it to generalize to points containing only that pattern.”

Introduce obstacles at the point where they matter. For example: overlap enables generalization; overlapping points are unobserved; we therefore need a way to identify them. Let this reasoning determine the order in which components appear.

## 4. Make comparisons and evidence specific

Explain limitations through concrete requirements, and advantages through what the approach enables. Preserve the distinction between an observation, an explanation, a theoretical guarantee, and an empirical finding.

**Avoid:** “Existing methods face substantial challenges in realistic applications.”

**Prefer:** “Fine-tuning requires labeled downstream data, while label shift adaptation requires the pretraining label distribution.”

**Avoid:** “Our theory confirms the effectiveness of the approach.”

**Prefer:** “We characterize when the adjustment recovers the Bayes-optimal classifier and bound the error caused by misspecification.”

Keep assumptions and qualifications attached to the claims they limit. Do not turn “can improve” into “improves,” or evidence from evaluated settings into an unrestricted claim. Use only claims and results supported by the supplied research material.

## 5. Use direct prose and consistent technical language

Prefer concrete subjects and verbs: “The model predicts,” “We estimate,” “The bound characterizes.” Repeat a technical term when referring to the same object. Use a different term only when the distinction is meaningful, and explain it.

**Avoid:** “Our sophisticated framework unlocks robust performance through a powerful adjustment mechanism.”

**Prefer:** “We adjust the predicted labels using an estimate of the downstream label distribution.”

Use transitions such as “however,” “therefore,” and “to address this” when they express the relationship between adjacent ideas. Contrasts, questions, repetition, and emphasis are useful when they clarify the scientific argument; do not ban them as stylistic tells. Vary sentence length as the explanation requires. Let precise mechanisms and evidence establish significance rather than repeatedly declaring the work important.
