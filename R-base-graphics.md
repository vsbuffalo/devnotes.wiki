Maybe this makes me an R hipster, but I've recently rediscovered [the joy of base graphics](https://news.ycombinator.com/item?id=11083194). I still use the awesome ggplot2 for EDA, but for handcrafted, artisanal production quality graphics, it's hard to beat the expressive power of base graphics. However, it is tedious and slow to create and tinker with plots. Even worse, plots that look terrific in the quartz graphics device often are two small and not proportioned correctly in different graphics devices.

Most of my base graphics (and lattice) knowledge was lost in the great ggplot years of 2010-2016. As I recollect base tricks, I'm jotting them down here.

## Original `par`

All adjustable `par()` settings should be stored before tinkering with `par()`:

```R
opar <- par(no.readonly=TRUE)
# ... your plot here ...
par(opar)
```

## Setting up `mfrow`, `mar`, and `oma`

`mfrow`: use when you need to divide a plot into equally-sized columns and rows:

```R
par(mfrow=c(nrows, ncols))
```

```R
par(mfrow=c(2, 2))
# plot 1
plot.new()
box()
# plot 2
plot.new()
box()
# plot 3
plot.new()
box()
# plot 4
plot.new()
box()
```


![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-01.png)

The margins look off. We can kill all margins:

```R
par(mfrow=c(2, 2), mar=c(0, 0, 0, 0))
for (i in 1:4) {
  plot.new()
  box()
}
```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-02.png)


Each margin specified in `mar` is **per plot**. For y- and x- labels, we need more space:

```R
par(mfrow=c(2, 2), mar=c(2, 2, 0, 0))
for (i in 1:4) {
  plot.new()
  box()
}
```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-03.png)


Or if we care about the margins of the *entire* plot:


```R
par(mfrow=c(2, 2), oma=c(1, 1, 1, 1), mar=c(0, 0, 0, 0))
for (i in 1:4) {
  plot.new()
  box()
}
```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-04.png)

**It's hard to see the margin on the white background, but it's there.**

