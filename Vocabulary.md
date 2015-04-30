**instrument**: see page 216, I think this basically means what's your effective treatment (like fences or something)

**ignorability**: see pages 182-184

**no pooling model**: putting the factor in as a fixed effect (e.g., put county in as a fixed effect for looking at effects of radon levels), see page 270

**complete pooling model**: ignoring the factor (e.g., you have radon level effects at different counties, but you ignore this and analyze all the data together as though there is not hierarchical structure to it), see page 270

**identifiability**: see page 220, "[generally this] refers to whether the data contain sufficient information for unique estimation of a given parameter or set of parameters in a particular model"

**counterfactual**: see page 170, basically it's the opposite of what actually happened: if person A is assigned to the treatment then the counterfactual of person A is imagining them assigned to control.

**unmodeled parameters**: also known as fixed effects, coefficients that do not vary by group (as in a 'group' you might put in as a random effect; have no distribution, effectively assuming their sigma is either infinity or zero

**modeled parameters**: also known as random effects, coefficients that vary by group, come from a specified distribution (in lmer you assume this is a normal distribution)

**hyperparameter** (according to Gelman & Hill): a couple options:
(1) modeled parameters without group level subscripts (pg 258)
(2) things that define parameters, such as mu and sigma, they always need a prior distribution

### random:

CLM in the R pacakage **ordinal** notes: "This model is also known as the proportional odds model, a cumulative logit model, and an ordered logit model."