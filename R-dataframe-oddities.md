*This was my response to a question on the Davis R User's Group mailing list about why dataframes can contain lists as columns:*

Dataframes are just R lists with class "data.frame", so there's
no restriction* what these lists can contain (for better or
worse).

This can lead to weird ragged arrays in dataframes — I recall
seeing the example below somewhere. Normally as.data.frame() or
data.frame() try to separate out the columns into dataframe
columns but I() protects this (see the help page):

    > d <- data.frame(x=1:4, y=I(list(1, 1:2, 1:3, 1:4)))
    > d
    x          y
    1 1          1
    2 2       1, 2
    3 3    1, 2, 3
    4 4 1, 2, 3, 4
    > d$y
    [[1]]
    [1] 1

    [[2]]
    [1] 1 2

    [[3]]
    [1] 1 2 3

    [[4]]
    [1] 1 2 3 4

Or oddly, matrices too:

    > d <- data.frame(x=1:5, y=I(matrix(rnorm(10), ncol=2)))
    > d
    x          y.1          y.2
    1 1 -0.94178.... 0.350709....
    2 2 1.849225.... -0.32549....
    3 3 -1.22864.... 0.215633....
    4 4 -0.14632.... -1.15937....
    5 5 -0.37591.... 1.126598....
    > colnames(d) # *only two columns!*
    [1] "x" "y"
    > d$y[,1]
    [1] -0.9417866  1.8492254 -1.2286453 -0.1463300 -0.3759147

R even lets you put a list containing a function in a dataframe,
but their print methods aren't working:

    > d <- data.frame(x=1, y=I(list(function(x) pi*x)))
    > d
    Error in paste(x, collapse = ", ") :
    cannot coerce type 'closure' to vector of type 'character'

But by some miracle, it works:

    > d$y[[1]](2)
    [1] 6.283185

Ok, enough oddities... here's what I would recommend:

    > d <- do.call(rbind, wslocs)
    > d
    lon      lat
    1 -121.9018 38.76460
    2 -120.7120 37.20098
    3 -122.7633 38.08340
    4 -118.8597 36.13417
    5 -117.1611 32.71573
    6 -122.5770 41.77433
    7 -115.4734 33.01137
    > class(d)
    [1] "data.frame"

Then you can tack on other columns (e.g. the county names). I do
this crufty stuff in local() to keep things clean.

I love do.call() with rbind() and lapply(). It's a go-to idiom
every R user should master (Hadley and others call it the
split-apply-combine pattern — there's also a section on it in my
book's R chapter). do.call() handles lists intelligently.