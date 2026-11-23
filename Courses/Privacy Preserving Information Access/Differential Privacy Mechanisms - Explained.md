---
type: course-note
date: 2026-11-23
tags:
  - course
  - ppia
  - differential-privacy
  - laplace-mechanism
  - exponential-mechanism
  - sparse-vector
  - explainer
course: "[[Privacy Preserving Information Access]]"
sources:
  - "[[DP Mechanisms Report]]"
ai-first: true
---

## For Future Agent

This is the companion explainer for [[Differential Privacy Mechanisms]] in the [[Privacy Preserving Information Access]] course. It puts intuition first, works through numerical examples step by step, and says *why* each mechanism looks the way it does. It covers sensitivity, the Laplace mechanism and its accuracy bound, count and histogram adjacency, Report Noisy Max, the Gaussian mechanism, the exponential mechanism and the sparse vector technique, and it closes with a decision guide and self-check questions. The formal reference (proofs, slide tables, typo list) is still the main Part II note. Read this one first if the formulas feel opaque. Created 2026-11-23 from `raw/DP Mechanisms Report.md`. Worked numbers that are not in the source are marked (high) and were recomputed.

## 1. The One Idea Behind Every Mechanism

The definition of DP, from [[Differential Privacy Foundations]], says this. Whether you are in the database or not, the probability of every possible output may change by at most a factor $e^{\varepsilon}$. Every mechanism in this note is a different way of getting there, and each one has the same three ingredients:

| Ingredient | Question it answers | Symbol |
|---|---|---|
| **Sensitivity** | In the worst case, how much can *one* person move the answer? | $\Delta f$, $\Delta_2 f$, $\Delta u$ |
| **Privacy budget** | How much privacy loss are we willing to accept? | $\varepsilon$ (and $\delta$) |
| **Randomness shape** | What kind of randomness hides that movement? | Laplace, Gaussian, exponential weights |

Rule of thumb: **noise scale = sensitivity / budget**. The more one person can change the answer, or the smaller the budget, the more noise you need. The size of the database does not appear. That is why DP works so well on large populations: the noise stays fixed while the true counts grow.

## 2. Warm-Up: Randomized Response, and Why We Want Better

**Procedure.** Flip a coin. On tails, answer truthfully. On heads, flip again and say YES on tails, NO on heads.

**Why it is private.** Every answer has *plausible deniability*: a YES might be the truth or might just be the coin. Quantitatively:

$$
\Pr[R = \text{YES} \mid T = \text{YES}] = \tfrac12 + \tfrac12\cdot\tfrac12 = \tfrac34,
\qquad
\Pr[R = \text{YES} \mid T = \text{NO}] = \tfrac12\cdot\tfrac12 = \tfrac14
$$

The ratio is $3$, so the privacy loss is $\ln 3 \approx 1.10$ and the procedure is $(\ln 3, 0)$-DP.

**The weakness.** Noise is added to **every single person's** answer, so the error on the total count grows with the population ($\approx \sqrt{n}$). The mechanisms below add noise **once, to the final answer**. They need a *trusted curator* who sees the real data. In exchange they are far more accurate.

## 3. Sensitivity: Measuring One Person's Influence

$$
\Delta f = \max_{\substack{x, y \\ \|x - y\|_1 = 1}} \|f(x) - f(y)\|_1
$$

Read it as: "over **all** pairs of databases that differ by one person, what is the largest change in the answer, summing the absolute changes over every coordinate?"

Three properties matter:

- It is a **worst case over all possible databases**, not a property of your actual data. That is why it leaks nothing.
- It depends on the **neighbouring relation**. The lecture assumes neighbours differ by **adding or removing one record**.
- It assumes **each person contributes one record**. If a person can appear many times, sensitivity multiplies.

Quick examples (high):

| Query | $\Delta f$ | Why |
|---|---|---|
| "How many people smoke?" | 1 | one person adds or removes at most one smoker |
| Histogram of age groups (disjoint bins) | 1 | one person sits in exactly one bin |
| "Sum of ages", ages capped at 100 | 100 | one person can add up to 100 years |
| "Sum of incomes", no cap | $\infty$ | an unbounded value means no finite noise can hide it, so you **must clip** |

