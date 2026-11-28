# Academic Writing Guideline for Gemini

Write for **human readers who have limited time and attention**. A paper is a clear scientific argument meant to be pleasant and easy to read—not an exhaustive lab log, a defensive checklist, or a showcase of elaborate vocabulary.

Use this guide alongside `WRITING_GUIDE.md` and the reference papers in `mywriting/`. Before drafting a section, read the corresponding active LaTeX section from one or two papers in `mywriting/` (ignoring commented-out drafts) to calibrate tone, pacing, and level of detail.

---

## Core Principles

### 1. Write for busy human readers
- **Make the paper effortless to follow.** A tired reviewer skimming the abstract, introduction, figures, and topic sentences should understand what the problem is, why prior methods fall short, what the core idea is, and what the evidence shows.
- **Prioritize narrative flow over completeness in the main text.** Every paragraph should advance the argument. Move secondary ablations, corner cases, and implementation minutiae to the appendix so the main story stays clean and readable.
- **Let figures and tables do their job.** Use prose to explain the takeaway and *why* a result happens—do not mechanically narrate every row, column, or number already shown in a table or plot.

### 2. Value conciseness and simplicity
- **Cut verbose prose.** Say things directly in plain, natural technical English. If a sentence can be shorter without losing precision, shorten it.
- **Avoid filler and ceremonial phrasing.** Skip throat-clearing ("It is worth noting that...", "Furthermore, it is important to highlight...", "In the remainder of this section, we will now proceed to...") and inflated adjectives ("novel", "sophisticated", "comprehensive", "intricate", "pivotal", "paramount", "unprecedented", "unlocks", "delves into").
- **Prefer concrete subjects and active verbs.**
  - *Avoid:* "Our comprehensive framework leverages a principled adjustment mechanism to facilitate substantial gains in zero-shot robustness."
  - *Prefer:* "We adjust zero-shot predictions using optimal transport and an estimate of the downstream label distribution."
- **Say each point once, in the right place.** Avoid repeating the same motivation or summary across the abstract, introduction, method preamble, experiment intro, and conclusion.
- **Keep notation light.** Introduce a symbol only if it is used later and clarifies the argument. Repeat the same technical term for the same concept rather than cycling through synonyms.

### 3. Keep statistical and experimental clutter out of the prose
- **Do not sprinkle seed numbers, p-values, test statistics, or implementation minutiae everywhere.** They interrupt reading and add noise without helping the reader understand the scientific point.
- **State protocols once.** Mention the number of runs or splits (e.g., "averaged over 5 runs") once in the experimental setup or table caption—not in every result sentence, and never list raw seed IDs (e.g., `seeds 42, 123, 456`) in main-text prose.
- **Use p-values sparingly.** Only report statistical significance tests when a subtle or marginal comparison genuinely requires formal testing. For clear empirical trends, report clean means (with standard deviations in tables or error bars in plots) and highlight the takeaway.
- **Report the numbers that carry the argument.** In prose, give the key summary numbers with their metric and setting (e.g., average gain, worst-group accuracy, main failure mode). Leave exhaustive per-dataset breakdowns, hyperparameter grids, hardware specs, and prompt templates in tables or the appendix.
  - *Avoid:* "Across 5 random seeds (0, 1, 2, 3, 4), our method achieves 84.32% ± 0.41% compared to 79.18% ± 0.63% for the baseline ($t = 14.2$, $p = 3.1 \times 10^{-5}$, batch size 64, lr $10^{-4}$)."
  - *Prefer:* "Our method improves accuracy by 5.1 points over the baseline (Table 1)."

---

## Section-by-Section Expectations

- **Abstract:** Follow a tight progression: *problem → specific limitation → key idea and mechanism → theoretical and empirical evidence*. Keep it compact and concrete; skip generic closing hype.
- **Introduction:** Make each paragraph create the need for the next. Frame prior work by the concrete requirement or assumption that blocks it in your setting (e.g., needing labeled data, fine-tuning, or the pretraining label distribution). Explain the key observation clearly before summarizing contributions.
- **Method & Theory:** Explain the intuition and mechanism *before* or *alongside* formal definitions. When writing "Intuitively," provide an actual causal explanation—what information is available, how it is used, and why it works. Keep assumptions and scope attached to claims.
- **Experiments:** Organize around the claims being tested. Use compact **Setup** and **Results** paragraphs (as in `mywriting/iclr2024_roboshot` and `mywriting/neurips2024_otter`). Interpret patterns and explain interesting successes or failures rather than dumping logs into prose.
- **Claims and Evidence:** Never overclaim or invent results. Distinguish observations, theoretical guarantees, and empirical findings, and keep qualifiers ("in evaluated settings", "under mild conditions") intact.

---

## Quick Self-Check Before Finishing a Draft

1. **Readability:** Would a busy researcher enjoy reading this, or does it feel dense and exhausting?
2. **Conciseness:** Can I cut 15–25% of the words without losing any scientific content?
3. **Clutter:** Did I keep random seed numbers, gratuitous p-values, redundant standard deviations, and hyperparameter dumps out of the main prose?
4. **Clarity:** Does every section explain *why* and *how* instead of relying on vague adjectives?
5. **Alignment:** Does the tone and pacing match the originals in `mywriting/`?
