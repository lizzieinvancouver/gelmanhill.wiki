Questions for Bob: 3 big topics: priors, discrete parameters, divergent transitions

1. What is the preferred way of implementing priors for random effects? What about the (scaled) inverse Wishart (page 284 in Gelman Hill)?

They are now using LKJ distribution (which no one else is using, developed by Ben Goodrich) which works on correlation matrices, not covariances. 

No need to use inverse Wishart. 

See paper by Ben Goodrich which is mentioned on Andrew's blog (but was not published). 

2. Why are there no discrete parameters in Stan? How general is the strategy of marginalizing out these parameters in occupancy models (like Ian's model)?

4. Why the change to =? When do I need to switch over all my code?

5. Worry about divergent transitions ... say I have fake data that returns the correct parameter values but has just a few divergent transitions. Do I still need to worry a lot?

6. How to decide on warm-up? Can it ever help with divergent transitions? If not, what does it help with?

7. Why doesn't the multicore option run on my R gui?

8. How to handle two linked models in one set of code? For example, Heather has temp change (a big model in and of itself) compared to synchrony change and wants to compare the two.



