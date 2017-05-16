How do I quickly translate this into how long my model will run for?

> Gradient evaluation took 6e-06 seconds

> 1000 transitions using 10 leapfrog steps per transition would take 0.06 seconds.

> Adjust your expectations accordingly!

Are there general classes of models that generally are easy to run and those that may be notoriously problematic in Stan or other samplers (cf 'When targeting distributions with more than O(10) dimensions and nontrivial cor- relations, simple Metropolis-Hastings implementations and most Gibbs samplers become fragile and quickly lose the ability to provide accurate estimators.')?

What is so special about NUTS? Relatedly, should the ADMB people give up on ADMB?

What happens in warmup?

What exactly is discrete data, why can't Stan handle it and what is tree space?