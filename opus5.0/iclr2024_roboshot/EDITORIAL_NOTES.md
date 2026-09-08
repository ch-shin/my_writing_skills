# Editorial notes

## Main changes

- Rewrote the introduction's problem framing so that the three constraints (no labels, no training, no manual specification) and the observation that language models supply the missing signal read as a single argument.
- Clarified the modeling section, in particular the worked Waterbirds example, so that the source of the error in both the class embedding and the datapoint embedding is stated explicitly before the correction is introduced.
- Corrected grammar and typographical errors across the experiments and the rebuttal appendix; preserved all tables, figures, prompts, and algorithm listings.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/intro.tex` describes the label-free adaptation extension as adding robustness "without any labels," while `sections/method.tex` and `sections/exp.tex` state that LFA requires a small labeled validation set of as few as 100 samples and selects the model by validation performance. Clarify the intended claim.

- `sections/analysis.tex`: Theorem 2 assumes $\alpha_s \leq 0$ for the harmful coefficients, but the running Waterbirds example in `sections/method.tex` uses $x = 0.7 z_{\texttt{water}} + 0.3 z_{\texttt{landbird}}$, in which the harmful coefficient is positive. Confirm whether the example falls outside the theorem's assumption or whether a sign convention differs between the two sections.

- `sections/analysis.tex`: the text concludes $\lim_{\sigma_{insight} \to 0} A_s = 0$, whereas Theorem 1 bounds $|\mathbb{E}[A_s]|$. Confirm whether the limit is intended for the coefficient itself or for its expectation.

- `sections/analysis.tex`: Theorem 1's bound is stated to scale with $(k-1)$, the number of concepts, and the appendix notes this constant "can look daunting" and offers an alternative bound. Confirm which bound is intended as the main result, since the interpretation of the two differs.

- `sections/exp.tex`: the abstract reports a 15.98\% average improvement in worst-group accuracy, while the introduction reports "15.98\% improvement across nine image and NLP datasets" without naming the metric. Confirm that both refer to worst-group accuracy.

- `appendix/rebuttals_exp.tex`: the QR ablation reports that RoboShot works well without decomposition in the binary case, which is attributed to LLM insights being "almost orthogonal." This is offered as an interpretation rather than a measurement; confirm whether orthogonality was verified directly.

- `appendix/theory.tex` uses the macro `\comnivore` in the combined-result statements, while the rest of the paper uses `\SYSNAME`. The rendered output is unaffected, but the naming should be made consistent.
