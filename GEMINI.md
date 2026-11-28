# Academic Writing Guideline for Gemini

Write for **human readers who have limited time and attention**. A paper is a clear scientific argument meant to be pleasant and easy to read—not an exhaustive lab log, a defensive checklist, or a showcase of elaborate vocabulary.

This guide distills recurring writing patterns from my six reference papers in `mywriting/` (**UWS** `iclr2022_uws`, **SBM** `neurips2023_sbm`, **RoboShot** `iclr2024_roboshot`, **OTTER** `neurips2024_otter`, **Data-Centric W2S** `iclr2025_datacentric_w2s`, and **CARE** `icml26_CARE`). Use it alongside `WRITING_GUIDE.md`. Before drafting or revising a section, read the matching active LaTeX section from one or two papers in `mywriting/` (ignoring commented-out drafts) to calibrate tone, pacing, and level of detail.

---

## Core Principles

### 1. Write for busy human readers
- **Make the paper effortless to skim and pleasant to read.** A tired reviewer reading only the abstract, introduction, figures/captions, and topic sentences should grasp the problem, why prior methods fall short, the core idea, and what the evidence shows.
- **Keep the main text focused on the argument.** Every paragraph should advance the story. Offload dataset lists, prompt templates, hyperparameter grids, full per-dataset breakdowns, proofs, and secondary ablations to the appendix—just as in `mywriting/`.
- **Let figures, tables, and captions carry the details.** Use prose to explain the takeaway and *why* a pattern happens, not to recite every row or column of a table. Make captions self-contained by stating the main finding in 1–2 sentences.

### 2. Value conciseness and simplicity
- **Avoid verbose prose.** Use plain, direct technical English. If a sentence can be shorter without losing precision, shorten it.
- **Cut filler and ceremonial phrasing.** Avoid throat-clearing (*"It is worth noting that..."*, *"Furthermore, it is important to emphasize..."*, *"In the remainder of this section, we will now proceed to..."*) and inflated adjectives (*"novel"*, *"sophisticated"*, *"comprehensive"*, *"intricate"*, *"pivotal"*, *"paramount"*, *"unprecedented"*, *"unlocks"*, *"delves into"*).
- **Use concrete subjects and active verbs.**
  - *Avoid:* "Our comprehensive framework leverages a principled adjustment mechanism to facilitate substantial gains in zero-shot robustness."
  - *Prefer:* "We adjust zero-shot predictions using optimal transport and an estimate of the downstream label distribution."
- **Say each point once, in the right place.** Do not repeat the same motivation or summary across the abstract, introduction, method preamble, experiment intro, and conclusion.
- **Keep notation and terminology light and consistent.** Introduce a symbol only if it is used later and clarifies the argument. Use the same technical term for the same concept rather than cycling through synonyms.

### 3. Keep statistical and experimental clutter out of the prose
- **Do not scatter seed numbers, p-values, test statistics, or implementation minutiae everywhere.** They interrupt reading and add noise without clarifying the scientific point.
- **State experimental protocols once.** Mention the number of runs or splits (e.g., *"averaged over 5 runs"* or *"mean of 10 random samplings"*) once in the setup or table/figure caption—never in every result sentence, and never list raw seed IDs (e.g., `seeds 0, 1, 2, 3, 4`) in main-text prose.
- **Use p-values sparingly.** Only report formal significance tests when a subtle or marginal difference genuinely requires one. For clear empirical trends, report clean summary numbers in prose and put standard deviations or error bars in tables and plots.
- **Report only the numbers that carry the argument.** Give key aggregates with their metric and setting (average gain, worst-group accuracy, win count, or notable failure case), and let tables hold the rest.
  - *Avoid:* "Across 5 random seeds (0, 1, 2, 3, 4), our method achieves 84.32% ± 0.41% compared to 79.18% ± 0.63% for the baseline ($t = 14.2$, $p = 3.1 \times 10^{-5}$, batch size 64, lr $10^{-4}$)."
  - *Prefer:* "Our method improves accuracy by 5.1 points over the baseline (Table 1)."

---

## Extracted Style Patterns from `mywriting/`

### Abstract: Tight 6–8 Sentence Argument
Follow the recurring progression across RoboShot, OTTER, UWS, SBM, W2S, and CARE:
1. **Context / paradigm** (1 sentence): Establish the setting directly (*"Zero-shot inference is a powerful paradigm..."*, *"LLM-as-a-judge ensembles are the standard paradigm..."*).
2. **Concrete limitation** (1–2 sentences): Pinpoint the exact flaw or broken assumption (*"However, ..."*).
3. **Method and core mechanism** (1–2 sentences): Introduce the approach and explain *how* it works in plain terms, not buzzwords.
4. **Theoretical result** (1 sentence): Start directly with *"Theoretically, we..."* and state what is characterized or bounded.
5. **Empirical evidence** (1–2 sentences): Start directly with *"Empirically, we..."* (or *"Across N benchmarks, ..."*) with headline numbers, metric, and setting—plus at most one substantive extension. Skip generic closing hype.

