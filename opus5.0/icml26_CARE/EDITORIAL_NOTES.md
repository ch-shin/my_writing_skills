# Editorial notes

## Main changes

- Tightened the abstract and introduction so that the failure of independence-based aggregation and the confounder-aware alternative are stated once, without repeating the motivation in both places.
- Rewrote the algorithm overview so that the complementary limitations of the spectral and tensor approaches, and the way CARE combines them against challenges C1-C3, are explicit.
- Corrected grammar and typographical errors in the method, theory, experiments, and appendices; preserved all tables, figures, algorithm listings, program-judge code, and prompt templates.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/2_method.tex` defines the sparse component as $S := K_{JJ}$ in $\Theta = K_{JJ} - K_{JH}K_{HH}^{-1}K_{HJ} = S - L$, while `sections/3_theory.tex` writes "the observable precision as $K_{JJ} = S - L$." The two uses of $K_{JJ}$ are inconsistent; the mathematics is unchanged.

- `sections/3_theory.tex`: Proposition 1 assumes distinct diagonal entries $d_1 > \cdots > d_h > 0$ and orthogonal columns of $K_{JH}$, then relies on eigengaps of $L$. Since the eigenvalues of $L$ depend on both $d_i$ and the column norms, distinct $d_i$ alone need not give distinct eigenvalues. Confirm whether a normalization of the columns is intended.

- `sections/3_theory.tex`: Theorem 2 assumes the third-order moment "admits a CP decomposition with spectral gap $\delta > 0$." Please identify the operator to which the gap refers.

- `sections/2_method.tex`: the sparse graph is described as inducing a partition into "conditionally independent groups," while `sections/2_method.tex` elsewhere and the appendix describe the groups as "sufficiently" or "approximately" independent. Clarify the conditions for exact separation and how residual cross-group edges are handled.

- `sections/2_method.tex`: the symmetry-breaking step is said to require a weak assumption on judge quality that "can be removed by employing simple heuristics." The heuristics offered (leading eigenvector, human anchors, loading balance) either rely on the same assumption or use labeled data. Clarify the intended scope.

- `sections/0_abstract.tex` states that CARE separates quality from confounders "without access to ground-truth labels," while `appendix/4_experiment_details.tex` tunes $\gamma_n$ and $\tau$ on a validation set and the anchor-based variants use human ratings. Clarify which results are entirely label-free.

- `sections/4_experiments.tex` reports "11 - 20 LLMs as our judges," but the model list in `appendix/4_experiment_details.tex` gives ten models for scoring tasks and nineteen for classification and preference tasks, and `appendix/4_x_programmatic_judges.tex` refers to "our 10 LLM-based evaluators." The stated range does not cover ten. Confirm the counts per experiment.

- `sections/4_experiments.tex`: the latent-factor interpretation reports Spearman correlations of roughly 0.12 and -0.07 for the CARE-Tensor confounder on PKU-Safer. Confirm whether associations of this magnitude support the stated interpretation, and whether significance was assessed.