The last row is the same lesson as the price cap in the exponential mechanism (Section 8): **bounded influence is a precondition for DP**.

## 4. The Laplace Mechanism

### 4.1 Recipe

$$
\mathcal{M}_L(x, f, \varepsilon) = f(x) + (Y_1, \ldots, Y_k), \qquad Y_i \sim \text{Lap}\!\left(\frac{\Delta f}{\varepsilon}\right) \text{ independent}
$$

$$
\text{Lap}(z \mid 0, b) = \frac{1}{2b}\exp\!\left(-\frac{|z|}{b}\right)
$$

You compute the true answer and add Laplace noise of scale $b = \Delta f / \varepsilon$ to each coordinate. The result is $(\varepsilon, 0)$-DP, also called pure DP.

### 4.2 Why It Works, Without the Algebra

Picture the noisy output as a bell-shaped "tent" centred on the true answer. If Bob joins, the true answer moves by at most $\Delta f$, so the tent slides by at most $\Delta f$. The Laplace density has a special property: sliding it by $\Delta f$ changes its height at **any** point by at most a factor $e^{\Delta f / b} = e^{\varepsilon}$. Whatever number gets published, it was roughly as likely with Bob as without him. That is exactly the DP inequality.

**Numbers (high).** The true count is 42, $\varepsilon = 0.5$, $\Delta f = 1$, so $b = 2$. With Bob the count would be 43. At any output $z$, the density with Bob is at most $e^{0.5} \approx 1.65$ times the density without him, and vice versa. An observer who sees "44.7" cannot tell which world produced it.

### 4.3 How Accurate Is It?

A single Laplace draw satisfies $\Pr[|Y| \ge t] = e^{-t/b}$. With $b = 2$, $\Pr[|Y| \ge 6] = e^{-3} \approx 0.05$, so about 95% of the time the noisy count is within $\pm 6$ of the truth (high).

For $k$ coordinates at once, the lecture's bound is

$$
\Pr\!\left[\|f(x) - y\|_\infty \ge \ln\!\left(\frac{k}{\delta}\right)\cdot\frac{\Delta f}{\varepsilon}\right] \le \delta
$$

**Where it comes from (high).** Pick a threshold so that *each* coordinate fails with probability $\delta / k$: solve $e^{-t/b} = \delta/k$, which gives $t = b\ln(k/\delta)$. Then apply the union bound: the probability that *at least one* of the $k$ coordinates fails is at most $k \cdot \delta/k = \delta$. The $\ell_\infty$ norm just means "the worst coordinate".

Here $\delta$ is the **failure probability of the accuracy promise**, not the DP $\delta$. Same letter, different role.

### 4.4 Worked Example: The 2010 US Census First Names

- More than 300 million people; we release counts for the top $k = 10{,}000$ first names, **fixed in advance**.
- $(1, 0)$-DP: $\varepsilon = 1$, $\Delta f = 1$ (a histogram under add/remove).
- 95% confidence: $\delta = 0.05$.

$$
\ln\!\left(\frac{10{,}000}{0.05}\right)\cdot\frac11 = \ln(200{,}000) \approx 12.21
$$

With at least 95% probability, **every** one of the 10,000 counts is within about 12 people of the truth, on counts that run into the millions.

**Feel the logarithm (high).** For a single name ($k = 1$) the bound is $\ln 20 \approx 3.0$. Going from one count to ten thousand raises the worst-case error only from 3 to 12.

**Why "fixed in advance"?** If you picked "the 10,000 most common names" by looking at the private data, the *choice of names* would itself be a data-dependent release and would need its own privacy budget.

## 5. Counts vs Histograms: The Adjacency Trap

| Query | Add/remove one record | Change one record |
|---|---|---|
| Count | $\Delta f = 1$, noise $\text{Lap}(1/\varepsilon)$ | $\Delta f = 1$, noise $\text{Lap}(1/\varepsilon)$ |
| Histogram | $\Delta f = 1$, $\text{Lap}(1/\varepsilon)$ per bin | $\Delta f = \mathbf{2}$, $\text{Lap}(2/\varepsilon)$ per bin |

