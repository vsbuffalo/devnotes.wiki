I had a matrix of maize chromosome 1 genotypes, encoded as 0, 1, 2 (e.g. the number of alternate alleles). I needed genotype counts per row, which at first glance is quite easy to solve: just use `apply` and `table`:

     counts <- apply(chr1g, 1, table)

What's the problem with this approach? First, technical: if a row only has genotypes 0 and 2, we don't get counts for 1, which makes merging into a matrix later on a total nightmare (evident because `apply` is smart enough to return a list). Second, it ignores `NA`, which is not good. We can fix this with `exclude=NULL`:

    counts <- apply(chr1g, 1, function(x) table(x, exclude=NULL))

This doesn't solve our first problem, and it's a bit slower. `apply(chr1g, 1, table)` took:

      user  system elapsed
    84.638   3.110  87.865

Where as `apply(chr1g, 1, function(x) table(x, exclude=NULL))` takes:

       user  system elapsed
    108.718   5.708 114.609

(and no, passing `exclude=NULL` to directly to `apply` doesn't make it faster). The way around the first technical issue is to use factors. `as.factor` removes dimensions, so we're out of luck converting the whole matrix at once (plus, this would require a copy in memory and these objects are moderately large). So, we could so something like:

    count <- apply(chr1g, 1, function(x) table(factor(x, levels=c(0, 1, 2, NA)), exclude=NULL))})

But think about this — this has to encode each row as a factor first, which is quite time consuming, *then* still count everything. Indeed, this takes *a long* time: