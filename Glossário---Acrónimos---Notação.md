
# Glossário

O [wikibooks sobre LaTeX explica como construir uma lista de termos no documento](https://en.wikibooks.org/wiki/LaTeX/Glossary).
Outro link com uma explicação detalhada de como usar o pacote glossaries é [esta entrada do texblog](http://texblog.org/2014/01/15/glossary-and-list-of-acronyms-with-latex/).

O pacote glossaries facilita a criação de listas e automatiza a formatação.
Para informação detalhada, ler a [Documentação do pacote glossaries](https://www.ctan.org/pkg/glossaries).

## Acrónimos

Os acrónimos são declarados na [lista de acrónimos](https://github.com/FilipeMar/ThesisIST/blob/master/0.Inicio/7.Acronyms-List.tex).

*Exemplo:*

Declara-se
```LaTeX
\newacronym{hello}{hw}{hello world}
```
No texto, usa-se `\gls{hello}`.

Pode-se também usar o ambiente de matemática.
Por exemplo, declara-se
```LaTeX
\newacronym{cophp}{$COP_{HP}$}{Heat Pump Coefficient of Performance}
``` 
No texto, usa-se `\gls{cophp}`.

## Notação

A notação usada é declarada na [lista de símbolos de notação](https://github.com/FilipeMar/ThesisIST/blob/master/0.Inicio/8.Notation-List.tex).

A notação prevê a possibilidade de 3 secções: Letras Latinas (latinletters), Letras Gregas, Índices, Taxas (Rates), Razões / Grandezas Adimensionais (Ratios), no código como (versão portuguesa comentada):

```LaTeX
\newglossaryentry{latinletters}{name={Latin Letters},description={},sort=a} 
\newglossaryentry{greekletters}{name={Greek Letters},description={},sort=b} 
\newglossaryentry{subscripts}{name={Subscripts},description={},sort=c} 
\newglossaryentry{rates}{name={Rates},description={},sort=d} 
\newglossaryentry{ratios}{name={Ratios},description={},sort=e}
```

As secções aparecem apenas quando os respectivos termos são adicionados no texto.

O título da secção é alterado no `name=título`.
Novas secções podem ser adicionadas, de acordo com a linha de código abaixo, e atribuindo uma nova letra ao `sort`, neste caso seria, por exemplo, `sort=f`:

```LaTeX
\newglossaryentry{títuloderef}{name={título},description={},sort=<letra de ref e ordenação>}
```


As entradas de notação são declaradas como

```LaTeX
\newglossaryentry{nomederef}{
sort=<letra de ref secção><letra para ordenação, ex: 1ª letra da palavra>, 
name={símbolo ou \ensuremath{símbolo em ambiente matemático}}, 
description={descrição}, 
parent=títuloderef da secção}
```

*Exemplo:*
Declara-se
```LaTeX
\newglossaryentry{A}{sort=aA, 
name={\ensuremath{A}}, 
description={Cross-sectional area [\si{\meter\squared}]}, 
parent=latinletters}
```
No texto, usa-se `\gls{A}`.

## Construção dos glossários

Para a listagem dos glossários, o documento tem de ser compilado da seguinte forma.
Na linha de comandos:

1. `pdflatex tese`    (nota que o uso do comando `latex` retorna erro devido ao uso de imagens em pdf)

2. `makeglossaries tese`

3. `pdflatex tese`   (repetir enquanto necessário)

Para grandes listas de acrónimos e notação, com muitas entradas no texto, esta sequência de comandos pode ter de ser repetida várias vezes até se conseguir obter a listagem completa ordenada. 

Usar o **_makeindex_** na ordenação da lista:
* Glossário: `makeindex -s filename.ist -t filename.glg -o filename.gls filename.glo`
* Lista de Acrónimos: `makeindex -s filename.ist -t filename.alg -o filename.acr filename.acn`

Usar o **_xindy_** na ordenação da lista:
```
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.glg
     -o tese.gls tese.glo
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.alg
     -o tese.acr tese.acn
xindy  -L portuguese -C utf8 -I xindy -M tese -t tese.nlg
     -o tese.not tese.ntn
```
