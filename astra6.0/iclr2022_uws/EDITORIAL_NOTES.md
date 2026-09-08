# Editorial notes

## Main changes

- Streamlined the motivation and universal label model overview while preserving the scope and conditions of the claims.
- Clarified the sequence of embedding, moment estimation, parameter recovery, and inference.
- Corrected grammar and reduced repetition in the experimental descriptions, mixed-label extension, and proof explanations.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/experiments.tex` says four applications but includes five; the introduction lists five and the conclusion names three. Confirm how the paper should describe its application count.

- `sections/intro.tex` says as few as five ranking sources outperform the supervised comparison, whereas `sections/ranking_exp/real.tex` discusses twelve simulated LFs. Confirm whether these refer to different experiments and make the distinction explicit.

- `sections/setup.tex`: the regression example defines Y as R but says sources lie in R^d. The isometric-embedding discussion also says probabilities are preserved; confirm the intended base measure/support conditions for continuous spaces.

- `sections/algorithm.tex`: the mean parameter expression $\mathbb{E}[d_G(g(\lambda^a)g(y))]$ appears to omit an argument separator. The claim that Gaussian canonical parameters are inverses of mean parameters needs its intended covariance parameterization specified.

- `sections/theory2.tex`: the ranking embedding says a coordinate is 1 “if in pi we have i < j,” after already requiring i < j to select coordinates. Confirm that the intended comparison is the relative order of items in the permutation.

- `sections/gaussian_exp/real.tex`: “our label estimator is consistent, while majority vote is not” should be scoped to the intended model and asymptotic quantity. The numerical experiment alone does not specify that scope.

- `sections/sdps.tex` and `appendix/experiment_details.tex`: the task is called semantic dependency parsing, but uses Universal Dependencies, Stanza, and UAS. Confirm the intended terminology. The appendix also uses a subset of true labels to estimate distances; clarify this exception to the general no-label setting.

- `appendix/experiment_details.tex`: the exponential-map discussion treats geodesics as shortest paths and tangent-vector length as endpoint distance for general manifolds. Confirm whether these statements are intended only for the hyperbolic setting or locally.

- `appendix/triplet_proof.tex`: the ranking recovery proof describes pairwise agreements while expressing their sum as Kendall distance; confirm the intended event/complement. Equation-number references and existing malformed notation are left unchanged.

## Compilation follow-up

The paper was compiled to a `*_revised.pdf` file. See the parent README for minor label, grammar, and title-line-break repairs made during compilation; `REVISION.diff` includes these changes.
