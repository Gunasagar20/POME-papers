# Paper 1 — FLOW-CYCLE

## Files for a submission package

- `Manuscript_IEEE_Access.pdf` — rebuilt manuscript, 16 pages.
- `Paper1_LaTeX_Updated_Compile_First.zip` — matching LaTeX source, bibliography, IEEE files, fonts, and vector figures. Build instructions are in the archive's `README.md`.
- `Supplementary_Materials.pdf` — proofs, parameter register, extended results, and field-validation protocol.
- `Supplementary_Code_and_Data.zip` — code, constructed scenarios, results, and data provenance.
- `Cover_Letter_IEEE_Access.pdf` — cover letter PDF.
- `Cover_Letter_IEEE_Access.md` — editable cover-letter source.

## Scope and evidence

FLOW-CYCLE is a computational methods study using synthetic networks and assumed process parameters. No Phool operational records, process measurements, or transport quotes were supplied or collected. The paper now states this directly and does not present its numerical results as Phool field results. The field protocol describes what would need to be measured before making company-specific recommendations.

The paper's literature comparison was rewritten to describe documented scope without unsupported yes/no novelty claims. The 12 provided unit tests passed. The full optimization benchmark was not rerun in this revision; authors should do so and verify the reported numbers before submission. AI assistance remains disclosed in the acknowledgment and relevant section notes in line with IEEE guidance.

## Build

Extract the LaTeX archive and run the four pdfLaTeX/BibTeX commands in its `README.md`. The included PDF was rebuilt from this source bundle.
