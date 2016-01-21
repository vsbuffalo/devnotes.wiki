Things I've learned (often the hard way), from modeling probabilistic things on paper or in R/Python.

1. Beware of implicit conditioning in your theoretical work. 

2. If something doesn't match up in later results, remember there's a non-zero probability something in earlier results is fundamentally wrong and is the cause of present difficulties.

3. Beware of ways in which your numerical simulations make explicit use of theory. This is a problem. Anytime this is necessary for testing code (or maybe even expression the problem), maybe note this with some sort of grep-able string like `PROBD`. Theory could match up with simulation results superficially because of this dependence.

4. Beware of vectorization (R) or broadcasting (numpy/python) of variables. Recycling can hurt you, especially when coding up double summations. R's `Vectorize()` is handy. 

5. Don't forget to always go back and reason through the original (true) process each time something doesn't work.