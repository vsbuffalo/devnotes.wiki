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

`auto_ptr` is deprecated; use `unique_ptr` (no copying allowed, except through `std::move` from `utilities`) or `shared_ptr` (reference counted, so deconstruct when number of references is 0; copying allowed). Good (though slightly dated) write up at [Smart Pointers - What, Why, Which?](http://ootips.org/yonat/4dev/smart-pointers.html).

Smart pointers are a natural choice in containers with different classes, as mentioned in the discussion above. A container templated for a base class cannot store derived class objects (as containers store by value), so some sort of pointer would be needed to store objects of different class. Standard pointers would require a cleanup, e.g.:

    for (vector<SomeClass*>::iterator it = x.begin(), it != x.end(); ++it) {
        delete *it;
    }

This is a lot of work, and is not not exception safe, so smart pointers are preferred.

## Containers and Smart Pointers

Some neat subtle points about storing pointers in STL containers. 

First, as mentioned above, storing regular "dumb" pointers can be very harmful. They can create both **dangling pointers** or **memory leaks**. Consider:

    std::vector<SomeClass*> x;
    x.push_back(new SomeClass());
    x.pop_back(); // note: delete not called! This creates a memory leak!
    // or
    x.push_back(new SomeClass());
    delete x.back(); // without pop_back after, this creates a dangling pointer!

`auto_ptr`s are deprecated in C++11, so I won't discuss their limitations as a smart pointer for containers. See the [C++ FAQ](http://www.parashift.com/c++-faq-lite/container-of-smart-ptr.html) or [this StackOverflow Question](http://stackoverflow.com/questions/111478/why-is-it-wrong-to-use-stdauto-ptr-with-standard-containers#111511) for more information. A better solution is the `shared_ptr`:

    typedef shared_ptr<SomeClass> SomeClassPtr;
    std::vector<SomeClassPtr> x;

Note that as containers that handle dynamic memory allocation, there's a lot of copying of objects that could occur behind the scenes, as part of the container implementation. `shared_ptr` allows for this. There's a nice story about this issue in [Dr. Dobbs](http://www.drdobbs.com/collecting-shared-objects/184401839) too.

## Shared Pointers Calling Destructors 

Here's an interesting gotcha... `auto_ptr` (less of a concern, since they're deprecated; may apply for `unique_ptr`s) and `shared_ptr`s use `delete` in their destructors, *not* `delete[]`. Consequently, using these with dynamically allocated arrays will not work as expected:

    std::shared_ptr<std::string> stringy(new std::string[10]); 
    // leave scope, we have memory leak

This is discussed in Scott Meyer's great book *Effective C++* (item 13). Note that Boost has work arounds. Note that Meyers will warns against releasing resources manually with delete is bad: "This Item's guidance to use objects to manage resources suggests that if you're releasing resources manually (e.g. using `delete` other than in a resource-managing class), you're doing something wrong." He advocates the use of resource-managing classes to do this.