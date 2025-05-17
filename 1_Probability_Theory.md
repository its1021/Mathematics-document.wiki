## 1.0 Introduction
#### Axioms of Probability
- $0 ≤ P(E) ≤ 1$
- $P(S) = 1$
- For any sequence of mutually exclusive events $𝐸_1,𝐸_2,\dots$ → $𝑃(\bigcup𝐸_𝑖) = \sum𝑃(𝐸_𝑖)$

#### Propositions
- $P(S) = P(E \cup E^c) = 1$
- $E ⊂ F → P(E) ≤ P(F)$
- $P(E_1 \cup E_2 \cup \dots \cup E_n) = \sum_{i=1}^{n}P(E_i) + (-1)^3\sum_{i<j}P(E_iE_j) + (-1)^4\sum_{i<j<k}P(E_iE_jE_k) + \dots + (-1)^{n+1}P(E_1E_2\dots E_n)$


#### Conditional Probability
- $P(E|F) = \frac{P(EF)}{P(F)} = \frac{P(EF)}{P(EF) + P(EF^c)} = \frac{P(F|E)P(E)}{P(EF) + P(EF^c)}$
- $P(E|F) = P(E)P(F) → E$ is independent of $F$



## 1.1 Random Variable
#### Discrete RV
- PMF(Probability Mass Function): $p(x) = P(X=x)$
- $E[𝑋] = \sum_{𝑥:𝑝(𝑥)>0}𝑥𝑝(𝑥)$
- $Var(𝑋) = E[(𝑋 - E[𝑋])^2] = E[𝑋^2] - E[𝑋]^2$

#### Continuous RV
- PDF(Probability Density Function): $∫_a^b f(x) = P(a≤X≤b) = P(a<X<b)$   


## 1.2 Probability Distribution
#### Discrete Probability Distribution
| Distribution       | $X$ Counts                        | $p(x)$                                      | Values of $x$          | $E[X]$             | $Var(X)$                    |
|--------------------|----------------------------------|---------------------------------------------|------------------------|---------------------|-------------------------------|
| Bernoulli: 𝑋∼Ber$(p)$| Probability of Bernoulli Trial(success, failure)        | $\ p^x (1 - p)^{1 - x}$                     | $𝑥 = 0,1$             | $𝑝$                  | $\𝑝(𝑝-1)$ |
| Binomial: 𝑋∼B$(n,p)$ | Number of successes in $n$ trials| $\binom{n}{x} p^x (1 - p)^{n - x}$          | $x = 0,1,\dots,n$      | $np$                | $𝑛𝑝(1 - 𝑝)$                   |
| Poisson: 𝑋∼Poi$(λ)$  | Number of arrivals               | $\frac{e^{-\lambda} \lambda^x}{x!}$         | $x = 0,1,2,\dots$      | $\lambda$           | $\lambda$                     |
| Geometric: 𝑋∼Geo$(p)$| Trials to 1st success            | $(1 - p)^{x - 1} p$                         | $x = 1,2,\dots$        | $\frac{1}{p}$       | $\frac{1 - p}{p^2}$           |
| Negative Binomial: 𝑋∼NB$(r,p)$| Trials to $𝑟$-th success| $\binom{x - 1}{r - 1} (1 - p)^{x - r} p^r$   | $x ≥ r$                | $\frac{r}{p}$       | $\frac{r(1 - p)}{p^2}$        |
| Hypergeometric: 𝑋∼Hypergeo$(n,N,m)$| Sample without replacement   | $\frac{\binom{m}{x} \binom{N - m}{n - x}}{\binom{N}{n}}$ | $n \frac{nm}{N}$ | $\frac{nm(N - m)(N - n)}{N^2(N - 1)}$ |

#### Continuous Probability Distribution
- - 𝑋∼𝑁(𝜇,𝜎2) 


#### CDF(Cumulative Distribution Function): F(X)

## 1.3 Limit Theorems

## 1.4 Statistical Methodology