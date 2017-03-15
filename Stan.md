# Pro tips

## Where to include the priors? 
1) In the model block. Good practice to specify the parameters of the priors via the data list, so the model itself doesn't have to be re-compiled just to change the priors.
http://stats.stackexchange.com/questions/92915/where-do-i-declare-prior-parameters-in-stan

## What are the default priors? (pg 123, Stan Manual 2.14.0)
The default in Stan is to provide uniform (or “flat”) priors on parameters over their legal values as determined by their declared constraints. A parameter declared with- out constraints is thus given a uniform prior on (−∞, ∞) by default, whereas a scale parameter declared with a lower bound of zero gets an improper uniform prior on (0, ∞). Both of these priors are improper in the sense that there is no way formulate a density function for them that integrates to 1 over its support.

# Suggestions from Ailene's email on 26 March 2015:

## I suggest the following links for getting going on stan:
1) [Quick Start](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started) : i have or plan to read/skim the quick start guide, manual, and vignette. there are also example models and source code posted there that should be useful!

2) [Gelman & Hill code](https://github.com/stan-dev/example-models) I already sent this out, but the has code for all of gelman and hill, so it is really useful!


## Dan also sent the following helpful links, if you’re looking for more:

[R bloggers link on STAN and World Cup](http://www.r-bloggers.com/stan-goes-to-the-world-cup/)

[45 minute lecture on Youtube](https://www.youtube.com/watch?v=xWQpEAyI5s8)