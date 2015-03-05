# Why are un-vectorized approaches slow?

[This question](http://www.noamross.net/blog/2014/4/16/vectorization-in-r--why.html#comment-1889118494) comes from a reader of [Noam Ross's blog](http://www.noamross.net/blog/). 

> a) in a loop, R has to do the 'figuring out stuff' each time, and 
> b) all elements of a vector must be the same type.

> Is it correct that b) means that R has to check each element of the vector when the vector is created? If so, I'm wondering why checking each element of the vector when it is created is faster than checking each element of it, one at a time, in the iterations of a loop?

The explanation here is **unboxing**. All values in R *are* vectors. Even values that look like scalars like "cats like milk" and 13 are vectors of length one. In a `for` loop, we usually have code like:

    n <- 10L
    x <- rnorm(n)
    y <- rnorm(n)
    z <- numeric(n)
    for (i in seq_along(x)) {
        z[i] <- x[i] + y[i]
    }

Unboxing refers to grabbing the *i*th element of `x` and `y`, which needs to create a new vector of length 1 for `x[i]` and `y[i]`, add these two together, and then place these into a `z[i]`. There's overheard in extracting these elements into these smaller vectors. Compare this to a language like C which has true scalars; in this case indexing operations directly grab the element at memory address (O(1), [FAF](http://www.urbandictionary.com/define.php?term=Fast+as+fuck)) and add them together. There's no overheard in needing to place them into a vector of length 1. Using a vectorized approach like `z <- x + y` avoids this through faster internal routines.

Also, the types of `x[i]` and `y[i]` need to be checked each iteration. Because users can do stupid stuff like:

    n <- 10L
    x <- rnorm(n)
    y <- rnorm(n)
    z <- numeric(n)
    for (i in seq_along(x)) {
        if (i > 5)
            x <- as.character(x)
        z[i] <- x[i] + y[i]
    }

Functions like `sum()` and `+` check types immediately *on whole vectors at once*, which allows internal code to avoid having to check type each iteration. 

Lastly, R is a dynamic language. The freedom comes at a cost; R can't always make assumptions about things. Here's a bizarre but effective example:

    n <- 10L
    x <- seq_len(n)
    y <- seq_len(n)
    z <- numeric(n)
    for (i in seq_along(x)) {
        if (i > 5)
            `[` <- function(x, i) .Primitive("[")(x, i-1L)
        z[i] <- x[i] + y[i]
    }

output:

    > z
     [1]  2  4  6  8 10 10 12 14 16 18

The language allows for us to redefine `[` after the 5th iteration. There's of course no good reason in the universe why we would need to do this, but the language allows for it and performs as it should. This is a good illustration of why loops can be slow; R *must* look up the `[` function definition *each* iteration. This is costly!! Internal code again can assume this won't happen.