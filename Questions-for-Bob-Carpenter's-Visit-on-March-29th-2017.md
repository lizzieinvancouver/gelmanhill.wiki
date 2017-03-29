Questions for Bob: 3 big topics: priors, discrete parameters, divergent transitions

1. What is the preferred way of implementing priors for random effects? What about the (scaled) inverse Wishart (page 284 in Gelman Hill)?

They are now using LKJ distribution (which no one else is using, developed by Ben Goodrich) which works on correlation matrices, not covariances. 

No need to use inverse Wishart. 

See paper by Ben Goodrich which is mentioned on Andrew's blog (but was not published).... and Lizzie cannot find it quickly.

What are the 2-3 different ways to check the result of hyperpriors? asks Ian. Bob says they use LKJ all the time now, but you can control it to less or more correlation. You can try cross-validation or LOO to check your priors, or use your scientific inferences. But Bob doesn't know what general statistical thinking is, he thinks they are still stuck with non-informative priors. 

Never use diffuse gamma priors! They pull parameters way out. 

Side question: How many group units is too few? Three? Bob says yes, three is too few -- not for the math but the posterior does not add much information usually.

Side question: What is happening in lme4? You cannot do max likelihood. You have to marginalize out the low level parameters (e.g., regression coefficients, while high level would be population estimates) and get the maximum marginal likelihood (which is also called 'empirical Bayes'). So you fix the high level parameter with this maximum marginal likelihood, then maximize the likelihood with the low level parameters. 

2. Why are there no discrete parameters in Stan? How general is the strategy of marginalizing out these parameters in occupancy models (like Ian's model)? ... Hidden Markov Models. 

This is not a problem in Stan! "We crush these models. It just requires you to do some math first." BUGS and JAGS have problems because the discrete states get locked in. You need to marginalize out latent states in a model to do them in Stan. These marginalizations were done for many of these models in the 80s before we had better computers. 

Look up latent discrete parameters in Stan manual.

4. Why the change to =? When do I need to switch over all my code?

Not sure, maybe in a year when Stan 3 comes out.

5. Worry about divergent transitions ... say I have fake data that returns the correct parameter values but has just a few divergent transitions. Do I still need to worry a lot?

No! If you only have a few and your fake data REALLY is captured by the model you are probably okay (but don't tell Michael he said this).

6. How to decide on warm-up? Can it ever help with divergent transitions? If not, what does it help with?

Two things are being estimated: Step size and mass matrix (mass matrix is just like in physics), which helps it learn the scale of all the parameters. Has to find the typical step and has to wander around enough to find the covariance matrix. 

AdaptDelta -- Acceptance rate related to how close do you want to be to Hamiltonian?

7. Why doesn't the multicore option run on my R gui?

8. How to handle two linked models in one set of code? For example, Heather has temp change (a big model in and of itself) compared to synchrony change and wants to compare the two.

Notes: Stan works better with unit-scaled parameters. 

