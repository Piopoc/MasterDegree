---
type: course-note
date: 2026-11-30
tags:
  - course
  - ppia
  - differential-privacy
  - local-differential-privacy
  - rappor
  - count-mean-sketch
course: "[[Privacy Preserving Information Access]]"
sources:
  - "[[Differential_Privacy3.pdf]]"
ai-first: true
---

## For Future Agent

Study note for the [[Privacy Preserving Information Access]] course covering **Differential Privacy, Part III**: how DP is deployed in practice. Contents: central vs local DP, the homework-2 requirements, Google **RAPPOR** (cohorts, Bloom filter, memoized permanent randomized response, instantaneous randomized response, $\varepsilon = 2h\ln\frac{1-f/2}{f/2}$, the $t_{ij}$ decoding formula, the candidate-string limitation), Apple **Count Mean Sketch** and **Sequence Fragment Puzzle**, Microsoft's **1-bit LDP mean estimator**, and the **US Census Bureau** deployment (19.61-DP composition, the small-population debate, the June 2026 policy change away from noise infusion). Created 2026-11-30 from the 38-slide deck, read in full and archived as `raw/Differential_Privacy3.pdf` (the original PDF, not a markdown export). The formulas were checked algebraically, and the RAPPOR and Microsoft estimators were also checked by simulation. Worked examples not in the slides are marked (high). Builds on [[Differential Privacy Foundations]] (randomized response, composition) and [[Differential Privacy Mechanisms]] (Laplace, sensitivity).

## 1. Central vs Local DP

Most techniques of Parts I-II are **central DP**: a centralised entity (a server) holds all the data and privatizes it before releasing it. The limitation: users must hand their raw information to that server and trust it.

**Local DP (LDP)**: each user applies a DP mechanism **on their own device** and sends only the privatized value; the server just **aggregates** the noisy reports.

| | Central DP | Local DP |
|---|---|---|
| Who sees raw data | a trusted curator (server) | nobody but the user |
| Where noise is added | once, on the final answer | on every user's report, before sending |
| Server's job | compute and privatize | aggregate and debias |
| Accuracy | high (noise added once) | lower (error grows like $\sqrt{n}$) |
| Examples | Laplace, exponential, sparse vector, US Census | randomized response, RAPPOR, Apple CMS, Microsoft 1-bit |

Randomized response (the coin toss of Part I) was already a local mechanism; the Part II comparison (std. 100 people vs 1.3 people on $n = 10{,}000$) is exactly the price of locality (high).

**Who uses DP?** Google, Apple, Microsoft and the US Census Bureau, each detailed below.

### Homework 2 Requirements (course logistics)

For the full grade: the presentation is **timed** (penalty above **7 minutes**, rehearse it), and you must **implement something you do not already have code for** (sparse / numeric sparse, RAPPOR, Apple CMS, Microsoft LDP, DP-SGD) **or** apply the analyses to a realistic scenario (e.g. fitting a linear or logistic model).

## 2. Google RAPPOR

RAPPOR is "vaguely based on the coin toss" and is used by Google to collect statistics from **Chrome** (e.g. the most popular homepage).

**Cohorts.** Users are randomly clustered into cohorts, each with its own hash functions, to reduce collisions. Not strictly necessary: a single cohort works but gives less accurate results.

### 2.1 The Three Client-Side Phases

1. **Encode** the value $v$ into a bit vector $B$ of size $k$ with a **Bloom filter** of $h$ hash functions (each hash sets one bit). Slide figure: "The number 68" sets 4 signal bits out of 256.
2. **Permanent randomized response**, **memoized**:

$$
B'_i = \begin{cases} 1 & \text{with probability } \tfrac{1}{2}f \\ 0 & \text{with probability } \tfrac{1}{2}f \\ B_i & \text{with probability } 1 - f \end{cases}
$$

   "Almost exactly the coin toss"; $f$ is user-tunable. $B'$ is computed **once** and reused every time $v$ must be reported (figure: 69 bits on).

3. **Instantaneous randomized response**, fresh at every report:

$$
P(S_i = 1) = \begin{cases} q & \text{if } B'_i = 1 \\ p & \text{if } B'_i = 0 \end{cases}
$$

   $p$ and $q$ tune the accuracy/privacy trade-off. $S$ is sent to the server (figure: 145 bits on).