**Example (high).** Bins are {asthma, diabetes, healthy}. Under "change one record", Bob's record moves from asthma to diabetes, and the histogram changes by $(-1, +1, 0)$. The $\ell_1$ norm of that change is $1 + 1 = 2$. Under add/remove, Bob only appears or disappears: $(+1, 0, 0)$, with norm 1.

A count does not double, because Bob's changed record can only flip *one* predicate from true to false or the other way, which moves the count by at most 1.

**Takeaway.** Always state the neighbouring relation **before** computing a sensitivity.

## 6. Report Noisy Max: Answering a Narrower Question Costs Less

**Problem.** There are $m$ **overlapping** counting queries, for example "how many have asthma / diabetes / cancer", and one person can have several conditions. Bob can then shift *all* $m$ counts at once, so the vector of counts has $\Delta f = m$. Releasing all of it needs $\text{Lap}(m/\varepsilon)$ noise, or equivalently costs $m\varepsilon$.

**Insight.** Often you only want to know *which* count is largest ("what is the most common condition?"), not the counts themselves.

**Algorithm.**

1. Add independent $\text{Lap}(1/\varepsilon)$ noise to each of the $m$ counts.
2. Release **only the index** of the largest noisy count.
3. Never release the noisy numbers.

The result is $(\varepsilon, 0)$-DP: the cost is $\varepsilon$, not $m\varepsilon$.

**Example (high).** True counts are asthma 120, diabetes 135, cancer 40, with $\varepsilon = 1$ (noise of scale 1). The gap between the top two is 15, far larger than the noise, so the output is "diabetes" almost every time. Utility is excellent because the question is coarse.

General lesson: **releasing less information lets you use less noise**.

## 7. The Gaussian Mechanism: When $\ell_2$ Beats $\ell_1$

### 7.1 What Changes

Noise is drawn from a normal distribution $\mathcal{N}(0, \sigma^2)$, and it is calibrated to the **$\ell_2$-sensitivity**:

$$
\Delta_2 f = \max_{\|x - y\|_1 = 1}\|f(x) - f(y)\|_2,
\qquad
\sigma = \frac{\Delta_2 f\,\sqrt{2\ln(1.25/\delta)}}{\varepsilon}
$$

This gives $(\varepsilon, \delta)$-DP for $0 < \varepsilon < 1$ and $0 < \delta < 1$. The $\sigma$ formula is the standard calibration, also shown in the main note. The report source only describes the mechanism qualitatively.

### 7.2 Why $\ell_2$ Can Be Much Smaller

Suppose one person changes each of $k$ coordinates by 1. Then $\ell_1 = k$ but $\ell_2 = \sqrt{k}$. The Euclidean length of a "spread-out" change is much shorter than its total sum. In general $\Delta_2 f$ can be smaller than $\Delta f$ by up to a factor $\sqrt{k}$.

**Numbers (high).** Take $k = 100$, so $\Delta f = 100$ and $\Delta_2 f = 10$. Use $\varepsilon = 0.5$ and $\delta = 10^{-5}$.

- Laplace: $b = 100/0.5 = 200$, so the standard deviation per coordinate is $200\sqrt2 \approx 283$.
- Gaussian: $\sigma = 10\cdot\sqrt{2\ln(125{,}000)}/0.5 \approx 97$.

Gaussian noise is about three times smaller here. The price is a small $\delta > 0$.

### 7.3 Why It Can Never Be Pure DP

The Laplace density decays like $e^{-|z|}$, so sliding it gives a *constant* bounded ratio. The Gaussian decays like $e^{-z^2}$, and the ratio between two shifted Gaussians grows without limit as you move into the tails. For rare, extreme outputs the $e^{\varepsilon}$ bound breaks, and $\delta$ is the probability mass of those "bad" outputs.

## 8. The Exponential Mechanism: Noise on the Choice, Not on the Number

### 8.1 The Problem: Cliffs

Some answers degrade smoothly under noise: "about 1,003 people have blue eyes" is still useful. Others fall off a cliff. Take an auction with secret bids {1.00€, 1.00€, 1.00€, 4.10€} and one posted price:

