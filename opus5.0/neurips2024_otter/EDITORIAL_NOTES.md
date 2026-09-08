# Editorial notes

## Main changes

- Condensed the abstract and the experiments roadmap, which listed each section in a separate clause, into connected prose without dropping any section pointer.
- Clarified the method section's motivation for the cost matrix: the ideal choice depends on the unknown target posterior, and the classifier scores substitute for it.
- Corrected grammar and typographical errors in the theory, appendices, and experiment descriptions, including a duplicated sentence in the R-OTTER results; preserved all tables, figures, and prompt templates.

## Author review needed

The following issues are preserved for author review; no scientific correction is inferred.

- `sections/0_abstract.tex` reports average text classification gains of 15.9\%, whereas `sections/1_intro.tex` and `sections/4_experiments.tex` report 15.5\% and the caption of Table 1 reports an image lift of 4.9\% against 4.8\% in the body. Confirm the intended values.

- `sections/3_theory.tex`: the perturbation bound is stated "where $1 \leq p \leq \infty$," but no $p$ appears in the inequality. This looks like a leftover from a general-norm version of the statement; the mathematics is unchanged.

- `sections/3_theory.tex`: Theorem 2 assumes the pretrained model is calibrated for the source distribution, while the motivation for OTTER is that zero-shot models are miscalibrated toward the pretraining label distribution. Clarify how strong the calibration requirement is relative to the practical setting.

- `appendices/2_algorithm_details.tex`: in the BBSE algorithm the source class balance is written as a sum over $i=1,\dots,n$ divided by $m$, mixing the source and target sample sizes. The confusion matrix is introduced as $V$ but defined through entries $A_{jk}$, and the given expression for $A_{jk}$ does not depend on $j$. Please confirm the intended estimator.

- `sections/2_method.tex` and `sections/4_experiments.tex`: OTTER is described as tuning-free, while the baseline is tuned by grid search on a labeled validation set of 10 examples per class, and the few-shot experiments use labeled data for BBSE. Clarify which comparisons are label-free and which are not.

- `sections/4_experiments.tex`: CivilComments zero-shot accuracy appears as 48.4 in Table 1 and 48.3 in Table 2, and GenderBias as 84.1 and 84.0. Confirm whether these reflect different runs or a transcription difference.

- `sections/4_experiments.tex`: the selection-bias results report RStd reductions "by as much as 25.7\%" where the table entries are standard deviations of recalls in percentage points. Confirm whether the reported reduction is relative or in points.
