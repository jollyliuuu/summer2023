bin/test : include/bitmap.h include/Julia.h include/Window.h src/bitmap.cpp src/Julia.cpp 
	g++ -std=c++11 -o test src/bitmap.cpp src/Julia.cpp -Iinclude
	mv test bin

report : doc/report.tex doc/quote.bib
	xelatex doc/report.tex
	bibtex report.aux
	xelatex doc/report.tex
	xelatex doc/report.tex
	rm report.aux report.log report.bbl report.blg report.out

slide : doc/slide.tex
	xelatex doc/slide.tex
	rm slide.aux slide.log slide.nav slide.out slide.snm slide.toc
clean :
	rm bin/test

