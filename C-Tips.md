## Resources

## Modern C

- [How to C in 2016](https://matt.sh/howto-c)
- Ben Klemens's [21st Century C](http://www.amazon.com/gp/product/1491903899/ref=pd_lpo_sbs_dp_ss_1?pf_rd_p=1944687682&pf_rd_s=lpo-top-stripe-1&pf_rd_t=201&pf_rd_i=1449327141&pf_rd_m=ATVPDKIKX0DER&pf_rd_r=0D12ZT884WQYS6DNVZ0V) is good, though opinated. His book [Modelling with Data](http://modelingwithdata.org/about_the_book.html) is also terrific—using C, the GSL, and his [Apophenia](http://apophenia.info/) library to model data in C. 

## -Wconversion

Include `-Wconversion` in compiler flags to warn on implicit conversions. I was bitten by this (1.5 days wasted) having a bit of code that passed a double genetic map length (1.96) to a function:

```C
recomb_t *recombine(segments_t *segments, int genlen, gsl_rng *rng);
```

rather than: 

```C
recomb_t *recombine(segments_t *segments, double genlen, gsl_rng *rng);
```

## Unused Parameters

Compilers warn on unused function parameters, e.g. if your program doesn't use `int argc, char *argv[]`. Define the `UNUSED()` macro as below:

```C
#define UNUSED(x) (void)(x)
```

and place it in your code like:

```C
int main(int argc, char *argv[]) {
  UNUSED(argc); UNUSED(argv);
 return 0;
}
```