**Why memoize: the averaging attack.** If phase 2 were redrawn at every report, an observer collecting many reports of the same value could average them, cancel the noise and recover $B$. With $B'$ fixed, averaging converges to $B'$, which is already randomized. This is sequential composition seen from the attacker's side: every fresh report would spend more $\varepsilon$ (high).

### 2.2 Privacy Guarantee

$$
\varepsilon = 2h \ln\left(\frac{1 - \frac{1}{2}f}{\frac{1}{2}f}\right)
$$

Derivation (high): per bit, $\Pr[B'_i = 1 \mid B_i = 1] / \Pr[B'_i = 1 \mid B_i = 0] = (1 - f/2)/(f/2)$. Changing $v$ to $v'$ flips at most $2h$ bits of $B$ ($h$ off, $h$ on), and the per-bit ratios multiply.

| $h$ | $f$ | per-bit ratio | $\varepsilon$ |
|---|---|---|---|
| 1 | 0.5 | 3 | $2\ln 3 \approx 2.20$ |
| 2 | 0.5 | 3 | $4\ln 3 \approx 4.39$ |
| 4 | 0.5 | 3 | $\approx 8.79$ |
| 2 | 0.25 | 7 | $4\ln 7 \approx 7.78$ |

More hash functions mean more bits depend on $v$, which weakens the guarantee. Less randomization (smaller $f$) does the same (high).

### 2.3 Server-Side Decoding

A single report reveals nothing certain about a bit, but the **number** of users whose bit is truly 1 can be estimated, as with the true YES of the coin toss:

$$
t_{ij} = \frac{c_{ij} - \left(p + \tfrac{1}{2}fq - \tfrac{1}{2}fp\right) N_j}{(1 - f)(q - p)}
$$

where $c_{ij}$ is the number of times bit $i$ is set to 1 in the reports of cohort $j$, and $N_j$ is the number of reports received from cohort $j$.

Derivation (high): $\Pr[S_i = 1 \mid B_i = 1] = p + (q - p)(1 - f/2)$ and $\Pr[S_i = 1 \mid B_i = 0] = p + (q - p) f/2$, so $E[c] = N\left(p + \tfrac{1}{2}f(q - p)\right) + t(1 - f)(q - p)$; solving for $t$ gives the formula.

**Worked example (high).** $N = 10{,}000$, $f = 0.5$, $p = 0.5$, $q = 0.75$, bit 31 is on in $c = 6{,}000$ reports. Offset $= 0.5 + 0.1875 - 0.125 = 0.5625$; denominator $= 0.5 \cdot 0.25 = 0.125$; $t = (6{,}000 - 5{,}625)/0.125 = 3{,}000$. A simulation of 10,000 users with 3,000 true ones gave an estimate of 2,968.

**Link to the coin toss (high).** With no instantaneous step ($q = 1$, $p = 0$) and $f = \frac{1}{2}$: offset $\frac{1}{4}$, denominator $\frac{1}{2}$, so $t/N = 2(c/N) - \frac{1}{2}$, exactly the $p = 2Y - \frac{1}{2}$ of Part I.

**From bits to strings.** The estimated bit frequencies feed a **linear model** (as in the coin toss) that returns the (perturbed) frequency of a set of **candidate strings**, since each candidate's Bloom bits are known. Slide examples: popularity of candidate Chrome homepages ("google.com", "bing.com", ...); given the name of a known malicious binary, Google "discovered" it was the **8th most common process** on Windows machines (stated).

**Limitation.** RAPPOR needs a **list of candidate strings**: it cannot discover new words unless you guess them.

## 3. Apple Count Mean Sketch (CMS)

### 3.1 Client Side

1. Randomly select a hash function from $\{h_1, \ldots, h_n\}$, say $h_3$.
2. Hash the string: $h_3(\text{www.example.com}) = 31$.
3. Build a vector $B$ of zeros except position 31 (one-hot, length $m$).
4. Flip each element of $B$ with probability $\dfrac{1}{e^{\varepsilon/2} + 1}$.
5. Send $[B, 3]$: the noisy vector and the hash index.

**Why $\varepsilon/2$ (high).** Two different strings give one-hot vectors that differ in **two** positions; each position contributes a factor $e^{\varepsilon/2}$, so the total ratio is $e^{\varepsilon}$.

### 3.2 Server Side

1. Build a matrix $M$ of size $h \times m$ ($h$ hash functions, $m$ = length of $B$).
2. Add each received $B$ to row $i$, the index of its sampled hash function.
3. **Debias** $M$: a fraction $\frac{1}{e^{\varepsilon/2} + 1}$ of the original ones arrive as zeros and vice versa, as in the coin toss.
4. Frequency of www.example.com = average over all $i$ of $M[i, h_i(\text{www.example.com})]$.

