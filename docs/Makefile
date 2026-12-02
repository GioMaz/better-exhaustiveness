PANDOC=pandoc
LATEXMK=latexmk
BUILD=build

MD_DOCS=PROPOSAL.md
TEX_DOCS=report.tex slides.tex

REPORTS=$(MD_DOCS:.md=.pdf) $(TEX_DOCS:.tex=.pdf)

.PHONY: all clean

all: $(REPORTS)

$(MD_DOCS:.md=.pdf): %.pdf: %.md
	$(PANDOC) --citeproc $< -o $@

# latexmk runs pdflatex and biber as many times as needed; auxiliary files
# are kept in $(BUILD) so the docs directory stays clean.
$(TEX_DOCS:.tex=.pdf): %.pdf: %.tex references.bib
	$(LATEXMK) -pdf -interaction=nonstopmode -halt-on-error -outdir=$(BUILD) $<
	cp $(BUILD)/$@ $@

clean:
	rm -f $(REPORTS)
	rm -rf $(BUILD)
