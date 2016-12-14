### Questions from 14 December 2016
1. We (Caitlin, Dan, and Cat) have some general questions about interactions. We were going over Question 9.11. When we included an interaction between pretest scores and encouragement, pretest scores were no longer significant. Prior to including the interaction, however, they were significant. Why is this? Which should we use? The R-squared values were within 0.01 of each other. 
2. Question 10.2: We had general questions about reparameterization (pg.215) and how to use z for continuous rather than discrete data. 

###Questions about Stan

1. How do you decide what goes in transformed parameter block versus model block? For example, see 17.1_radon_vary_inter_slope_finite.stan where the 1:N is in transformed parameters but I would have put it in the model block.

2. Why are integers only allowed in arrays?

###Questions for Andrew
How to do average predictive comparisons in a multi-level model? We calculate the comparison for each part of the group (e.g., each village or each county) then how to aggregate, by amount of partial pooling, take the mean across all villages?

Andrew says (16 Sep 2015): Any partial pooling in the model already comes into the model you will be working with (in the parameter estimates of your betas and alphas etc.) so you can just take the mean of all the villages (or average however you want).

Chapters 17 & 18 (4/16/2015)

1. How do we/should we interpret "lp" in the output from stand?

2. Tips for how to model/where to start with NAs in datasets?

3. Page 393: can we think of the random effects terms in g/lmer models as "priors" in the same way they are described here? Or is there something different about the way "random effects" are estimated in Stan vs lmer that makes them different?

4. "Multilevel inference if the hyperparameters were known"- I'm not exactly sure what is meant by "known"- that the group identities are known or that the actual values for group levels are known?

5. This did not seem to affect the model fitting, but we keep getting the following warning message (for Stan model on pg 375-17.1_radon_correlation.stan- and others!). Should we be concerned?
Iteration:   1 / 1000 [  0%]  (Warmup)

Informational Message: The current Metropolis proposal is about to be rejected because of the following issue:
stan::prob::multi_normal_log(N4stan5agrad3varE): Covariance matrix is not symmetric. Covariance matrix[1,2] is nan:0, but Covariance matrix[2,1] element is nan:0
If this warning occurs sporadically, such as for highly constrained variable types like covariance matrices, then the sampler is fine,
but if this warning occurs often then your model may be either severely ill-conditioned or misspecified.


Chapter 16

Inverse-variance parameterization of normal distribution in Bugs vs. standard deviation in Stan, what is the implication of this?

### Questions after March 26
1. For Chapter 15, what was the take-home message?

2. When you do the sort of analyses done in Chapter 15 -- try the model this way, do it that way, and see if the model structure matters -- how do you end up reporting results in a publication?

3. If we have a predictor that is likely to inform the model, but we don't actually care about it, do we include it? Or is it just as useful to model the variance at the group level as a normal? (e.g. elevation affects growth of plants in plots, but I don't actually care about the variation caused by elevation; I'm more interested in the timing of growth as a function of my experimental treatment)

### Questions for 26 March onward
1. Can we talk a little about the inverse-Wishart distribution and what one should know about it? (Pages 286+, Ch.13) 

2. Can the rule of thumb of two SEs away from zero is probably significant with multilevel models such as the one in ex. 1 of Ch. 13 (page 298)? If so, can he point out in the R code how/where to see the correct SE to use for each coefficient?

3. Can we review ex. 2 of Ch. 13 (page 298)? Especially reviewing the two ways Margaret suggested for the mathematical notation? Can you calculate both or is one more accurate?

4. See 2nd bullet on page 297 -- a little more detail please.

5. How would means for the gamma and delta variables be modeled differently in this (crossed?) example versus a nested example? (Page 289, read paragraph directly below eqn. 13.9)

6. When we have multiple hyperparameters, why do we assume they are distributed as multivariate normal? Why not just assume normal on each hyperparameter and no covariance? Why make any assumptions about how the hyperparameters are related to one another? (p. 286; this goes along with the inverse-Wishart discussion.)

7. Figure 13.3 on page 287: where do those 'uncertainty' lines come from?

8. Section 13.5, page 289-290: The response variable of the pilots, 'success rates' is bounded [0,1] and yet we model it as a normal distribution. Aren't there serious problems with that?

9. Have you ever heard of 'demonic intrusion'?

#### Answered previously
1) "Fixed effects can be viewed as a special case of random effects, in which the higher-level variance...is set to 0 or infinity." When/why would you set the variance to infinity (vs. 0)? (Ch 1, page 3)
He prefers the term: "
2) Why is chisq distribution used for simulating variance, and Beta is drawn from multivariate normal distribution? pg 143

3) When is all the simulation "worth it" or necessary, vs. using the original model that you fit? (Ch. 7) (this is discussed a bit more in chapter 9 with prediction vs. causal inference)

4) When should you pool data at one level versus include it explicitly in a model (e.g., Bolker's rule of thumb of when you have too few reps to estimate much)?



##Chapter 7
1) Why is chisq dsitrbution used for simulating variance, and Beta is drawn from multivariate normal distribution? pg 143

2) When is all the simulation "worth it" or necessary, vs. using the original model that you fit (i.e. pred function?
3) Exercise 3: propagation of uncertainty (page 152). We were unsure how to properly simulate the data given the mean and SE (as opposed to the SD). 