## 1.0 Introduction
#### Axioms of Probability
- 0 ≤ 𝑃(𝐸) ≤ 1
- 𝑃(𝑆) = 1
- For any sequence of mutually exclusive events 𝐸₁,𝐸₂,... 𝑃(∪𝐸ᵢ) = ∑𝑃(𝐸ᵢ)
#### Propositions
- 𝑃(𝑆) = 𝑃(𝐸 ∪ ￢𝐸) = 1
- 𝐸 ⊂ 𝐹 → 𝑃(𝐸) ≤ 𝑃(𝐹)
- 𝑃(𝐸₁ ∪ 𝐸₂ ∪ ... ∪ 𝐸ₙ) = ∑ᵢ₌₁ⁿ 𝑃(𝐸ᵢ) + (-1)³∑_{i<r} 𝑃(𝐸ᵢ𝐸ᵣ) + (-1)⁴∑_{i<r<t} 𝑃(𝐸ᵢ𝐸ᵣ𝐸ₜ) + ... + (-1)ⁿ⁺¹𝑃(𝐸₁𝐸₂...𝐸ₙ)
#### Conditional Probability
- 𝑃(𝐸|𝐹) = 𝑃(𝐸𝐹) / 𝑃(𝐹) = 𝑃(𝐸𝐹) / {𝑃(𝐸𝐹) + 𝑃(𝐸￢𝐹)} = 𝑃(𝐹|𝐸)𝑃(𝐸) / {𝑃(𝐸𝐹) + 𝑃(𝐸￢𝐹)}
- 𝑃(𝐸|𝐹) = 𝑃(𝐸)𝑃(𝐹) → 𝐸 is independent of 𝐹

## 1.1 Random Variable
#### Discrete RV
- PMF(Probability Mass Function): For Discrete RV 𝑋 𝑝(𝑥) = 𝑃(𝑋=𝑥)
- E[𝑋] = ∑_{𝑥:𝑝(𝑥)>0} 𝑥𝑝(𝑥)
- Var(𝑋) = E[(𝑋 - E[𝑋])²] = E[𝑋²] - E[𝑋]²

#### Discrete RV
- PDF(Probability Density Function): For Discrete RV 𝑋 ∫_a^b 𝑓(𝑥) = 𝑃(a≤𝑋≤b)   


## 1.2 Probability Distribution
#### Discrete Probability Distribution
- 𝑋∼Bern(𝑝):𝑝(success probability)
- 𝑋∼Bin(𝑛,𝑝): 𝑛(number of trials), 𝑝(success probability)
- 𝑋∼Poisson(λ): 
- 𝑋∼Geo(λ): 
- 𝑋∼Poisson(λ): 
- 𝑋∼Poisson(λ): 

| Distribution       | X Counts                        | $p(x)$                                      | Values of $X$         | $E(x)$             | $V(x)$                       |
|--------------------|----------------------------------|---------------------------------------------|------------------------|---------------------|-------------------------------|
| Discrete Uniform   | Outcomes that are equally likely | $\frac{1}{b - a + 1}$                       | $a \leq x \leq b$      | $\frac{b + a}{2}$   | $\frac{(b - a + 1)^2 - 1}{12}$ |
| Binomial           | Number of successes in $n$ trials| $\binom{n}{x} p^x (1 - p)^{n - x}$          | $x = 0,1,\dots,n$      | $np$               | $np(1 - p)$                   |
| Poisson            | Number of arrivals               | $\frac{e^{-\lambda} \lambda^x}{x!}$         | $x = 0,1,2,\dots$      | $\lambda$           | $\lambda$                     |
| Geometric          | Trials to 1st success            | $(1 - p)^{x - 1} p$                          | $x = 1,2,\dots$        | $\frac{1}{p}$       | $\frac{1 - p}{p^2}$           |
| Negative Binomial  | Trials to $k$-th success         | $\binom{x - 1}{k - 1} (1 - p)^{x - k} p^k$  | $x = k, k+1,\dots$     | $\frac{k}{p}$       | $\frac{k(1 - p)}{p^2}$        |
| Hypergeometric     | Sample with no replacement       | $\frac{\binom{M}{x} \binom{N - M}{n - x}}{\binom{N}{n}}$ | See notes | $n \frac{M}{N}$ | $\frac{nM(N - M)(N - n)}{N^2(N - 1)}$ |

#### Continuous Probability Distribution
- - 𝑋∼𝑁(𝜇,𝜎2) 

#### CDF(Cumulative Distribution Function): 𝐹(𝑋)

## 1.3 Limit Theorems

## 1.4 Statistical Methodology