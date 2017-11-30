
# Glossaries

The [LaTeX wikibook teaches how to build a list of terms in a document](https://en.wikibooks.org/wiki/LaTeX/Glossary).

The glossaries package makes it easy to create lists of terms and deal with its format.
Detailed information can be found in the [glossaries documentation](https://www.ctan.org/pkg/glossaries).

## Acronyms

The acronyms are declared in the [acronyms list](https://github.com/FilipeMar/ThesisIST/blob/master/0.Inicio/7.Acronyms-List.tex).

*Example:*

You declare `\newacronym{hello}{hw}{hello world}`. In the text, you use \gls{hello}.

You can also use the math environment.
For instance, you can declare `\newacronym{cophp}{$COP_{HP}$}{Heat Pump Coefficient of Performance}`. In the text, you use \gls{cophp}.

## Building glossaries

To correctly list the glossaries, the document must be compiled as follows.
In the command line:

1. `pdflatex tese`   (note that using `latex` results in an error due to the use of pdf images)

2. `makeglossaries tese`

3. `pdflatex tese` (repeat as needed)

