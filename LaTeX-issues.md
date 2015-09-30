## Biber

Sometimes you need:

    $ rm -rf `biber --cache`

see [this post](http://tex.stackexchange.com/questions/140814/biblatex-biber-fails-with-a-strange-error-about-missing-recode-data-xml-file)

## Tufte-LaTeX Issues

Add the following to fix the bug `\MakeTextLowercase has an extra }.`:

    \RequirePackage{fontspec}
    \renewcommand\allcapsspacing[1]{{\addfontfeature{LetterSpace=15}#1}}
    \renewcommand\smallcapsspacing[1]{{\addfontfeature{LetterSpace=10}#1}}

Here's an [issue report](https://groups.google.com/forum/#!msg/tufte-latex-commits/JcgGP-1R138/-Srf_tzAKHkJ).

