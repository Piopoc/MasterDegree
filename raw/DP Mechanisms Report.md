# Differential Privacy Mechanisms and Sensitivity Frameworks

This technical report provides a detailed examination of differential privacy mechanisms, sensitivity metrics, noise distributions, and composition algorithms based on lecture material from the University of Padua.

## 1. Academic Context and Operational Scope

The lecture material forms part of the Master Degree programs in Cybersecurity, Computer Engineering, and International Cybersecurity and Cyberintelligence at the University of Padua (Academic Year 2026/2027). Prepared by Guglielmo Faggioli at the Intelligent Interactive Information Access (IIIA) Hub within the Department of Information Engineering, the document covers foundational and advanced differential privacy mechanisms.

The core objective of these mechanisms is to enable privacy-preserving information access. Systems must allow statistical data collection while protecting the privacy of individual participants.

## 2. Randomized Response Mechanism

The randomized response technique serves as a baseline differentially private algorithm. Originally developed for social science surveys, the algorithm uses a coin-toss procedure to introduce controlled randomness into individual answers.

### 2.1 Algorithmic Procedure

When a participant responds to a sensitive binary question ("YES" or "NO"), the procedure operates as follows:

1. The participant flips a fair coin.
2. If the result is **tail**, the participant answers truthfully.
3. If the result is **head**, the participant flips the coin a second time:
    - If the second flip is **tail**, the participant answers **YES**.
    - If the second flip is **head**, the participant answers **NO**.

### 2.2 Privacy Loss Calculation

The privacy loss quantifies how much an observer can learn about the true status T of a participant from the reported response R.

For a true status T = \text{YES} versus T = \text{NO}, the probability of reporting response R = \text{YES} is:

- \operatorname{Pr}[R = \text{YES} \mid T = \text{YES}] = \frac{1}{2} + \left(\frac{1}{2} \times \frac{1}{2}\right) = \frac{3}{4}
- \operatorname{Pr}[R = \text{YES} \mid T = \text{NO}] = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}

The ratio of these conditional probabilities measures the privacy bound:

\frac{\operatorname{Pr}_x(Y)}{\operatorname{Pr}_y(Y)} = \frac{\operatorname{Pr}[R = \text{YES} \mid T = \text{YES}]}{\operatorname{Pr}[R = \text{YES} \mid T = \text{NO}]} = \frac{3/4}{1/4} = 3

Because \ln(3) \approx 1.0986, the randomized response procedure satisfies (\ln 3, 0)-differential privacy.

## 3. \ell_1-Sensitivity Framework

To extend privacy guarantees to queries returning functions or probability distributions, systems measure how much a single individual can alter the query output.

### 3.1 Definition of \ell_1-Sensitivity

For a query function f: \mathbb{N}^{|\mathcal{X}|} \to \mathbb{R}^k, the \ell_1-sensitivity \Delta f measures the maximum change in the output vector under the \ell_1-norm between any two neighbouring datasets x and y:

\Delta f = \max_{x,y \in \mathbb{N}^{|\mathcal{X}|}, \|x-y\|_1 = 1} \|f(x) - f(y)\|_1

### 3.2 Operational Assumptions

The sensitivity metric relies on two explicit system assumptions:

- **Dataset Adjacency**: Neighbouring datasets x and y differ by exactly one added or removed record (\|x-y\|_1 = 1).
- **Unique Attributes**: Each individual in the dataset contributes a unique value for the sensitive attribute.

The value of \Delta f defines the exact magnitude of noise needed to mask the presence or absence of any single record.

## 4. The Laplace Mechanism and Accuracy Bounds

The Laplace mechanism achieves pure differential privacy by adding calibrated noise from a Laplace distribution to numerical query results.

### 4.1 Mechanism Definition

For a function f: \mathbb{N}^{|\mathcal{X}|} \to \mathbb{R}^k, the Laplace mechanism \mathcal{M}_L perturbates the true output vector f(x) by adding independent noise terms:

\mathcal{M}_L(x, f, \varepsilon) = f(x) + (Y_1, Y_2, \dots, Y_k)

Each noise component Y_i is drawn independently from a zero-mean Laplace distribution \operatorname{Lap}\left(0, \frac{\Delta f}{\varepsilon}\right). The probability density function of the Laplace distribution \operatorname{Lap}(x \mid \mu, b) is:

\operatorname{Lap}(x \mid \mu, b) = \frac{1}{2b} \cdot \exp\left( -\frac{|x - \mu|}{b} \right)

where the scale parameter is b = \frac{\Delta f}{\varepsilon}. The Laplace mechanism satisfies (\varepsilon, 0)-differential privacy.

### 4.2 Error Bound and Accuracy Formula

