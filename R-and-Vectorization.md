# Why are un-vectorized approaches slow?

[This question](http://www.noamross.net/blog/2014/4/16/vectorization-in-r--why.html#comment-1889118494) comes from a reader of [Noam Ross's blog](http://www.noamross.net/blog/). 

> a) in a loop, R has to do the 'figuring out stuff' each time, and 
> b) all elements of a vector must be the same type.

> Is it correct that b) means that R has to check each element of the vector when the vector is created? If so, I'm wondering why checking each element of the vector when it is created is faster than checking each element of it, one at a time, in the iterations of a loop?