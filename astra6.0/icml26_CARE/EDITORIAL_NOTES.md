# Editorial notes

## Main changes

- Split the abstract's long causal sentence and made the relationship between shared confounders and correlated errors more direct.
- Rewrote the algorithm overview to clearly explain the complementary limitations of spectral and tensor methods.
- Removed repeated promotional language and corrected grammar in the theory, related work, appendices, and broader-impact discussion.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/0_abstract.tex` and `sections/1_intro.tex`: standard averaging/voting is said to “implicitly assume” independence. Confirm whether this refers to a statistical model, a guarantee, or the motivation for these rules; the rules themselves do not require that assumption to be computed.

- `sections/2_method.tex`: the sparse graph is first said to produce sufficiently/approximately independent views and later exactly conditionally independent groups. Clarify the conditions for exact separation and the intended treatment of residual cross-view edges.

- `sections/2_method.tex`: “even this assumption can be removed by employing simple heuristics” leaves unclear what information identifies quality versus a confounder. The later leading-direction heuristic itself relies on quality producing a strong shared direction. Confirm the intended guarantee versus heuristic scope.

- `sections/2_method.tex`: “Gaussian prior” names an expression depending on observed judge scores and described elsewhere as a posterior responsibility. The fully Gaussian section also says third-order tensors carry no information after discussing central moments; clarify whether all tensors mentioned are centered.

- `sections/3_theory.tex`: K_JJ denotes the observable marginal precision, whereas the method uses it for a block of joint precision. The identifiability proposition should also clarify scale normalization and distinct effective eigenvalues: distinct d_i alone need not give distinct eigenvalues when column norms vary. Mathematical statements are unchanged.

- `sections/3_theory.tex`: the CP decomposition is assumed to have a “spectral gap.” Please identify the precise tensor/whitening operator and definition intended by this term.

- `sections/0_abstract.tex` claims recovery without ground-truth labels, while the experimental appendix tunes hyperparameters using validation performance and some experiments use labeled anchors/human judges. Clarify which results and procedures are entirely label-free.

- `appendix/2_algorithm_details.tex`: the generalizations discuss covariance as sparse plus low rank, whereas the Gaussian derivation uses precision. Confirm the intended matrix and assumptions for non-Gaussian cases. The conclusion has the same covariance/precision wording issue.

- `appendix/4_experiment_details.tex`: one synthetic setup says five simulated judges but describes three views with five features each; the main text and appendix model counts/ranges also need reconciliation. Prompt templates and model identifiers are preserved.
