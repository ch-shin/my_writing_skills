# Editorial notes

## Main changes

- Condensed the motivation and method overview, removing promotional language while retaining the zero-shot robustness claims.
- Clarified the descriptions of insight embeddings, vector rejection, and label-free adaptation without changing equations or algorithms.
- Corrected grammar and reduced repetition in the results, appendix explanations, and proof transitions.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/abstract.tex` and `sections/intro.tex`: “15.98\% improvement” does not specify relative percent versus percentage points. Please confirm the intended unit; the reported number and notation are unchanged.

- `sections/intro.tex`: the adapter is described as training “without any labels,” but the LFA method uses a small labeled validation set. `sections/exp.tex` also says “we do not use any training data,” although LFA uses an unlabeled training set. Please distinguish training labels, training data, and validation labels.

- `sections/exp.tex`: “We use the default test splits of all datasets” conflicts with `appendix/experiments.tex`, which evaluates Gender Bias on its training set.

- `sections/method.tex`: after defining the modified embedding as $\hat{x}$, the numerical classification comparison still uses $x$. The same section calls $X_{proj}$ a projection matrix although its use in $\Pi_0 = X_{proj}X^\dagger$ may instead mean the matrix of projected embeddings. Confirm both definitions.

- `sections/analysis.tex`: the prose describes inverse proportionality to coefficients/noise, while the displayed bounds have more specific squared and rational dependencies. Please check the intended interpretation.

- `appendix/theory.tex`: the subsection on effects on harmful and benign coefficients states a theorem for “helpful or benign” concepts; it also switches between $I_{helpful}^c$ and $I_R^c$. Gaussian scale notation differs from the main text. These mathematical inconsistencies are left unchanged.

- `appendix/rebuttals_exp.tex`: the claim that calibration helps because the methods “are orthogonal” and the explanation of why repeated rejection has no further effect need a precise intended meaning. The text also labels counter-correlated examples as “data with spurious features”; confirm the terminology.

## Compilation follow-up

The paper was compiled to a `*_revised.pdf` file. See the parent README for minor label, grammar, and title-line-break repairs made during compilation; `REVISION.diff` includes these changes.
