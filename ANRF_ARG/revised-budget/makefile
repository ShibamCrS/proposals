# Build the revised budget: make / make clean
DOCS = revised-budget budget-check

all: $(DOCS:=.pdf)

%.pdf: %.tex
	latexmk -pdf -file-line-error -interaction=nonstopmode -halt-on-error $<

clean:
	latexmk -c $(DOCS:=.tex)

clean-purge:
	latexmk -C $(DOCS:=.tex)

.PHONY: all clean clean-purge
