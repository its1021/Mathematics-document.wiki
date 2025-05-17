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

#### Continuous RV
- PDF(Probability Density Function): For Discrete RV 𝑋 ∫_a^b 𝑓(𝑥) = 𝑃(a≤𝑋≤b)   


## 1.2 Probability Distribution
#### Discrete Probability Distribution
| Distribution       | 𝑋 Counts                        | $𝑝(𝑥)$                                      | Values of $𝑥$          | $E[𝑋]$             | $Var(𝑋)$                    |
|--------------------|----------------------------------|---------------------------------------------|------------------------|---------------------|-------------------------------|
| Bernoulli          | Result of Bernoulli Trial        | $\ 𝑝^𝑥 (1 - 𝑝)^{1 - 𝑥}$                     | $𝑥 = 0,1$             | $𝑝$                  | $\frac{(b - a + 1)^2 - 1}{12}$ |
| Binomial           | Number of successes in $n$ trials| $\binom{𝑛}{𝑥} 𝑝^𝑥 (1 - 𝑝)^{𝑛 - 𝑥}$          | $𝑥 = 0,1,\dots,𝑛$      | $𝑛𝑝$                | $np(1 - p)$                   |
| Poisson            | Number of arrivals               | $\frac{e^{-\lambda} \lambda^𝑥}{𝑥!}$         | $𝑥 = 0,1,2,\dots$      | $\lambda$           | $\lambda$                     |
| Geometric          | Trials to 1st success            | $(1 - 𝑝)^{𝑥 - 1} 𝑝$                         | $𝑥 = 1,2,\dots$        | $\frac{1}{p}$       | $\frac{1 - p}{p^2}$           |
| Negative Binomial  | Trials to $k$-th success         | $\binom{x - 1}{k - 1} (1 - p)^{x - k} p^k$  | $𝑥 = k, k+1,\dots$     | $\frac{k}{p}$       | $\frac{k(1 - p)}{p^2}$        |
| Hypergeometric     | Sample with no replacement       | $\frac{\binom{M}{x} \binom{N - M}{n - x}}{\binom{N}{n}}$ | See notes | $n \frac{M}{N}$ | $\frac{nM(𝑁 - M)(𝑁 - n)}{𝑁^2(𝑁 - 1)}$ |

#### Continuous Probability Distribution
- - 𝑋∼𝑁(𝜇,𝜎2) 

#### CDF(Cumulative Distribution Function): 𝐹(𝑋)

## 1.3 Limit Theorems

## 1.4 Statistical Methodology