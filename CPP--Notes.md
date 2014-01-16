## Notes on Pre-Allocation of STL Vectors

From http://lemire.me/blog/archives/2012/06/20/do-not-waste-time-with-stl-vectors/ One STL option is:

    vector<double> array(N) // pre-allocate
    // push back code goes here

Classic C style in C++:

    double *array = new double[N];

STL vectors with `reserve`:

    vector<double> array;
    array.reserve(N)

`push_back` with out preallocation is slowest. Classic C is fastest, then followed by pre-allocation. Note Pre-allocation uses extra cycles on memory initialization to zero.

## Reading Lines from C++

By default, `cin` is synced with stdio, slows things down. Use this:

     cin.sync_with_stdio(false)

There's more info on this [Stackoverflow question](http://stackoverflow.com/questions/9371238/why-is-reading-lines-from-stdin-much-slower-in-c-than-python).

## Smart Pointers

`auto_ptr` is deprecated; use `unique_ptr` (no copying allowed) or `shared_ptr` (reference counted, so deconstruct when number of references is 0; copying allows with `std::move` from `utilities`). Good (though slightly dated) write up at [Smart Pointers - What, Why, Which?](http://ootips.org/yonat/4dev/smart-pointers.html).