**Worked debiasing (high).** $\varepsilon = 2\ln 3$ gives flip probability $\varphi = 1/4$. A row received $n = 1{,}000$ vectors and cell 31 holds 400 ones. With $T$ true ones, $400 = T(1 - \varphi) + (n - T)\varphi$, so $T = (400 - 250)/(1 - 0.5) = 300$. Averaging over rows dilutes **hash collisions**, because different hash functions collide on different strings (medium: the slides do not detail the collision correction).

**Limitation ("Cool, but..."):** to read a frequency you must compute $h_i(\text{string})$, so you **still need to know the string** you are looking for. Same limit as RAPPOR.

## 4. Apple Sequence Fragment Puzzle (SFP)

Goal: discover **previously unseen strings**. For www.example.com the client sends:

1. the **CMS privatization of the whole string**, e.g. $[1011\ldots1010,\ 29]$;
2. a **randomly sampled substring** of fixed length starting at fixed indexes, e.g. the 2nd substring of length 4, `exam`, **concatenated with an 8-bit hash of the whole string** (`exam` + `0010110`), then CMS-privatized, e.g. $[0110\ldots1100,\ 54]$;
3. the **index** of the sampled substring, e.g. 2.

Everything is sent to the server.

| Index | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Fragment | `www.` | `exam` | `ple.` | `com` |
| + 8-bit hash | 0010110 | 0010110 | 0010110 | 0010110 |

(Table is a worked illustration, high.)

**Server side.**

1. Enumerate **all** possible 4-character substrings (easy). With 37 symbols (a-z, 0-9, ".") that is $37^4 \approx 1.87$ million, times 256 hash values $\approx 480$ million (fragment, hash) pairs to query in the sketch (high).
2. Concatenate each with the small hash and count the most frequent pairs **at each considered index**.
3. **Combine** frequent fragments that share the **same small hash** to reconstruct new strings: `www.`@1 + `exam`@2 + `ple.`@3 + `com`@4, all with hash 0010110, give www.example.com.

The small hash is the **glue** telling which fragments belong to the same word; being only 8 bits it reveals very little, but collisions can create false combinations, which the whole-string sketch from point 1 can be used to check (high, inferred from what the client sends).

## 5. Microsoft Low-Communication LDP

Goal: the **mean time** spent by **all** users on an application.

- Naive: each user sends their time and the server averages it. **Obviously, you cannot.**
- Local Laplace: each user sends time $+ \text{Lap}(\Delta f / \varepsilon)$. Sensitivity = the **maximum time $m$** (how much the function changes if I do not participate). Encoding needs $\log_2 m$ bits; with $m = 1440$ minutes, about 11 bits (high). "Not that small... can we do better?"

**One bit per user.** With $X_i \in [0, m]$ the user's time, send a single bit $Y_i$ with

$$
P(Y_i = 1) = \frac{1}{e^{\varepsilon} + 1} + \frac{X_i}{m} \cdot \frac{e^{\varepsilon} - 1}{e^{\varepsilon} + 1}
$$

and estimate the mean as

$$
\hat{\mu} = \frac{m}{n} \sum_i \frac{Y_i (e^{\varepsilon} + 1) - 1}{e^{\varepsilon} - 1}
$$

**It works** (unbiased): substituting $E[Y_i]$ gives $E[Y_i](e^{\varepsilon} + 1) - 1 = \frac{X_i}{m}(e^{\varepsilon} - 1)$, so $E[\hat{\mu}] = \frac{1}{n}\sum_i X_i$. "A single (almost) random bit and still you are able to extract useful information."

**It is $\varepsilon$-LDP (high).** $P(Y_i = 1)$ ranges from $\frac{1}{e^{\varepsilon} + 1}$ ($X_i = 0$) to $\frac{e^{\varepsilon}}{e^{\varepsilon} + 1}$ ($X_i = m$), so for any two inputs the ratio of probabilities of either output is at most $e^{\varepsilon}$.

**Worked example (high).** $\varepsilon = \ln 3$ ($e^{\varepsilon} = 3$), $m = 60$: $P(Y = 1) = \frac{1}{4} + \frac{X}{120}$. Each user's term in $\hat{\mu}$ is $+90$ if $Y = 1$ or $-30$ if $Y = 0$. For $X = 30$: $P = 0.5$, expected term $0.5 \cdot 90 - 0.5 \cdot 30 = 30$. For $X = 45$: $P = 0.625$, expected term $45$. A simulation with 100,000 users (true mean 30.04) estimated 30.21. Individually meaningless terms, correct average.

