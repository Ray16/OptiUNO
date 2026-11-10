MAIN = OptiUNO-slides
LATEX = pdflatex
FLAGS = -interaction=nonstopmode -shell-escape

AUX_EXTS = aux log nav out snm toc vrb

.PHONY: all clean

all: $(MAIN).pdf

$(MAIN).pdf: $(MAIN).tex include/header.tex include/headerLocal.tex ingredients_color_code.tex
	$(LATEX) $(FLAGS) $(MAIN)
	$(LATEX) $(FLAGS) $(MAIN)

clean:
	rm -f $(addprefix $(MAIN)., $(AUX_EXTS))
