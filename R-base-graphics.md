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

*It's hard to see the margin on the white background, but it's there.*

## Axis Labels

```R
par(mfrow=c(2, 2), oma=c(1, 1, 1, 1), mar=c(3, 3, 0, 0))
for (i in 1:4) {
  plot.new()
  axis(1)
  axis(2)
}
```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-05.png)

## Axis Labels

`line` is which margin line (e.g. `mar`) to plot `mtext` label on:

```R
plot.new()
axis(1)
axis(2)

# line 0
mtext("y-axis", side=2, col='darkgreen', line=0)
mtext("x-axis", side=1, col='darkgreen', line=0)

# line 1
mtext("y-axis", side=2, col='darkblue', line=1)
mtext("x-axis", side=1, col='darkblue', line=1)

# line 2
mtext("y-axis", side=2, col='purple', line=2)
mtext("x-axis", side=1, col='purple', line=2)

# line 3
mtext("y-axis", side=2, col='orange', line=3)
mtext("x-axis", side=1, col='orange', line=3)

# line 4
mtext("y-axis", side=2, col='red', line=-1)
mtext("x-axis", side=1, col='red', line=-1)

```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-06.png)


```R
par(mfrow=c(2, 2), oma=c(1, 1, 1, 1), mar=c(3, 3, 0, 0))
for (i in 1:4) {
  plot.new()
  axis(1)
  mtext(sprintf("plot %d y-axis", i), side=1, line=2)
  axis(2)
  mtext(sprintf("plot %d y-axis", i), side=2, line=2)
}
```

## Subfigure Labels

Many journals require subfigure labels like A, B, etc. Here's how I do it:

```R
plot(rnorm(100), rnorm(100), bty='n')
mtext("A",  # the subfigure label
      font=2,  # make the label bold
      side=2,  # above the y-axis (side 2)
      las=1,  # rotate text to be upright
      at=par("yaxp")[2]*1.10,   # place the text 10% higher than the last tick
      line=-1.8,  # inset the label
      cex=1.4,  # make the font size larger
      col='gray30')  # black is too harsh visually.
```

![](https://raw.githubusercontent.com/vsbuffalo/devnotes/master/images/base-07.png)

## EPS output and Plot Development

When drafting plots, I use capital variables to adjust size and other parameters. Finalized plots usually get wrapped in functions.

For example, `CEX <- 1` is good for looking at plots in quartz, but for postscript you usually need to make everything much larger. This can be done by setting everything to `CEX <- 6`. All of your plot functions should use arguments like `cex=CEX`. I find this easier than using `par()`, since if I do wrap the plot code in a function, it's easier to change `CEX` to an argument. 

```R
setEPS()
HEIGHT <- 24
CEX <- 2
LWD <- 2*CEX
RATIO <- phi^2
postscript(graphdir("fig-name"), width=RATIO*HEIGHT, height=HEIGHT)
# plot code
dev.off()
```

If there's a cleaner way, let me know.