## 6. US Census Bureau

- Uses a **composition** of two DP approaches: persons files ($\varepsilon = 17.14$) and housing data ($\varepsilon = 2.47$), so the mechanism is **19.61-DP** (sequential composition).
- Noise is applied to population counts: **state totals are left invariant**, statistics at lower levels (counties, cities, census blocks) are perturbed. This introduces **much variance at lower levels** ("remember the composition problem?").
- It prompted a debate in the US Congress. The National Congress of American Indians noted that the noise could substantially degrade statistics for small populations in remote areas, including tribal nations. Open question: how much usability to trade for confidentiality when **both are legal requirements**.
- Further reading cited by the slides: the NCSL explainer listed under Sources.
- **June 2026 policy change:** Commerce Department Administrative Order **DAO 216-26 prohibits noise infusion** for covered future statistical products; the Census Bureau says it will use **generalization/coarsening and suppression** instead (stated). Those are the classical techniques of [[Macrodata Protection]] and [[k-Anonymity]].

**Scale of $\varepsilon$ (high).** $e^{19.61} \approx 3.3 \times 10^{8}$, far outside the typical 0.1-5 range of Part I ($e^{5} \approx 148$); only the housing component ($e^{2.47} \approx 12$) sits in that range.

## 7. Summary

| Who | System | Model | Key idea | Limitation |
|---|---|---|---|---|
| Google | RAPPOR | local | Bloom filter + memoized permanent RR + instantaneous RR | needs candidate strings |
| Apple | Count Mean Sketch | local | one random hash, one-hot vector, flip with $1/(e^{\varepsilon/2}+1)$, sketch matrix | must know the string to query |
| Apple | Sequence Fragment Puzzle | local | fragments + 8-bit hash glue, discovers new strings | needs many users; small-hash collisions |
| Microsoft | 1-bit LDP | local | one bit with probability linear in $X_i$, unbiased estimator | high variance with few users |
| US Census | 2020 deployment | central | composition 17.14 + 2.47 = 19.61 | very large $\varepsilon$, noisy small areas; noise prohibited from 2026 |

Exam hooks:

- Central vs local DP: who must be trusted, where noise goes, accuracy cost.
- RAPPOR: the three phases with formulas, why $B'$ is memoized (averaging attack), $\varepsilon = 2h\ln\frac{1-f/2}{f/2}$ and why the factor $2h$, the $t_{ij}$ estimator and its coin-toss special case, the candidate-string limit.
- CMS: client steps, why $\varepsilon/2$, server matrix and debiasing, why it still needs the string.
- SFP: what the client sends (whole-string CMS, fragment + 8-bit hash CMS, index), how the server reconstructs strings.
- Microsoft: sensitivity $m$ and $\log_2 m$ bits for the naive approach, the 1-bit probability, the estimator and its unbiasedness proof.
- Census: 19.61 by composition, variance at low geographic levels, small-population debate, June 2026 switch to generalization and suppression.

## 8. Source Notes

- Slide 18 says a fraction $\frac{1}{e^{\varepsilon/2}+1}$ "of the original ones are transmitted as zeros, and vice-versa"; the repeated slide 19 rewords it as "of the ones you have received were in fact zeros". The debiasing above uses the first, precise form (flip probability per bit).
- The CMS slides write the matrix both as $h \times m$ and with hash family $\{h_1, \ldots, h_n\}$; $h$ and $n$ denote the same number of hash functions.
- The SFP figure labels the small hash "8-bit" but prints a 7-digit string (`0010110`); kept as shown.

## Related

- [[Differential Privacy Mechanisms]] - Part II: sensitivity and the Laplace mechanism reused in the naive Microsoft approach
- [[Differential Privacy Mechanisms - Explained]] - intuition-first Part II companion
- [[Recommender Systems]] - DP-friendly aggregate statistics in information access systems

## Sources

- [[Differential_Privacy3.pdf]] - G. Faggioli, *Differential Privacy: Part III*, PPIA slides, 38 pages (AY 2026/2027)
- NCSL, *Differential Privacy for Census Data Explained* - https://www.ncsl.org/research/redistricting/differential-privacy-for-census-data-explained.aspx (cited by the slides)
