# Editorial notes

## Main changes

- Shortened the motivation and OT formulation, keeping the original cost functions, constraints, and claims.
- Replaced promotional and repetitive results language with direct statements; corrected grammar in captions and appendices.
- Clarified proof transitions and experimental procedures without changing theorem statements, numerical results, or citations.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/0_abstract.tex`: text accuracy improves by 15.9\%, whereas the introduction and results report 15.5\%. The main results caption reports 4.9\% for images, whereas the abstract and results report 4.8\%. Confirm the intended values and whether improvements are relative percentages or percentage points.

- `sections/2_method.tex`: “this procedure naturally matches” the target label distribution is exact for the transport plan, but may require integrality and tie-handling conditions for its row-wise argmax labels. Please specify the intended scope.

- `sections/3_theory.tex`, label shift invariance: the theorem uses the true target label marginal, but its proof in `appendices/3_theory_details.tex` assumes the empirical marginal of Bayes predictions. These need not coincide. Confirm the intended assumption before revising the recovery claim.

- `sections/3_theory.tex` and `appendices/3_theory_details.tex`, R-OTTER: confirm whether “optimal” refers to classification predictions or cross-entropy on hard pseudolabels. The method trains with cross-entropy, while matching Bayes decisions does not by itself specify the optimal probability scores.

- `sections/4_experiments.tex`: the synthetic Bayes classifier formula contains a +1 term and a mismatched math/text delimiter. Confirm the intended threshold; its mathematical text is unchanged.

- `appendices/2_algorithm_details.tex`: the BBSE algorithm switches between V and A, uses n in a source sum with m samples, and gives a confusion-matrix expression without an explicit source-label condition. Confirm the intended algorithm. The prior-matching vector also has dimension n rather than K.

- `appendices/3_theory_details.tex`: the cost-perturbation proof uses probability inequalities whose sign should be checked against the negative-log cost definition. “Smallest eigenvalue” and “covariance matrix” in the BBSE bound also need checking against the intended matrix and cited result.

- `appendices/4_experiment_details.tex`: “total variance” appears alongside the formula for total variation distance; the linear-probing comparison heading says the number of classes varies while the text varies samples per class. These terminology choices are preserved for confirmation.

## Compilation follow-up

The paper was compiled to a `*_revised.pdf` file. See the parent README for minor label, grammar, and title-line-break repairs made during compilation; `REVISION.diff` includes these changes.
