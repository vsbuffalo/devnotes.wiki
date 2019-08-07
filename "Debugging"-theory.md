One of the most interesting skills I've tried to learn from my advisor Graham Coop (who's quite a master at this) is debugging theory: how do you proceed when theory doesn't match computer simulations, and both either could be wrong?

Below are some general notes.

1. Are you implementing the right case? 

2. Try a simpler case.

3. Are you conditioning on something you're unaware of? This is a big one...

4. How is missing data handled? Could this be causing bias? This is a special case of 3.

5. How does it work when you (a) vary other parameters (like population size), or (b) break the relationship between parameters. This second point also comes from something I picked up from Chuck Langley; for example, if you burn in some simulations to hit some recombination-drift-mutation equilibrium, your level of LD depends on N. But your later dynamics may also depend on N in a different way. You need to decouple the two to really test how your theory depends on N.

6. Could it be numerical computing / floating point issues? For example, once I had code that calculated a conditional variance. Mathematica simplified this to a closed-form expression without sums, and I plugged the expression into code. After much debugging, the problem was a floating point underflow issue; the expression with the summations was way different and correct.

7. Step way back — often you're missing an obvious solution because you're in the weeds with the details.

8. Incrementally remove sources of randomness. For example, if simulations get a random vector of allele frequencies from an SFS, set them all to 0.4 (not 0.5, as then a factor of two issue can emerge!!). Then compare this to theory. As you remove sources of randomness, the behavior should be better matched by the deterministic predictions. 

9. If stuff's "fiddly" take a break and work on something else. Come back to it later.