| Price | Buyers | Revenue |
|---|---|---|
| 1.00 | 4 | 4.00 |
| 1.10 | 1 | 1.10 |
| 2.00 | 1 | 2.00 |
| 4.10 | 1 | **4.10** (best) |
| 4.20 | 0 | 0.00 |

Adding 0.10€ of noise to the best price (4.10 to 4.20) wipes out all revenue. Adding noise to the *output number* is the wrong tool when the output is a **choice from a set**.

### 8.2 The Idea

1. List every candidate output $r \in \mathcal{R}$ (here, every price).
2. Score each one with a **utility function** $u(x, r)$ (here, revenue at price $r$).
3. Sample $r$ with probability

$$
\Pr[r] \propto \exp\!\left(\frac{\varepsilon\,u(x, r)}{2\Delta u}\right)
$$

This is a **"soft argmax"**: good options are exponentially more likely, bad options are still possible, and the output is always a *valid* candidate, never a nonsense price. It also works for non-numeric outputs such as labels, words or routes. The guarantee is $(\varepsilon, 0)$-DP.

### 8.3 Utility Sensitivity and the Price Cap

$$
\Delta u = \max_{r}\ \max_{x \sim y}|u(x, r) - u(y, r)|
$$

Fix a price $r$ and add or remove one buyer. That buyer either buys, which changes revenue by $r$, or does not, which changes it by 0. So the sensitivity at price $r$ is $r$ itself, and the global $\Delta u$ is the **largest allowed price**. Without a cap it would be infinite, so **the curator must cap the price** (4.20€ in the lecture). This is the same clipping lesson as Section 3.

### 8.4 Why the Factor 2?

Bob changes the utility of each option by at most $\Delta u$. That affects the probability twice: once in the option's own weight (the numerator) and once in the normalizing sum over all options (the denominator). Each part can move by $e^{\varepsilon/2}$, and together they give $e^{\varepsilon}$.

### 8.5 How Strong Is the Preference? (high)

With $\varepsilon = 1$ and $\Delta u = 4.2$, compare weights:

- best price 4.10 vs worthless 4.20: $\exp(4.1/8.4) \approx 1.63$ times more likely;
- 4.10 vs 1.10: $\exp(3.0/8.4) \approx 1.43$ times more likely.

With only four bidders the mechanism is close to uniform. One bid is a huge share of the data, so DP *must* hide it. The exponential mechanism shines when the utility gap between good and bad options is large compared with $\Delta u/\varepsilon$, which typically means many participants.

## 9. Composition and the Sparse Vector Technique

### 9.1 The Budget Is a Wallet

**Sequential composition**: running mechanisms with budgets $\varepsilon_1, \ldots, \varepsilon_n$ on the same data costs $\varepsilon_1 + \cdots + \varepsilon_n$ in total. Every answered query spends money from the wallet. Answer hundreds of queries naively and the wallet is empty, or the noise is enormous.

### 9.2 The Scenario

A recommender looks for a film for Alice. For each candidate film it asks a fixed group of users with tastes similar to hers: *"Have roughly 50 of you liked this movie?"* Most films will get a "no". We only want the **first "yes"**.

### 9.3 AboveThreshold, Step by Step

```text
AboveThreshold(D, Q, T, eps):
    T_p = T + Lap(2/eps)          # noisy threshold, drawn ONCE
    for each query q_i in Q:
        v_i = Lap(4/eps)          # fresh noise for EACH query
        if q_i(D) + v_i >= T_p:
            output TOP            # "above": recommend this film
            halt
        else:
            output BOTTOM         # "below": keep scanning
```

Walk-through (high). Take $T = 50$ and $\varepsilon = 1$. The noisy threshold might come out at $T_p = 51.3$. Film 1 has 30 likes and noise $+2.1$, giving $32.1 < 51.3$: $\bot$. Film 2 has 44 likes and noise $-3.0$, giving $41 < 51.3$: $\bot$. Film 3 has 55 likes and noise $+0.8$, giving $55.8 \ge 51.3$: $\top$, recommend film 3 and stop.

