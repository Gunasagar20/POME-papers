# Next Steps Before Uploading to IEEE Access

These two archives in `Updated_LaTeX_For_Overleaf/` already have the automated LaTeX improvements applied without disturbing your synchronized files in `paper 1/` and `paper 2/`:

1. Removed all 12 (Paper 1) and 11 (Paper 2) repetitive per-section AI footnotes while keeping full IEEE AI disclosure + author responsibility in `Acknowledgment` (and keeping all bibliography numbers unchanged).
2. Reframed the opening of both Abstracts so prescreening editors immediately see the IEEE systems-optimization / algorithmic-verification contribution.

## Manual Edits Still Required Before Compiling & Submitting
Because `pdflatex` is not installed on this computer and the following require author verification / empirical data:

- **Paper 1 (`Paper1_LaTeX_Updated_Compile_First.zip`):**
  1. Read the full text of the 6 baseline papers in Table 1 (`[15], [17], [20], [22], [51], [52]`), verify the `Y/N/?` entries, and remove `"based on the abstracts we could access"` / `"based on abstracts only"` / `"Abstracts-only literature comparison"` from Section II.E, Table 1, and Table 7.
  2. Add 3-5 relevant IEEE citations (e.g., *IEEE Access*, *IEEE Trans. Engineering Management*, *IEEE Systems Journal*).
  3. If possible, replace key assumed parameters (e.g., transport tariff, bulk density, or moisture measurements) with real local measurements/quotes so the study is not 100% synthetic.

- **Paper 2 (`Paper2_LaTeX_Updated_Compile_First.zip`):**
  1. Add 3-5 relevant IEEE citations in Related Work (currently only 1 of 19 references is IEEE).
  2. If possible, run the checkout audit on a small sample of real recorded checkout baskets/fee schedules from Blinkit/Zepto/Swiggy Instamart so the paper is not evaluated solely on constructed rupee tables.

- **Both Papers:**
  1. Upload each updated `.zip` to **Overleaf** (or compile locally with TeX Live/MiKTeX using `pdflatex` + `bibtex`) to generate the **new matching PDF**.
  2. Replace the old PDF and LaTeX `.zip` inside `paper 1/` and `paper 2/` with your newly compiled PDF + updated `.zip` so source and PDF match 100%.
