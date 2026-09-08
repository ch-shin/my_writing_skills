# Editorial notes

## Main changes

- Rewrote the introduction so that the easy/hard pattern mechanism and the reason overlaps enable generalization are stated in a single progression, and the practitioner-facing recommendation follows from it.
- Clarified the framework section, in particular the partition of the dataset and the two insights underlying the overlap detection algorithm, which were previously split between the body and a commented block.
- Corrected grammar and typographical errors in the theory, experiments, and appendices; preserved all tables, figures, algorithm listings, and dataset statistics.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/theory.tex`: Theorem 1 reads "Then, the classifier $\fwtos$, $\fwtos$ satisfies the following error bound," which appears to be a duplication. The mathematics is unchanged.

- `sections/theory.tex`: Theorem 3 bounds the expected regret by $O(\sqrt{K \log T / t})$, but the discussion that follows states a rate of $O(\sqrt{\log T / T})$, dropping the dependence on the number of sources $K$. The closing sentence also writes $o^*(T)$ for the quantity defined earlier as the constant $o^*$. Confirm the intended statement.

- `sections/theory.tex`: the overlap detection analysis argues that hard-only points give $\fw(x) = \sigma(0) = 0.5$ and concludes "perfect accuracy of detecting hard-only points" using $\tau_{\text{hard}} = 0.5$. An easy-only or overlap point with $\theta^\top \tilde{x} = 0$ would also yield 0.5. Confirm whether an assumption excludes this case.

- `sections/framework.tex`: assumption (A3) states $\varepsilon_1 \ll \varepsilon_2$ as an assumption, while the surrounding text derives it from (A2). Clarify whether (A3) is assumed or implied.

- `sections/framework.tex` and `sections/experiment.tex`: the algorithm is motivated by not knowing a priori which sources have high overlap density, but the data selection experiment constructs $D_1$ and $D_2$ with overlap densities of 0.9 and 0.1 using the detection algorithm itself. Confirm how this affects the interpretation of the bandit comparison.

- `sections/experiment.tex`: the three regimes are defined partly by the noise level of overlap detection, which is not measured on the real datasets. Confirm how a regime is assigned to a given dataset in Figure 2.

- `appendix/algorithm_details.tex`: the theory analyzes inner-product overlap scores with a maximum, while the implementation uses the absolute cosine similarity computed from last-layer activations rather than inputs. Confirm that the guarantee is intended to transfer to the implemented statistic.
