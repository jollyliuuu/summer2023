bin/test : include/bitmap.h include/Mandelbrot.h include/Window.h src/bitmap.cpp src/mandelbrot.cpp 
	g++ -o test src/bitmap.cpp src/mandelbrot.cpp -Iinclude
	mv test bin

report : doc/homework4.tex doc/quote.bib
	xelatex doc/homework4.tex
	bibtex homework4.aux
	xelatex doc/homework4.tex
	xelatex doc/homework4.tex
	rm homework4.aux homework4.log homework4.bbl homework4.blg homework4.out

clean :
	rm bin/test