### Introduction: 5-Step Narrative Arc
Each paragraph should create the need for the next:
1. **Capability + concrete failure:** Open with the paradigm and ground the failure immediately in a concrete example or Figure 1 (e.g., `waterbirds` with `water background` in RoboShot; biased `Abyssinian`/`Persian` predictions in OTTER Fig. 1).
2. **Why prior work cannot solve this setting:** Frame related approaches by the specific requirement or assumption that blocks them (labeled downstream data, fine-tuning compute, manual concept specification, access to pretraining label balance $P_s(Y)$, or judge independence).
3. **Pivotal question + key observation:** A focused question works well to crystallize the challenge (e.g., *"Can we robustify zero-shot models without (i) labeled data, (ii) training or fine-tuning, or (iii) manual identification?"*), followed immediately by the key observation explaining *why* progress is possible.
4. **Method overview:** Briefly explain what inputs the method takes and how the mechanism works (plus key variants if any, such as CARE-SVD and CARE-Tensor).
5. **Theory, empirical highlights, and contributions:** Give a 2–3 sentence summary of theoretical and empirical results, followed by a compact 3–5 item contributions list (one concise sentence per item).

### Method & Problem Setup: Simple Models, Worked Examples, Causal Intuition
- **Start with a brief roadmap** (1–2 sentences) stating what the section establishes before introducing notation.
- **Start from a simple, tractable model** (*"For simplicity, we assume..."*), explicitly noting where real-world data departs from the model and how the practical algorithm handles it (e.g., orthonormal concept mixtures in RoboShot; easy/hard feature split $x = [x_{\text{easy}}, x_{\text{hard}}]$ in W2S).
- **Use a short worked toy example (`\paragraph{Example.}`):** Show the failure and the fix with concrete numbers in 1–2 short paragraphs so the reader sees the mechanism work by hand (as in RoboShot's Waterbirds dot-product calculation and OTTER's $2\times 2$ score/transport matrix example).
- **Introduce components when obstacles arise:** Let the problem drive the structure (*"In practice, however, overlap points are latent... To address this..."*; *"While OTTER offers efficient adaptation, it requires a batched set... To address this, we introduce R-OTTER..."*).
- **Make "Intuitively" an actual explanation:** State what information is available, how it is used, and why it produces the outcome.
  - *Avoid:* "Intuitively, overlap improves generalization by facilitating knowledge transfer."
  - *Prefer:* "A weak model can label overlapping points using the easy pattern; the strong model uses these labels to learn the hard pattern and generalize to hard-only points."

### Theoretical Analysis: Digestible and Interpreted
- **Open with a short roadmap** of the main results—e.g., a 3–4 item inline list `(a) ... (b) ... (c) ...` (OTTER) or `(i) ... (ii) ... (iii) ... (iv) ...` (CARE).
- **Defer proofs and boilerplate technical conditions to the appendix.** Keep main-text theorem statements clean and readable.
- **Interpret every theorem immediately afterward.** In 2–4 plain sentences (or a compact bulleted breakdown of the bound's terms, as in OTTER's perturbation bound), explain what the result means: what drives the rate, what happens in the noiseless/ideal limit, and how it guides practice.

### Experiments: Claim-Driven, Structured, and Clutter-Free
- **Lead with a Claims Roadmap:** Open the Experiments section with a brief bulleted list (or short paragraph) of the claims being tested, linking each to its subsection (as in RoboShot, CARE, SBM, and OTTER).
- **Group shared details once:** Put **Datasets & Metrics** and **Baselines** once up front, deferring full lists, prompts, and hyperparameters to the appendix.
- **Use compact `Setup.` and `Results.` blocks per subsection:**
  - Optionally start with a 1-sentence hypothesis (*"We hypothesize that..."* / *"We validate the claim that..."*).
  - **`Setup.`** states only what is needed to understand that experiment (datasets, models, key design choices, and pointer to the appendix).
  - **`Results.`** states the main takeaway first, highlights key aggregate numbers, interprets *why* patterns occur, and honestly analyzes interesting failures or caveats (e.g., one-hot features hurting nearest-neighbor OT on Adult in SBM; class imbalance lowering F1 on CivilComments in SBM; hyperparameter sensitivity of Prior Matching on imbalanced datasets in OTTER; low/medium/high overlap regimes in W2S).

### Conclusion: Brief and Concrete
- **Keep it to one short paragraph (3–6 sentences)**—or two very short paragraphs if adding a brief limitations/future work note (as in W2S).
- Recap the problem, the core idea, and the main theoretical and empirical takeaways in plain language without repeating the introduction or adding hype.

### Voice, Emphasis, and Calibration
- **Use formatting sparingly for scannability:** Occasional italics or bold on a single core phrase per paragraph (e.g., *"do not tackle the zero-shot setting"*, *"contain actionable insights"*) helps skimming readers locate the claim. Do not bold every sentence or every number.
- **Use natural logical transitions:** *"However,"*, *"As a result,"*, *"To address this,"*, *"Crucially,"*, *"Theoretically, ... Empirically, ..."*, and em-dashes (`---`) for concise parentheticals or contrasts.
- **Stay faithful to the evidence:** Preserve assumptions, qualifiers (*"under mild conditions"*, *"in evaluated settings"*, *"can improve"* vs. *"improves"*), and failure cases. Never invent numbers, citations, or unsupported claims.

---

## Quick Self-Check Before Finishing a Draft

1. **Readability:** Would a busy researcher with limited time enjoy reading this, or does it feel dense and exhausting?
2. **Conciseness:** Can I cut 15–25% of the words without losing scientific content?
3. **No clutter:** Are random seed IDs, gratuitous p-values, redundant standard deviations, and hyperparameter dumps out of the main prose?
4. **Show, don't hype:** Did I explain *how* and *why* (including concrete examples or interpretations) instead of relying on adjectives?
5. **Voice match:** Do the abstract progression, intro arc, `Setup.`/`Results.` rhythm, and short conclusion match the originals in `mywriting/`?
