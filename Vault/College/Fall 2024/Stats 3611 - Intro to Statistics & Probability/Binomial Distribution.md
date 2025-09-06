# Binomial formulas

$\sigma^2=npq$ where $q=1-p$

# What is the binomial distribution?

The binomial distribution is a [[Probability Distribution|discrete probability distribution]] that describes the probability of x number of successes in n trials.

$P\left(x\right)={n\choose x}p^{x}q^{n-x}$

# What are the requirements for a distribution to be binomial?

1. Number of trials (n) is fixed in advance
2. Each trial is independent of each other (Ex: Sampling with replacement or sampling w/out replacement in cases when n is <5% of total population)
3. Probability of successes is constant

# Special case: Using a Poisson distribution to approximate a binomial distribution

In cases when n is large and p is small, a [[Poisson Distribution|Poisson distribution]] can be used to approximate the binomial distribution. ($\mu=np$)

*What does large and small mean for n and p?*

Either $n\ge20$ and $p\le0.05$ OR $n\ge100$ and $p\le0.10$

# What does a binomial distribution look like?

Binomial notation: $X∼Bin(n,p)$ where p = probability of success, n = number of trials

![[Pasted image 20241207222528.png]]
