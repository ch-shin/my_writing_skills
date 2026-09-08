# Editorial notes

## Main changes

- Made the easy/hard overlap intuition more direct and split the long abstract explanation into two sentences.
- Reduced repetition and rhetorical emphasis in the motivation, theory overview, and experimental discussion.
- Improved grammar in the overlap detection description, appendix procedures, and proof transitions while retaining notation and results.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/framework.tex`: “the sample complexity ... is given by $|D_{overlap}|$” appears to describe the number of informative samples, rather than a sample complexity requirement. Confirm the intended technical claim. The noisy-label discussion also introduces $D_2$ without defining its relationship to $\Dw2s$.

- `sections/theory.tex`: “any smaller value of c fails the expansion criterion” should be checked against the direction of the expansion inequality. The phrase “error rate in estimating the correct overlap density” describes a displayed classifier-disagreement term, which may have a different intended meaning.

- `sections/theory.tex`: perfect hard-only detection assumes zero easy features, while the Gaussian mixture setup gives nonzero covariance to both feature blocks. Confirm whether “absent” features are deterministically zero or noisy.

- `sections/framework.tex` and `appendix/algorithm_details.tex`: the main UCB algorithm initializes K sources and then runs T rounds, whereas the detailed version runs only T total rounds. The detailed pseudocode selects k* but samples from D_k and uses S/O without consistently defining them. These algorithmic choices remain unchanged.

- `appendix/theory_details.tex`: the text says the main theorem follows by setting eta=q=0, whereas the main theorem retains q and robustness terms. The UCB proof also appears to reverse a confidence-event inequality and identifies population regret with an empirical detected-overlap expression. Please check the intended statements and noise assumptions.

- `appendix/additional_experiments.tex`: the easy-only/hard-only ablations say the model trains “exclusively” on one region while also fixing nonzero counts in other regions. Confirm which points enter training. The main synthetic description and appendix also differ on whether training uses only overlap points.

- `appendix/experiment_details.tex`: the WRENCH dataset list contains ten names, including Mushroom, but the main text reports nine and the results table has nine. Confirm the dataset list.
