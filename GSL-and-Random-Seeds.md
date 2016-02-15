The GSL has a terrific interface for generating psuedo-random numbers (and it's [faster](https://github.com/molpopgen/devnotes/wiki/Random-number-generation-benchmarks) than C++'s `random` library). 

## Approaches

 - [not global `gsl_rng`](https://www.gnu.org/software/gsl/manual/html_node/Random-Number-Generator-Examples.html#Random-Number-Generator-Examples)

 - [global `gsl_rng`](http://www.gnu.org/software/gsl/manual/html_node/Random-number-environment-variables.html)


## Seeding

    export GSL_RNG_SEED=$(head -1 /dev/urandom | od -N 10 | awk '{print $2}') && your_program