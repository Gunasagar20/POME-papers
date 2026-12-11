# Build the T-ASE review manuscript

Compile Manuscript.tex with pdfLaTeX and BibTeX from this directory on a standard TeX Live or MiKTeX installation.

    pdflatex -halt-on-error Manuscript.tex
    bibtex Manuscript
    pdflatex -halt-on-error Manuscript.tex
    pdflatex -halt-on-error Manuscript.tex

The output is Manuscript.pdf. The reviewed distribution names this file Manuscript_TASE.pdf. On Overleaf, import the source ZIP as a project, select Manuscript.tex as the main document, and select pdfLaTeX.

The bibliography database and compiled bibliography are included. IEEEtran.cls and IEEEtran.bst retain their original licensing notices. The manuscript reads Note_to_Practitioners.tex and five vector figures from the figures directory. The research code and data are distributed in a separate supplementary archive.
