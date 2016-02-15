Maybe this makes me an R hipster, but I've recently rediscovered [the joy of base graphics](https://news.ycombinator.com/item?id=11083194). I still use the awesome ggplot2 for EDA, but for handcrafted, artisanal production quality graphics, it's hard to beat the expressive power of base graphics. However, it is tedious and slow to create and tinker with plots. Even worse, plots that look terrific in the quartz graphics device often are two small and not proportioned correctly in different graphics devices.

Most of my base graphics (and lattice) knowledge was lost in the great ggplot years of 2010-2016. As I recollect base tricks, I'm jotting them down here.

## Original `par`

All adjustable `par()` settings should be stored before tinkering with `par()`:

```R
opar <- par(no.readonly=TRUE)
# ... your plot here.
par(opar)
```