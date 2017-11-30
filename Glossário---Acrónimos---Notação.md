
# Glossário

O [wikibooks sobre LaTeX explica como construir uma lista de termos no documento](https://en.wikibooks.org/wiki/LaTeX/Glossary).

O pacote glossaries facilita a criação de listas e automatiza a formatação.
Para informação detalhada, ler a [Documentação do pacote glossaries](https://www.ctan.org/pkg/glossaries).

## Acrónimos

Os acrónimos são declarados na [lista de acrónimos](https://github.com/FilipeMar/ThesisIST/blob/master/0.Inicio/7.Acronyms-List.tex).

*Exemplo:*

Declara-se `\newacronym{hello}{hw}{hello world}`. No texto, usa-se \gls{hello}.

Pode-se também usar o ambiente de matemática.
Por exemplo, declara-se `\newacronym{cophp}{$COP_{HP}$}{Heat Pump Coefficient of Performance}`. No texto, usa-se \gls{cophp}.

## Construção dos glossários

Para a listagem dos glossários, o documento tem de ser compilado da seguinte forma.
Na linha de comandos:

1. `latex tese`

2. `makeglossaries tese`

3. `latex tese`
