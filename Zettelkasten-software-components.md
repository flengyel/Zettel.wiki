There are many ways to implement a digital Zettelkasten. I happen to be using a Windows 10 system (it might as well be Windows XP), which has constrained my software choices. As of March 27, 2022 the software components of my digital Zettelkasten are the following.

* [Zettlr](https://zettlr.com) 2.2.4 + additional configuration
* [Pandoc](https://pandoc.org/) 2.16.1 (bundled with Zettlr)
* [MiKTeX](https://miktex.org/) 22.1
* [Zotero](https://www.zotero.org/) 5.0.96.3
* [BetterBibTeX](https://retorque.re/zotero-better-bibtex/) 6.2.2

## Additional software components

* [Zettel Notes](https://znotes.thedoc.eu.org/) My favorite mobile Zettelkast app. For Android (but better than anything available for iOS).
* [Stylus Labs Write](http://www.styluslabs.com/) For handwritten notes on a tablet (wacom cintiq or iPad) with a stylus.
* A Cornell Notes Template SVG file for use with Stylus Labs Write, available at https://github.com/flengyel/CornellNotesTemplate
* [SageMath](https://SageMath.org) 9.5, compiled from source + Jupyter notebooks
* [Scrivener 3.0](https://www.literatureandlatte.com/introducing-scrivener-3-for-windows) 
* [WinEDT 10](https://winedt.com)  A LaTeX editor.
* A calendar and a text file: [Prof Jeff Huang's scalable productivity system](https://jeffhuang.com/productivity_text_file/)

## Zettlr configuration files
The software components don't configure themselves--some work is needed. 

My Zettlr modifications are more or less settled. For exporting to LaTeX or to pdflatex, I modified Zettlr's default export files. These can be modified in Zettlr through File --> Preferences --> Asset Manager.

[[export.latex.yaml]] Also see https://github.com/flengyel/Zettel/blob/main/export.latex.yaml

[[export.pdf.yaml]] Also see https://github.com/flengyel/Zettel/blob/main/export.pdf.yaml

These modifications required modification of the Pandoc template.tex file. Here's mine: [template.tex](https://github.com/flengyel/Zettel/blob/main/template.tex). This template was adapted from https://github.com/jgm/pandoc/blob/master/data/templates/default.latex. Now of course my template is behind Pandoc's latest default LaTeX template and probably should be updated.

And here's the LaTeX style file of every LaTeX color I could locate: [LatexColors.incl.sty](https://github.com/flengyel/Zettel/blob/main/LatexColors.incl.sty). This style file was borrowed from https://github.com/Inventium/latexcolor.com, which I was led to from http://latexcolor.com/. The site http://latexcolor.com lists the LaTeX color swatches in alphabetical order. 