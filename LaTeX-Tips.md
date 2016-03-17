## VimTeX Tips

 - `tse` toggle starred environment.

 - `tsd` toggle `(` and `\left`.

## Frustrations

Below is a catalog of frustrations I've encountered with LaTeX. I hope this helps poor souls navigate the utter disaster that is LaTeX. Good-looking technical documentation shouldn't rely on software this shitty—especially in the 21st Century. LaTeX is to GCC as _______ is to clang—we desperately need to find that blank.

### Go Nuclear

Nuke everything; this helps sometimes. Throw it in a makefile.

    $ rm -f *.aux *.bbl *.blg *.bcf   # fuck you LaTeX and your shitty cache bullshit

### Biber

Sometimes you need:

    $ rm -rf `biber --cache`   # biber: as shitty as the Canadian singer.

see [this post](http://tex.stackexchange.com/questions/140814/biblatex-biber-fails-with-a-strange-error-about-missing-recode-data-xml-file)

### Tufte-LaTeX Issues

Add the following to fix the bug `\MakeTextLowercase has an extra }.`:

    \RequirePackage{fontspec}
    \renewcommand\allcapsspacing[1]{{\addfontfeature{LetterSpace=15}#1}}
    \renewcommand\smallcapsspacing[1]{{\addfontfeature{LetterSpace=10}#1}}

Here's an [issue report](https://groups.google.com/forum/#!msg/tufte-latex-commits/JcgGP-1R138/-Srf_tzAKHkJ).

## todonotes

For some reason, `todonotes` broke everything. Purging the cache didn't do anything. It was only until I removed the `RequirePackage` statement and the `\todo{}` statements. I think this was caused by a `\cite` statement in the `\todo`.


Summary: LaTeX is trash software that we shouldn't have to put up with, but by some great misfortunate events, it's the best way to create technical documents.
