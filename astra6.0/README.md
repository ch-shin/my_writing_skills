# Revised papers

Six papers revised from the original folders directly under `mywriting`, with one paper per folder. The nested `mywriting/opus5.0` alternate versions were not used. Original files in `mywriting` are unchanged.

The revised writing is in the LaTeX sources, including main-text sections and appendix prose. Each folder includes `EDITORIAL_NOTES.md` (important changes and ambiguous claims for author review) and `REVISION.diff` (the exact edits). The `*_revised.pdf` files are newly compiled revisions. Other PDFs copied with the sources are original assets.

| Paper folder | LaTeX entry point | Editorial notes |
| --- | --- | --- |
| iclr2022_uws | [main.tex](iclr2022_uws/main.tex) | [Changes and author-review flags](iclr2022_uws/EDITORIAL_NOTES.md) |
| iclr2024_roboshot | [iclr2024_conference.tex](iclr2024_roboshot/iclr2024_conference.tex) | [Changes and author-review flags](iclr2024_roboshot/EDITORIAL_NOTES.md) |
| iclr2025_datacentric_w2s | [iclr2025_conference.tex](iclr2025_datacentric_w2s/iclr2025_conference.tex) | [Changes and author-review flags](iclr2025_datacentric_w2s/EDITORIAL_NOTES.md) |
| icml26_CARE | [main.tex](icml26_CARE/main.tex) | [Changes and author-review flags](icml26_CARE/EDITORIAL_NOTES.md) |
| neurips2023_sbm | [neurips_2023.tex](neurips2023_sbm/neurips_2023.tex) | [Changes and author-review flags](neurips2023_sbm/EDITORIAL_NOTES.md) |
| neurips2024_otter | [main.tex](neurips2024_otter/main.tex) | [Changes and author-review flags](neurips2024_otter/EDITORIAL_NOTES.md) |

## Editorial approach

- Shortened repetitive motivation, method descriptions, and results prose.
- Improved sentence structure and transitions while retaining technical terminology and the authors' voices.
- Corrected grammar and typos; retained scientific claims, conditions, numerical results, and uncertainty.
- Left ambiguous scientific wording for author review instead of inferring corrections. Experimental prompts, mathematical statements, and algorithm logic were preserved. Unused historical drafts and supporting files were retained.

## Initial editorial validation

- Revised 76 LaTeX files across six papers.
- All six primary entry points pass a single draft-mode `pdflatex` compilation; the original entry points also pass.
- Numerical tokens, table contents, citation commands, reference targets, inclusion paths, and supporting files match the originals.
- Mathematical expressions match, apart from removing two redundant occurrences of the paper-name macro `\SYSNAME`; no scientific notation or equation was changed.
- This is an editorial revision, not verification of the scientific results. Author-review flags remain unresolved. Draft-mode compilation checks TeX processing; it does not establish publication-ready pagination or resolved bibliography/cross-reference output.

## Compiled PDFs

All six revised papers were compiled with `latexmk -pdf`, including BibTeX and repeated LaTeX passes. There are no unresolved citations, undefined references, or duplicate-label warnings in the final builds.

| Paper | Compiled PDF | Pages |
| --- | --- | --- |
| iclr2022_uws | [PDF](iclr2022_uws/uws_revised.pdf) | 33 |
| iclr2024_roboshot | [PDF](iclr2024_roboshot/roboshot_revised.pdf) | 33 |
| iclr2025_datacentric_w2s | [PDF](iclr2025_datacentric_w2s/datacentric_w2s_revised.pdf) | 39 |
| icml26_CARE | [PDF](icml26_CARE/care_revised.pdf) | 37 |
| neurips2023_sbm | [PDF](neurips2023_sbm/sbm_revised.pdf) | 42 |
| neurips2024_otter | [PDF](neurips2024_otter/otter_revised.pdf) | 38 |

Compilation repairs: gave unused duplicate labels unique names in UWS and OTTER, removed an extra pre-caption table label in OTTER, corrected “CLIPPR it requires,” and added a title line break in RoboShot to prevent splitting “Models.” Equations, results, citation keys, and intended reference targets were retained.

All pages were rendered for visual overview, and first pages were inspected at higher resolution. Nonfatal typesetting warnings (including overfull boxes in existing tables/equations and template-package warnings) remain; these builds preserve the papers' existing layout rather than undertaking a full reformat. Build logs and intermediate files are in each paper's `build/` directory.
