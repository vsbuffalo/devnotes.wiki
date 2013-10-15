
## Finding a Program's name in $PATH

Choose the available version of a program in `$PATH`:

    GZCAT := $(shell { type gzcat || zcat; } 2>/dev/null)