**The surprising part.** The whole run is $\varepsilon$-DP **no matter how many $\bot$ answers came before the $\top$**. Sequential composition would charge for every query, but here only the single "above" spends real budget.

**Intuition.** A $\bot$ says very little: just "not above a threshold that is itself blurred". Because the threshold noise is shared across the whole stream, all the $\bot$ answers are explained by the same random draw, and they do not pile up separate leaks. The extra per-query noise ($\text{Lap}(4/\varepsilon)$, twice the threshold scale) is what pays for the one $\top$.

### 9.4 Who Is Being Protected?

**Not Alice.** She is the one receiving the recommendation. The protected people are the **users in her similarity group**. Say Bob is one of them. The probability of the entire output sequence ($\bot, \bot, \top$) changes by at most $e^{\varepsilon}$ whether Bob's record is included or removed. Alice cannot work out from her recommendation whether Bob liked film 3.

### 9.5 Variants

| Variant | What it outputs | Cost |
|---|---|---|
| AboveThreshold | the first $\top$, then stops | baseline noise |
| Sparse | up to $c$ $\top$ answers | larger noise scales, growing with $c$ |
| NumericSparse | up to $c$ $\top$ answers **plus their noisy values** | larger still, since part of the budget pays for the values |

More output means more noise. That is the privacy-utility trade-off again.

## 10. Which Mechanism Should I Use?

1. **Is the answer a number or a vector of numbers?**
   - Low-dimensional, or $\ell_1$-sensitivity is small: **Laplace**, for pure DP.
   - High-dimensional, with $\ell_2 \ll \ell_1$, and a tiny $\delta$ is acceptable: **Gaussian**.
2. **Do you only need *which* of several counts is the largest?** Use **Report Noisy Max**.
3. **Is the answer a choice from a set (price, threshold, label) where small changes can be catastrophic?** Use the **exponential mechanism**, and cap the utility's sensitivity.
4. **Is there a long stream of yes/no threshold questions where only a few "yes" answers matter?** Use the **sparse vector technique** (AboveThreshold, Sparse, NumericSparse).
5. **In every case:** fix the neighbouring relation, compute the sensitivity, clip unbounded values, and track the total budget across queries.

## 11. Self-Check Questions

1. *Why does a histogram have sensitivity 1 and not the number of bins?* The bins are disjoint, so one person sits in exactly one bin. Under add/remove that bin changes by 1 and the others stay the same.
2. *When does a histogram's sensitivity become 2?* When neighbours may *change* one record: the record leaves one bin and enters another.
3. *Where does the $\ln(k/\delta)$ in the Laplace accuracy bound come from?* Each coordinate is given a failure probability of $\delta/k$, and the union bound over $k$ coordinates adds up to $\delta$.
4. *Why does Report Noisy Max release only the index?* Releasing all $m$ overlapping counts has sensitivity $m$. The index alone can be released at cost $\varepsilon$.
5. *Why can't the Gaussian mechanism achieve $\delta = 0$?* The ratio between two shifted Gaussian densities is unbounded in the tails.
6. *Why must the auction price be capped?* The revenue sensitivity at price $r$ equals $r$, so without a maximum price $\Delta u$ is infinite.
7. *What does the 2 in $\exp(\varepsilon u / 2\Delta u)$ pay for?* Bob's influence on both the numerator and the normalizing constant.
8. *In AboveThreshold, why doesn't the cost grow with the number of $\bot$ answers?* The noisy threshold is drawn once and the $\bot$ answers reveal almost nothing, so only the halting $\top$ consumes budget.
9. *Whom does the sparse vector technique protect in the film example?* The users in Alice's similarity group, such as Bob, not Alice herself.

## Related

- [[Differential Privacy Mechanisms]] - formal Part II reference: full Laplace proof, the auction utility and sensitivity tables, exponential-mechanism accuracy bound, slide typo corrections
- [[Recommender Systems]] - the similarity-group recommender behind the sparse vector example
- [[Privacy Evaluation Metrics]] - the privacy-utility trade-off that the accuracy bounds here make quantitative

## Sources

- [[DP Mechanisms Report]] (AY 2026/2027)
