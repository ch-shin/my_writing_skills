# Editorial notes

## Main changes

- Tightened the introduction and problem formulation, in particular the passage motivating a universal approach, so that the three advantages of existing WS frameworks and the cost of their specificity are stated once rather than restated.
- Clarified the algorithm section: the roles of the embedding, the mean parameters, the triplet system, and the backward mapping are now introduced in the order the algorithm applies them.
- Corrected grammar and typographical errors across the experiments and appendices; preserved all tables, figures, algorithm listings, and dataset feature lists.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/intro.tex` states that the approach is demonstrated on "five choices of problems never before tackled in WS" and lists five, while `sections/experiments.tex` opens with "four sample applications" and `sections/conclusion.tex` names three. Confirm the intended count.

- `sections/intro.tex` reports that "as few as five sources" outperform supervised learning on the ranking task, whereas `sections/ranking_exp/real.tex` reports that "as few as 12 LFs are sufficient" to beat a fully supervised model trained on 20\% of the data. Confirm whether these describe the same experiment.

- `appendix/additional_real.tex`: the sentence following the two BoardGameGeek tables states that performance is "similar to fully-supervised training on 5-10\% of the true labels." This holds for the ranking table (0.1915 against 0.1921 and 0.1829), but the regression table reports a WS MSE of 0.8824 against 0.4605 for fully supervised at 1\%. Confirm the scope of the claim.

- `sections/setup.tex`: the footnote permits $d_{\mathcal{Y}}$ to be $d^c$ and notes that squared Euclidean distance is "not itself a metric," while $\mathcal{Y}$ is introduced as a metric space with metric $d_{\mathcal{Y}}$. Since the isometric-embedding argument and Bourgain's theorem are stated for metrics, confirm which results require a true metric.

- `sections/theory2.tex`: the recovery rate is $O(n^{-1/4})$ for the quadratic (discrete) case and $O(n^{-1/2})$ for the continuous case, and the text attributes the slower rate to the quadratic system rather than to an information-theoretic limit. Confirm whether the $n^{-1/4}$ rate is believed to be tight.

- `sections/theory2.tex`: Corollary 1 assumes $U > \theta_a, \theta_b, \theta_c > 4\ln(2)$. Confirm the origin of the lower bound and whether it is satisfied by the LFs used in the experiments.

- `sections/setup.tex`: in the problems table the `\label` precedes the `\caption`, so `\ref{table:setups}` can resolve to the enclosing section rather than the table number. The ordering is preserved; swapping the two lines would fix it.
