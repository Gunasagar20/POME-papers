# Review and completion status — 10 December 2026

The repository contained two IEEE Access manuscript packages and an outdated checklist. The checklist referred to a missing `Updated_LaTeX_For_Overleaf` folder and described source files and PDFs that were not present at that location. The actual project source bundles were located, revised, rebuilt, and copied into the two paper folders.

## Completed changes

- Rewrote Paper 1's literature positioning and comparison table to describe documented study scope, removing unsupported binary novelty claims. Added relevant IEEE supply-chain and engineering-management references.
- Expanded Paper 2's related work with IEEE Transactions on Engineering Management publications and clarified how the checkout audit differs from retailer policy optimization.
- Retained and clarified AI-tool acknowledgments and section-level citations. IEEE Access requires disclosure of AI-generated text in the acknowledgment and citations for affected sections; see the [submission guidelines](https://ieeeaccess.ieee.org/authors/submission-guidelines/).
- Rebuilt both manuscripts from their LaTeX sources and recompiled the extracted archives. The final PDFs are 16 and 10 pages. Their page-by-page extracted text matches the archive rebuilds; logs show no fatal errors, undefined citations/references, or BibTeX warnings. Visual checks found no clipped content. The template still emits nonfatal overfull-box warnings.
- Added the Paper 2 reproducibility supplement and a file map in each paper folder. Updated both cover letters to remove unconfirmed no-competing-interests claims and to describe the supplement contents accurately.

## Evidence limits that remain

- **Paper 1:** its results use constructed networks and assumed process parameters. No Phool operational records, process measurements, or local transport quotes were provided. The manuscript therefore presents a computational study and a field protocol; it does not claim a Phool-validated operating recommendation.
- **Paper 2:** its numerical scenarios use constructed prices and eligibility rules. No live platform checkout observations or transaction records were provided. The manuscript presents an algorithmic benchmark and a field-validation protocol; it does not claim observed platform performance or consumer behavior.

These data gaps cannot be fixed by editing the manuscript. The conclusions are limited to the documented models and constructed scenarios. The model scripts and generated scenario files were not changed. The FLOW-CYCLE unit suite passed (12/12), but its full optimization benchmark was not rerun. The checkout audit reproduction completed: 240 exhaustive validation cases passed and the 1,200-case independent benchmark reproduced 1,200 oracle matches. Authors should still review the outputs and verify every number before submission. Collecting company or platform measurements would support a future empirical revision.

## Before submission

Review the final PDF and metadata with all authors, confirm affiliations and declarations, and check the selected journal's current instructions in its submission portal. These files are prepared for review; no manuscript has been submitted, and acceptance cannot be guaranteed.

## Venue note

The packages remain formatted for IEEE Access. IEEE's September 2026 title list classifies IEEE Access as Q2; if the course requires a Q1 journal, the venue selection must change before submission. This repository does not represent IEEE Access as Q1.
