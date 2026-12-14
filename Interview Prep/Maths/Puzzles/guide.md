# Quant & Machine Learning Interview Preparation Guide

> **Reference Videos:** [Video 1](https://www.youtube.com/watch?v=pyD-zXuP8Qo) · [Video 2](https://www.youtube.com/watch?v=co08H9zNdBg) · [Video 3](https://www.youtube.com/watch?v=zcnHYRxHSpU)

**Core Principle:** Quant interviews test your ability to think mathematically, recognise structure, model unfamiliar problems, and communicate your reasoning—not memorise formulas or previously solved puzzles.

Effective preparation rests on three pillars:

1. **Strong foundations** in probability, statistics, and core mathematics.
2. **Problem-solving intuition**—knowing how to simplify, approximate, and model.
3. **Deliberate practice** on unfamiliar puzzles using math, programming, and simulation.

---

## 1. What Quant Puzzle Rounds Test

Quant puzzles are not always pure math problems. Many require programming, spatial intuition, chess-like lookahead, or logical deduction.

| Skill | What Is Being Tested |
| :--- | :--- |
| **Probability & Statistics** | Reasoning under uncertainty and modelling random events |
| **Mathematical Reasoning** | Deriving results and recognising underlying structures |
| **Logical Deduction** | Breaking complex constraints into smaller, solvable steps |
| **Computational Thinking** | Using algorithms, enumeration, and simulation to explore state spaces |
| **Spatial Reasoning** | Mentally manipulating shapes, grids, and geometric configurations |
| **Optimisation** | Finding the best outcome subject to constraints |
| **Communication** | Explaining your thought process clearly to the interviewer |
| **Persistence** | Working through unfamiliar problems without giving up prematurely |

Know your toolkit and pick the right tool for the problem rather than forcing every puzzle into a closed-form equation:

- **Mathematics:** Formulas, derivations, combinatorics, and optimisation.
- **Programming:** Enumeration, simulation, and search/pruning algorithms.
- **Spatial Reasoning:** Geometry, transformations, and sketching.
- **Logical Reasoning:** Constraints, invariants, patterns, and deduction.

---

## 2. Probability and Statistics Essentials

### 2.1 Expected Value and Variance

**Expected value** gives the long-run average outcome:

$$E[X] = \sum_x x P(X = x)$$

**Variance** and **standard deviation** measure dispersion around the mean:

$$\operatorname{Var}(X) = E[X^2] - (E[X])^2, \qquad \sigma = \sqrt{\operatorname{Var}(X)}$$

**Example:** A game pays £3 with probability $0.4$, loses £2 with probability $0.5$, and pays £10 with probability $0.1$:

$$E[X] = 3(0.4) - 2(0.5) + 10(0.1) = \boxed{1.2}$$

$$E[X^2] = 9(0.4) + 4(0.5) + 100(0.1) = 15.6 \implies \operatorname{Var}(X) = 15.6 - 1.2^2 = \boxed{14.16}$$

- **Practice:** Casino games, betting strategies, repeated games, and comparing expected payoffs vs. risk.
- **Key reminder:** Positive expected value does not guarantee every single trial is profitable.

### 2.2 Common Probability Distributions

Know each distribution's assumptions, PMF/PDF, mean, variance, and typical use cases.

| Distribution | What It Models | Example |
| :--- | :--- | :--- |
| **Bernoulli** | Single success/failure trial | One coin toss |
| **Binomial** | Successes in $n$ fixed independent trials | Heads in 100 tosses |
| **Geometric** | Trials until the first success | Tosses until the first head |
| **Poisson** | Events occurring in a fixed interval | Trades per hour |
| **Normal** | Continuous symmetric distribution | Normal approximation to sample sums |

**Essential Formulas:**

- **Bernoulli:** $E[X] = p$, $\operatorname{Var}(X) = p(1-p)$
- **Binomial:** $P(X=k) = \binom{n}{k} p^k (1-p)^{n-k}$, $E[X] = np$, $\operatorname{Var}(X) = np(1-p)$
- **Geometric** *(trials until first success)*: $P(X=k) = (1-p)^{k-1} p$, $E[X] = \frac{1}{p}$
- **Poisson:** $P(X=k) = \frac{e^{-\lambda}\lambda^k}{k!}$, $E[X] = \operatorname{Var}(X) = \lambda$
- **Normal:** $X \sim N(\mu, \sigma^2)$, standardised via $Z = \frac{X - \mu}{\sigma}$

Pay close attention to how Bernoulli trials build up into the Binomial distribution.

### 2.3 Conditional Probability and Bayes' Theorem

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{P(B \mid A) P(A)}{P(B)}$$

In quant finance, signals provide noisy evidence about market outcomes. Always distinguish $P(\text{Signal} \mid \text{Market})$ from $P(\text{Market} \mid \text{Signal})$.

- **Signal Example:** A strategy issues a buy signal 40% of the time, has 70% historical accuracy, and the market rises 50% of the time—compute $P(\text{Market rises} \mid \text{Buy signal})$.
- **Base-Rate Trap:** A signal that is 90% accurate still yields many false positives when profitable trades have only a 5% base rate. Always clarify both the detection rate and false-positive rate before computing a posterior.
- **Practice:** Medical-test problems, cards, dice, trading signals, and Bayesian updating.

### 2.4 Law of Large Numbers (LLN) and Central Limit Theorem (CLT)

- **LLN:** As independent observations grow, the sample mean converges to the true expectation: $\bar{X}_n \to E[X]$.
- **CLT:** Under standard finite-variance i.i.d. conditions, the standardised sample mean approaches a standard normal distribution as $n$ grows:

$$\frac{\sqrt{n}(\bar{X}_n - \mu)}{\sigma} \xrightarrow{d} N(0, 1)$$

**Example:** Toss a fair coin 1,000 times. Find the probability of getting at least 520 heads.

$$X \sim \operatorname{Bin}(1000, 0.5), \qquad E[X] = 500, \qquad \sigma = \sqrt{250} \approx 15.81$$

Using a normal approximation with continuity correction:

$$P(X \ge 520) \approx P\left(Z \ge \frac{519.5 - 500}{15.81}\right) \approx 11\%$$

Recognising when an approximation replaces an intractable exact sum is a core interview skill.

### 2.5 Markov Chains and Stochastic Processes

A Markov chain is a sequence of random states where the next state depends only on the current state:

$$P(X_{n+1} = j \mid X_n = i, X_{n-1}, \ldots, X_0) = P(X_{n+1} = j \mid X_n = i)$$

Represent transitions with a **transition matrix**. Common applications include credit-rating transitions, market-regime shifts, volatility modelling, and state-dependent financial systems.

---

## 3. Thinking Like a Quant

| Academic Approach | Quant Approach |
| :--- | :--- |
| Applies exact formulas mechanically | Identifies underlying structure and simplifies |
| Computes massive exact sums | Uses normal/asymptotic approximations when appropriate |
| Focuses only on formal proofs | Combines analytical intuition with Python simulation |

**Bayesian Thinking in Practice:** Treat probability as continuous belief updating:
1. Start with a prior probability.
2. Observe new evidence.
3. Evaluate the likelihood of that evidence under each hypothesis.
4. Update to the posterior probability.

*(This same loop underpins Bayesian inference and classification in Machine Learning.)*

---

## 4. Eight-Step Framework for Solving Quant Puzzles

1. **Understand:** Restate the problem in your own words.
2. **Clarify:** Check assumptions (fair vs. biased, independent vs. dependent, with vs. without replacement).
3. **Identify:** Define random variables, events, and unknowns.
4. **Simplify:** Test small cases ($n = 1, 2, 3$) before generalising.
5. **Recognise:** Map keywords (*exactly*, *at least*, *maximum*, *given that*) to the right mathematical model.
6. **Derive:** Formulate the equation, recurrence, or algorithm.
7. **Verify:** Sanity-check edge cases, alternative methods, or quick simulations.
8. **Communicate:** Think aloud—explain *what* you are trying and *why*.

> **Simulation vs. Proof:** A quick Python simulation is great for checking conjectures and building intuition, but never confuse numerical evidence with a mathematical proof.

---

## 5. Worked Example: Optimal Number of Dice

**Question:** How many fair dice should you roll to maximise the probability of obtaining **exactly one six**?

1. **Model a single trial:** Rolling one die is a Bernoulli trial with $P(\text{six}) = \frac{1}{6}$.
2. **Generalise to $n$ dice:** Let $X$ be the number of sixes, so $X \sim \operatorname{Bin}\left(n, \frac{1}{6}\right)$.
3. **Write the objective:**

$$f(n) = P(X = 1) = \binom{n}{1} \frac{1}{6} \left(\frac{5}{6}\right)^{n-1} = \frac{n}{6} \left(\frac{5}{6}\right)^{n-1}$$

4. **Optimise continuously:** Differentiating $f(n)$ with respect to $n$:

$$f'(n) = \frac{1}{6}\left(\frac{5}{6}\right)^{n-1}\left[1 + n\ln\left(\frac{5}{6}\right)\right] = 0 \implies n^* = -\frac{1}{\ln(5/6)} \approx 5.485$$

5. **Check discrete neighbours:** Since $n$ must be an integer, compare consecutive terms:

$$\frac{f(n+1)}{f(n)} = \frac{5(n+1)}{6n}$$

This ratio is $> 1$ for $n < 5$, $= 1$ at $n = 5$, and $< 1$ for $n > 5$. Therefore:

$$\boxed{n = 5 \text{ or } n = 6}$$

Both yield the maximum probability of approximately **40.19%**.

**Takeaway:** Translate to Bernoulli/Binomial, optimise, and always verify integer boundaries for discrete variables.

---

## 6. Hard Puzzles: Programming, Spatial Reasoning & Persistence

### 6.1 Computational Search

For complex constraint puzzles (e.g., Jane Street's triangle-placement grid puzzle: integer-leg right triangles aligned to grid lines, each enclosing exactly one numbered cell without interior overlap), brute-forcing by hand fails. Instead:

1. Represent the state space in code.
2. Encode validity constraints.
3. Generate candidate configurations.
4. Prune invalid branches early.
5. Verify the final solution against all constraints.

### 6.2 Spatial Reasoning

Some puzzles require geometric visualisation before math or code can help (e.g., Jane Street's concentric rings of six equal circles inside a larger circle to maximise area coverage—sketching the symmetry first, then solving numerically to 6 decimal places).

Build spatial intuition by:
- Solving Rubik's cubes ($2\times 2$ up to larger cubes).
- Playing chess and visualising moves ahead.
- Sketching geometric configurations and mentally transforming objects.

### 6.3 Perseverance and Collaboration

A difficult puzzle often requires sustained effort. Research comparing how Japanese and American first-grade students approached an impossible math problem found that Japanese students kept working for the entire session, whereas American students gave up much sooner on average. The takeaway: **intellectual struggle is an essential part of learning.**

At the same time, recognise your blind spots and avoid repeating the same failed approach. When stuck:
- Record what you have already attempted.
- Identify precisely where you are stuck.
- Change your approach (e.g., switch between algebra, geometry, and code).
- Seek alternative perspectives.
- Collaborate with peers who have complementary strengths.

---

## 7. Classic Practice Problems

For every problem, practise explaining *why* the model applies—not just computing the number.

| Problem | Core Concept |
| :--- | :--- |
| Biased coin ($p = 0.6$): probability of exactly 3 heads in 5 flips | Binomial distribution |
| Trader wins 70% on Mondays, 50% overall; given a win, $P(\text{Monday})$? | Bayes' theorem |
| Two dice: $P(\text{sum} = 8 \mid \text{at least one die is } 5)$ | Conditional probability |
| Game with uncertain payouts: should you play? | Expected value & variance |
| 1,000 fair coin tosses: $P(\text{heads} \ge 520)$ | Normal approximation & CLT |
| Number of dice maximising $P(\text{exactly one six})$ | Binomial & discrete optimisation |
| Triangle placement on a numbered grid | Spatial reasoning & search/pruning |
| Maximum area coverage with concentric rings of circles | Geometry & numerical optimisation |

---

## 8. Bridging to Machine Learning Interviews

The same probabilistic, statistical, and modelling habits transfer directly to ML interviews. Pair them with these ML fundamentals:

| Topic | Key Concepts to Master |
| :--- | :--- |
| **Linear & Logistic Regression** | Loss functions, likelihood interpretation, closed-form vs. gradient descent |
| **Bias–Variance Trade-off** | Underfitting, overfitting, model complexity |
| **Regularisation** | L1 (sparsity) vs. L2 (weight shrinkage) |
| **Trees & Ensembles** | Entropy, Gini impurity, bagging vs. boosting |
| **Bayesian Learning** | Priors, likelihoods, posteriors, MAP vs. MLE |
| **PCA** | Eigenvalues, eigenvectors, explained variance |
| **Evaluation Metrics** | Precision, recall, F1, ROC-AUC, MAE, RMSE |
| **Validation** | Cross-validation, data leakage, temporal splits |

**Sample Scenario Questions to Practise:**
- Why does a model perform well on training data but poorly on test data?
- Why is accuracy misleading on imbalanced datasets?
- How do you detect and prevent data leakage?
- When should you apply PCA, and what are its trade-offs?
- How does L1/L2 regularisation affect model coefficients?
- Why is random train–test splitting invalid for financial time series?

---
