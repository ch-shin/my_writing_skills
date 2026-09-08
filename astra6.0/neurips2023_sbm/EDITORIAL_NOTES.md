# Editorial notes

## Main changes

- Shortened the motivation and removed rhetorical emphasis while retaining the fairness, accuracy, and novelty claims.
- Clarified how source bias is modeled and how transport is used to refine weak labels.
- Corrected grammar in results, captions, dataset descriptions, and proof prose; preserved experimental prompt templates and labeling rules.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/abstract.tex` reports an accuracy gain of 32\%, whereas `sections/1_intro.tex` reports 32.5\%. Confirm the value and whether improvements are relative percentages or percentage points.

- `sections/2_setup.tex`: equal opportunity is described as equality of “predictive error,” but the equation specifies equality of true-positive rates. The counterfactual fairness sentence also leaves “keeping other variables causally not dependent on A” grammatically incomplete. Please confirm the intended definitions.

- `sections/3_method.tex`: $h_k(x)=h_k(g_k(x))=z$ appears to use x where the latent z may be intended. Identifying the higher-accuracy group is also equated with identifying the identity transformation; confirm the required assumption.

- `sections/4_theoretical_result.tex`: “arbitrarily unfair” is formalized through deterioration toward random guessing. The theorem assumes divergence of an expected distance; confirm whether stronger convergence assumptions are needed for the asserted expected-accuracy limit.

- `sections/4_theoretical_result.tex`: the recovery discussion says scaling is “inversely” related to effective ranks and then says greater spread makes recovery harder. “Intra-group parity” also appears in a comparison between groups. Confirm the intended bound interpretation.

- `sections/5_experiment.tex`: the synthetic true-label threshold is 0.5, the prose says “positive or equal,” and the LF threshold is 0, yet the LF is described as matching true labels. The covariance statement after a linear transform also uses Sigma as both transform and covariance. These formulas and claims are preserved.

- `sections/5_experiment.tex`: “Confidence intervals” are defined as 1.96 times the standard deviation of ten repetitions. Confirm whether these are variability bands or confidence intervals for the mean.

- `appendices/5_experiment_details.tex`: “While our method improves performance ... it does not imply accuracy improvement” needs clarification about the distinction between empirical improvement and a general guarantee.
