# What is a distribution function?

A function (discrete or continuous) describing the probability of a random variable

# What are the requirements for a function to be a distribution function?

|                             | Continuous (Prob. **Density** Func.)                                                                                              | Discrete (Prob. **Mass** Func.)                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Requirements:               | 1. $f\left(x\right)\ge0$<br>2. $\int_{A}^{B}f\left(x\right)dx=1$<br>3. $P\left(a<x<b\right)=\int_{a}^{b}f\left(x\right)dx$        | 1. $f\left(x\right)\ge0$<br>2. $\sum_{}^{}f\left(x\right)=1$<br>3. $P\left(X=x\right)=f\left(x\right)$ |
| Verbalized<br>Requirements: | 1. Curve lies above x-axis<br>2. Area under curve = 1<br>3. Area under curve between two points =<br>prob that x lies in interval | 1. Graph lies above x-axis<br>2. Probabilities sum to 1<br>                                            |
| Notes:                      | Endpoints matter:<br>$P\left(x<2\right)$ =/= $P\left(x\le2\right)$                                                                | Endpoints don't matter:<br>$P\left(x<2\right)=P\left(x\le2\right)$                                     |
# What does a cumulative probability distribution look like?

### Discrete:
Table:

| x    | 0    | 1    | 2    | 3    | 4    | 5    | 6    |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| f(x) | 0.10 | 0.15 | 0.20 | 0.25 | 0.20 | 0.05 | 0.05 |
Graph:

![[Discrete Probability Distribution Graph.png]]

### Continuous:
$f\left(x\right)=\frac25\left(x+2\right)$ for $0<x<1$

![[Continuous Probability Distribution Graph.png]]