The accuracy of the perturbed vector y = \mathcal{M}_L(x, f, \varepsilon) relative to the true vector f(x) is bounded probabilistically. For any error probability parameter \delta \in (0, 1], the maximum deviation across all k dimensions under the \ell_\infty-norm satisfies:

\operatorname{Pr}\left[ \|f(x) - y\|_\infty \ge \ln\left(\frac{k}{\delta}\right) \cdot \left(\frac{\Delta f}{\varepsilon}\right) \right] \le \delta

This formula determines the maximum perturbation magnitude required to guarantee correctness with confidence level 1 - \delta.

## 5. Counting Queries, Histograms, and Census Benchmark

Counting queries and histogram queries represent the most common statistical operations executed on microdata databases.

### 5.1 Sensitivity of Count and Histogram Queries

The sensitivity of a query depends directly on the definition of dataset adjacency:

|   |   |   |   |
|---|---|---|---|
|Query Type|Adjacency Definition|Query Sensitivity (\Delta f)|Calibrated Noise Distribution|
|**Count Query**|Add / Remove one record|\Delta f = 1|\operatorname{Lap}\left(\frac{1}{\varepsilon}\right)|
|**Histogram Query**|Add / Remove one record|\Delta f = 1|\operatorname{Lap}\left(\frac{1}{\varepsilon}\right) per bin|
|**Count Query**|Change one record|\Delta f = 1|\operatorname{Lap}\left(\frac{1}{\varepsilon}\right)|
|**Histogram Query**|Change one record|\Delta f = 2|\operatorname{Lap}\left(\frac{2}{\varepsilon}\right) per bin|

When dataset adjacency is defined by record modification, changing one record can decrease the count of one histogram bin by 1 while increasing the count of another bin by 1. This doubles the sensitivity to \Delta f = 2.

### 5.2 Benchmark Case Study: 2010 United States Census First Names

The lecture provides a concrete worked example based on the 2010 American Census dataset:

- **Dataset Size**: Over 300,000,000 participating individuals.
- **Target Query**: A histogram releasing counts for the top k = 10,000 first names (fixed in advance).
- **Privacy Guarantee**: (1, 0)-differentially private Laplace mechanism (\varepsilon = 1, \delta_0 = 0).
- **Target Confidence**: 95% confidence level, corresponding to error probability \delta = 0.05.
- **Sensitivity**: \Delta f = 1 under add/remove adjacency.

Using the Laplace accuracy formula:

\text{Error Bound} = \ln\left(\frac{k}{\delta}\right) \cdot \left(\frac{\Delta f}{\varepsilon}\right) = \ln\left(\frac{10000}{0.05}\right) \cdot \left(\frac{1}{1}\right) = \ln(200,000) \approx 12.206

With a probability of at least 95%, every single count among the 10,000 released name counts differs from its true count by at most approximately **12.21 people**.

## 6. Report Noisy Max Algorithm

When an analyst executes m overlapping count queries where a single individual can contribute to multiple query outcomes (such as selecting multiple medical conditions from a set), releasing all counts causes sensitivity to scale linearly (\Delta f = m).

### 6.1 Algorithmic Purpose and Mechanism

The **Report Noisy Max** algorithm addresses this issue when the analyst only needs to identify the query with the highest count, rather than retrieving all m numerical values.

1. Independent noise drawn from \operatorname{Lap}\left(\frac{1}{\varepsilon}\right) is added to each of the m query counts.
2. The algorithm identifies and returns only the **index** of the maximum noisy count.
3. The numerical counts themselves are strictly withheld.

### 6.2 Privacy Preservation

By withholding the numerical counts and releasing only the index of the winner, the mechanism maintains (\varepsilon, 0)-differential privacy. Releasing all noisy counts directly would expose privacy loss proportional to m \cdot \varepsilon.

## 7. Gaussian Noise Mechanism

The Gaussian mechanism provides an alternative noise generation process that uses the \ell_2-norm sensitivity of a function.

### 7.1 \ell_2-Sensitivity Definition

The \ell_2-sensitivity \Delta_2 f of a vector function f: \mathbb{N}^{|\mathcal{X}|} \to \mathbb{R}^k is:

\Delta_2 f = \max_{x,y \in \mathbb{N}^{|\mathcal{X}|}, \|x-y\|_1 = 1} \|f(x) - f(y)\|_2

### 7.2 Operational Characteristics and Trade-Offs

The Gaussian mechanism adds noise sampled from a normal distribution \mathcal{N}(0, \sigma^2).

- **Privacy Relaxation**: Unlike the Laplace mechanism, the Gaussian mechanism cannot achieve pure (\varepsilon, 0)-differential privacy. It requires relaxed (\varepsilon, \delta)-differential privacy with 0 < \varepsilon < 1 and 0 < \delta < 1.
- **Vector Query Advantage**: For high-dimensional query vectors of length k, the \ell_2-sensitivity can be smaller than the \ell_1-sensitivity by a factor of \sqrt{k}.
- **Accuracy Benefit**: When \Delta_2 f \ll \Delta f, Gaussian noise delivers higher output accuracy than Laplace noise for large vector queries.

