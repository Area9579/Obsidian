# What is a joint probability distribution?

A joint probability distribution is a [[Probability Distribution|probability distribution function]] describing the probability of two or more variables within one variable space.

# What are the requirements for a joint probability distribution?

| Requirements:                                                                       | Which means...            |
| ----------------------------------------------------------------------------------- | ------------------------- |
| 1. $f\left(x,y\right)\ge0$                                                          | Probabilities are $\ge$ 0 |
| 2. $\sum_{}^{}\sum_{}^{}f\left(x,y\right)=1$                                        | Probabilities sum to 1    |
| 3. $p\left(\left(x,y\right)\right.$ in A) = $\sum_{}^{}\sum_{}^{}f\left(x,y\right)$ | Margins sum to 1          |

# What does a joint probability distribution look like?

| f(x,y) |                     |         | y        |          |                     |
| ------ | ------------------: | ------- | -------- | -------- | ------------------- |
|        |                     | **500** | **1000** | **5000** | Marginal Dist of x: |
|        |             **100** | *0.30*  | *0.05*   | *0*      | 0.35                |
| x      |             **500** | *0.15*  | *0.20*   | *0.05*   | 0.30                |
|        |            **1000** | *0.10*  | *0.10*   | *0.05*   | 0.25                |
|        | Marginal Dist of y: | 0.55    | 0.35     | 0.10     |                     |

![[Pasted image 20241207222724.png]]

