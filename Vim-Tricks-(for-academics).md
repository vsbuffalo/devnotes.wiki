## LaTeX

There are two options: [LaTeX-Box](https://github.com/LaTeX-Box-Team/LaTeX-Box) and [vimtex](https://github.com/lervag/vimtex). I went with vimtex because it's newer. There's nice features like scanning of `*.bib` files and then autocompleting BibTeX citation keys:

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/citep.png)

Vimtex likes folding -- you can open folds with `zo` and close them with `zc`. You can also move efficiently between sections with `]]` (forward) and `[[`.

**Quickly changing environments**: `cse` for *c*hange *s*urronding *e*nvironment.

**Commands** are run through the *local leader*, which is by default `\`. For example, `\lt` opens the table of contents.