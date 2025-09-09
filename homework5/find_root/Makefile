bin/test : src/roots.c src/demo_fn.c include/demo_fn.h
	gcc -o test ./src/roots.c -Iinclude  -L./lib -lgsl -lgslcblas
	mv test bin

report : doc/report.tex
	xelatex doc/report.tex
	rm report.aux report.log

clean :
	rm bin/test
