# Paper 2 — Quick-commerce checkout audit

## Files for a submission package

- `Net_Cost_Checkout_Audit_IEEE_Access.pdf` — rebuilt manuscript, 10 pages.
- `Paper2_LaTeX_Updated_Compile_First.zip` — matching LaTeX source, bibliography, IEEE files, fonts, and vector figures.
- `IEEE_Access_Editable_LaTeX.zip` — duplicate name for the same LaTeX source bundle; use either one, not both.
- `IEEE_Access_Reproducibility_Supplement.zip` — analysis scripts, constructed inputs and outputs, vector figures, and field protocol.
- `Cover_Letter_IEEE_Access.pdf` — cover letter PDF.
- `Cover_Letter_IEEE_Access.md` — editable cover-letter source.

## Scope and evidence

The numerical study uses constructed prices and eligibility rules. No live checkout baskets, private transactions, or platform-specific observed prices were supplied or collected. The manuscript now distinguishes the computational benchmark from the proposed field validation and does not claim observed platform performance.

Related work now includes IEEE publications on free-shipping policy and marketplace pricing. The supplement scripts were rerun: the 240-case exhaustive validation passed, and the independent 1,200-case benchmark matched the oracle in all cases. The scripts and constructed inputs were not changed in this revision. The acknowledgment discloses the documented AI assistance.

## Build

Extract either LaTeX source archive and follow its `README.md` to compile. The included PDF was rebuilt from this source bundle.
