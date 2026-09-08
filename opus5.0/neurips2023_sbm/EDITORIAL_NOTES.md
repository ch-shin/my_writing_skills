# Editorial notes

## Main changes

- Tightened the abstract and introduction, merging the one-sentence-per-line fragments into connected prose and removing rhetorical intensifiers while leaving the fairness, accuracy, and novelty claims at their original strength.
- Rewrote the method section so that the progression from the standard label model to the smoothness-plus-bias model is stated once and directly, and so that the role of optimal transport in reversing the group transformation is explicit.
- Corrected grammar and typographical errors throughout the results, dataset descriptions, and appendices; preserved all tables, figures, LF definitions, and LIFT prompt templates verbatim.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/abstract.tex` reports an accuracy improvement of 32\%, whereas `sections/1_intro.tex` reports 32.5\% for what appears to be the same result. Confirm the value, and whether the improvements are relative or absolute percentage points.

- `sections/2_setup.tex`: equal opportunity is introduced as requiring that "predictive error should be equal across groups," but the accompanying equation states equality of true-positive rates, which is a weaker condition. Confirm the intended definition.

- `sections/3_method.tex`: the inverse map is written $h_k(x) = h_k(g_k(x)) = z$, which uses $x$ where the latent $z$ appears to be intended. The step that identifies the privileged group also equates "higher estimated accuracy" with "the group whose transformation is the identity"; confirm the assumption under which these coincide.

- `sections/4_theoretical_result.tex`: Theorem 1 assumes divergence of an expected distance and concludes convergence of an expected accuracy to $1/2$. Confirm whether an additional uniform-integrability or convergence assumption is needed to exchange the limit and the expectation.

- `sections/5_experiment.tex`: in the synthetic setup the true labels use the threshold $X[0] \geq 0.5$ and are described as "1 if the first dimension is positive or equal," while the labeling function uses $\lambda(x)=\mathbb{1}(x[0]\geq 0)$ yet is described as matching the true label distribution in group 0. The thresholds and the description do not agree; all formulas are preserved as written.

- `sections/5_experiment.tex`: the caption for the synthetic figure defines "confidence intervals" as $\pm 1.96$ times the standard deviation over 10 repetitions. This is a variability band rather than a confidence interval for the mean; confirm the intended quantity.

- `appendices/5_experiment_details.tex`: the centers subsection opens by noting that distribution matching "does not imply accuracy improvement" before presenting evidence that accuracy does improve. Clarify the distinction between the empirical finding and a general guarantee.