## 8. The Exponential Mechanism and Utility-Based Selection

Standard noise mechanisms add numerical perturbations to query outputs. For non-numeric or discrete selection problems, adding numerical noise to a selection threshold can destroy query utility entirely.

### 8.1 The Auction Pricing Problem

Consider a digital auction selling an item to prospective buyers based on their secret bids.

- Buyers submit private bids: for example, \{1.00\text{€}, 1.00\text{€}, 1.00\text{€}, 4.10\text{€}\}.
- The curator sets a single item price r:
    - If price r = 1.00\text{€}, all 4 buyers purchase the item. Total revenue = 1.00 \times 4 = 4.00\text{€}.
    - If price r = 2.00\text{€}, only 1 buyer purchases the item. Total revenue = 2.00 \times 1 = 2.00\text{€}.
    - If price r = 4.10\text{€}, only 1 buyer purchases the item. Total revenue = 4.10 \times 1 = 4.10\text{€} (optimal revenue).
    - If price r = 4.20\text{€}, no buyers purchase the item. Total revenue = 4.20 \times 0 = 0.00\text{€}.

Small perturbations in prices cause catastrophic drops in revenue. Changing the price from 1.00\text{€} to 1.10\text{€} drops revenue from 4.00\text{€} to 1.10\text{€}. Perturbing from 4.10\text{€} to 4.20\text{€} drops revenue to zero.

### 8.2 Utility Function and Utility Sensitivity

The Exponential Mechanism defines a utility function u: \mathbb{N}^{|\mathcal{X}|} \times \mathcal{R} \to \mathbb{R} that maps a database x and a candidate output r \in \mathcal{R} to a real-valued utility score u(x, r).

The utility sensitivity \Delta u is defined as:

\Delta u = \max_{r \in \mathcal{R}} \max_{x,y \in \mathbb{N}^{|\mathcal{X}|}, \|x-y\|_1 = 1} |u(x, r) - u(y, r)|

In auction pricing, adding or removing one buyer changes total revenue for a fixed price r by either 0 or r. Therefore, the sensitivity equals the maximum allowed price r. To guarantee bounded global sensitivity, the system must cap the maximum allowable price.

### 8.3 Mechanism Probability Distribution

The Exponential Mechanism \mathcal{M}_E(x, u, \mathcal{R}) selects and outputs an element r \in \mathcal{R} with probability proportional to:

\operatorname{Pr}[r] \propto \exp\left( \frac{\varepsilon \cdot u(x, r)}{2 \Delta u} \right)

The mechanism preserves (\varepsilon, 0)-differential privacy while significantly reducing the probability of selecting candidate outcomes that produce low or zero utility.

## 9. Composition Principles and Sparse Vector Technique

When an application executes multiple differentially private mechanisms on the same database, privacy guarantees degrade predictably across successive queries.

### 9.1 Sequential Composition Law

If mechanisms \mathcal{M}_1, \mathcal{M}_2, \dots, \mathcal{M}_n provide \varepsilon_1, \varepsilon_2, \dots, \varepsilon_n differential privacy guarantees respectively, the combined process satisfies (\sum_{i=1}^n \varepsilon_i)-differential privacy. Every query issued against the database accumulates privacy loss.

### 9.2 Sparse Vector Technique: Above Threshold Algorithm

Consider a recommender system selecting movies for a user (Alice) by querying a cohort of users with similar tastes. The system streams queries of the form: _"Have roughly 50 similar users liked this movie?"_

Evaluating hundreds of candidate movies using standard composition would quickly consume the privacy budget. The **Above Threshold** algorithm evaluates a stream of queries Q against a dataset D and a threshold T, stopping after the first query exceeds the threshold:

```
Above-Threshold(D, Q, T, \varepsilon):
1. Let T_p = T + Lap(2 / \varepsilon)
2. For each query q_i in Q:
3.    Let v_i = Lap(4 / \varepsilon)
4.    If q_i(D) + v_i >= T_p:
5.        Output index i (or True signal)
6.        Break loop
7.    Else:
8.        Output \bot (below threshold)
```

### 9.3 Privacy Guarantees and Algorithm Variants

The Above Threshold algorithm protects users in the similarity cohort (such as Bob) by ensuring that the probability of any output sequence differs by at most a factor of e^\varepsilon.

Advanced variants extend this framework:

- **Sparse**: Allows outputting up to c above-threshold signals before stopping.
- **NumericSparse**: Allows outputting up to c above-threshold signals along with their noisy numerical values.

Outputting additional signals requires larger noise scale parameters, which increases perturbation error but preserves overall differential privacy.