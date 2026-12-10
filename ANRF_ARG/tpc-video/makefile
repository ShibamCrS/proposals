.PHONY: tpc-deck.pdf all clean clean-purge

all: tpc-deck.pdf

tpc-deck.pdf: tpc-deck.tex logos/iith-emblem.png logos/iitbh.png
	latexmk -pdf -file-line-error -interaction=nonstopmode -halt-on-error tpc-deck.tex

clean:
	latexmk -c
	$(RM) -f tpc-deck.aux
	$(RM) -f tpc-deck.log
	$(RM) -f tpc-deck.nav
	$(RM) -f tpc-deck.out
	$(RM) -f tpc-deck.snm
	$(RM) -f tpc-deck.toc
	$(RM) -f tpc-deck.fls
	$(RM) -f tpc-deck.fdb_latexmk
	$(RM) -f build.log

clean-purge: clean
	latexmk -C
