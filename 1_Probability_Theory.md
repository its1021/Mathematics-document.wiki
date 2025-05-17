## 1.0 Introduction
#### Axioms of Probability
- $0 ≤ P(E) ≤ 1$
- $P(S) = 1$
- For any sequence of mutually exclusive events $E_1,E_2,\dots → P$($\cup$$E_i$) $=$ $\sum$P(E_i)$

#### Propositions
- $P(S) = P(E \cup E^c) = 1$
- $E ⊂ F → P(E) ≤ P(F)$
- $P(E_1 \cup E_2 \cup \dots \cup E_n$) = $\sum_{i=1}^{n}$P($E_i$) + $(-1)^3\sum_{i<j}$𝑃($E_iE_j$) + $(-1)^4\sum_{i<j<k}$𝑃($E_iE_jE_k$) + $\dots$ + $(-1)^n+1$𝑃($E_1E_2\dotsE_n$)


#### Conditional Probability
- $𝑃(𝐸|𝐹) = \frac{𝑃(𝐸𝐹)}{𝑃(𝐹)} = \frac{𝑃(𝐸𝐹)}{𝑃(𝐸𝐹) + 𝑃(𝐸￢𝐹)} = \frac{𝑃(𝐹|𝐸)𝑃(𝐸)}{𝑃(𝐸𝐹) + 𝑃(𝐸￢𝐹)}$
- $𝑃(𝐸|𝐹) = 𝑃(𝐸)𝑃(𝐹)$ → 𝐸 is independent of 𝐹



## 1.1 Random Variable
#### Discrete RV
- PMF(Probability Mass Function): $𝑝(𝑥) = 𝑃(𝑋=𝑥)$
- $E[𝑋] = \sum_{𝑥:𝑝(𝑥)>0}𝑥𝑝(𝑥)$
- $Var(𝑋) = E[(𝑋 - E[𝑋])^2] = E[𝑋^2] - E[𝑋]^2$

#### Continuous RV
- PDF(Probability Density Function): For Discrete RV 𝑋 ∫_a^b 𝑓(𝑥) = 𝑃(a≤𝑋≤b)   


## 1.2 Probability Distribution
#### Discrete Probability Distribution
| Distribution       | 𝑋 Counts                        | $𝑝(𝑥)$                                      | Values of $𝑥$          | $E[𝑋]$             | $Var(𝑋)$                    |
|--------------------|----------------------------------|---------------------------------------------|------------------------|---------------------|-------------------------------|
| Bernoulli: 𝑋∼Ber(𝑝)| Probability of Bernoulli Trial(success, failure)        | $\ 𝑝^𝑥 (1 - 𝑝)^{1 - 𝑥}$                     | $𝑥 = 0,1$             | $𝑝$                  | $\𝑝(𝑝-1)$ |
| Binomial: 𝑋∼B(𝑛,𝑝) | Number of successes in $n$ trials| $\binom{𝑛}{𝑥} 𝑝^𝑥 (1 - 𝑝)^{𝑛 - 𝑥}$          | $𝑥 = 0,1,\dots,𝑛$      | $𝑛𝑝$                | $𝑛𝑝(1 - 𝑝)$                   |
| Poisson: 𝑋∼Poi(λ)  | Number of arrivals               | $\frac{e^{-\lambda} \lambda^𝑥}{𝑥!}$         | $𝑥 = 0,1,2,\dots$      | $\lambda$           | $\lambda$                     |
| Geometric: 𝑋∼Geo(𝑝)| Trials to 1st success            | $(1 - 𝑝)^{𝑥 - 1} 𝑝$                         | $𝑥 = 1,2,\dots$        | $\frac{1}{𝑝}$       | $\frac{1 - 𝑝}{𝑝^2}$           |
| Negative Binomial: 𝑋∼NB(𝑟,𝑝)| Trials to $𝑟$-th success| $\binom{𝑥 - 1}{𝑟 - 1} (1 - 𝑝)^{𝑥 - 𝑟} p^k$  | $𝑥 ≥ 𝑟$                | $\frac{𝑟}{𝑝}$       | $\frac{𝑟(1 - 𝑝)}{𝑝^2}$        |
| Hypergeometric: 𝑋∼Hypergeo(𝑛,𝑁,𝑚)| Sample without replacement   | $\frac{\binom{𝑚}{𝑥} \binom{𝑁 - 𝑚}{𝑛 - 𝑥}}{\binom{𝑁}{𝑛}}$ | $n \frac{𝑛𝑚}{𝑁}$ | $\frac{𝑛𝑚(𝑁 - 𝑚)(𝑁 - 𝑛)}{𝑁^2(𝑁 - 1)}$ |

#### Continuous Probability Distribution
- - 𝑋∼𝑁(𝜇,𝜎2) 


#### CDF(Cumulative Distribution Function): 𝐹(𝑋)

## 1.3 Limit Theorems

## 1.4 Statistical Methodology