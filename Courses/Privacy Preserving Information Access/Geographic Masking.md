---
type: course-note
date: 2026-12-11
tags:
  - course
  - ppia
  - geomasking
  - location-privacy
course: "[[Privacy Preserving Information Access]]"
sources:
  - "[[GEOMASKING.pdf]]"
ai-first: true
---

## For Future Agent

Study note for the [[Privacy Preserving Information Access]] course covering **geographic data privacy**: why point locations make identification almost trivial (John Snow's cholera map, geoproxy attack, reverse geocoding of the Katrina and Vienna victims), the three ways to publish geographic data (restrict, aggregate, modify), **geographic masking** by transformation or randomization (the five classical jittering methods), how much to displace, **spatial k-anonymity** (kNN variant) and **metric differential privacy** ($\varepsilon d_W$-privacy). Created 2026-12-11 from the GEOMASKING slide deck (G. Faggioli). Key points: geomasking lowers but does not remove re-identification risk; uniform sampling on a disk pushes points outward; displacement should be inversely proportional to population density; mDP makes indistinguishability decay with distance.

## 1. Why Geographic Data Matter

Geographic data are a key to discover patterns in consumer data, census data and medical data. A **Geographic Information System (GIS)** is a database specialised in geographic information; it is used to interpret and discover spatial patterns by building **overlays** and producing maps.

Two major use cases:

| Use case | Question | Privacy risk |
|---|---|---|
| **Geographic clustering** | How are records clustered in space? | A cluster plus a map reveals who lives inside it |
| **Tracking** | How does one individual move through space? | A trajectory is a quasi-identifier by itself (home, work, habits) |

### John Snow's cholera map

John Snow (1813-1858), the English physician considered the father of modern epidemiology, doubted the dominant **miasma** ("bad air") theory. He annotated cholera cases on a map of London: at the right scale a huge cluster appears around a specific spot, and once the water pumps are drawn on the map the cluster points at one pump (Broad Street). The pattern saved lives - that is the utility side.

The privacy side of the very same map:

1. everyone at the marked addresses had cholera (**sensitive** information);
2. they all drank from the same pump (**sensitive** information);
3. the exact address is shown, so we know almost exactly who they are (**identifying** information).

The modern parallel is COVID-19: a few hours after the location of "patient 1" became known, his name, lifestyle and job were public.

### Geoproxy attack

The attacker does not know the person's postal code, but knows the postal code of the **pharmacy** where a drug was bought. The drug reveals a likely disease, and people usually buy drugs near home, so the pharmacy location acts as a **proxy** for the residence.

## 2. Kinds of Geographic Data

| Granularity | Examples | Note |
|---|---|---|
| **Coarse** | state, jurisdiction (city/municipality), dialing codes, postal codes | Postal codes can still identify tiny areas: Alto Sermenza (CAP 13029, VC, Italy) has a total population of 160 |
| **Fine-grained** | exact street address | Equivalent to an identifier for a household |

- **Geocoding** - converting address information into a location on a map.
- **Reverse geocoding** - converting a position on a map into a street address. On the Snow map it gives "39 Broad Street" (today Broadwick Street).

Reverse geocoding is the practical weapon:

- from a **low-quality map** printed in the Baton Rouge *Advocate* (30 December), almost all the victims of hurricane Katrina could be located;
- from a published crime map of Vienna, **68%** of the probable victims were identifiable by name using free online reverse geocoding plus address and telephone directories (Kounadi et al., 2013).

The lesson: even a degraded picture of point data is enough, because the attacker only needs to land on the right building.

## 3. Publishing Geographic Data

The publisher must balance three needs:

1. the **need** to protect confidentiality;
2. the **desire** to preserve patterns in locations;
3. the **desire** to let others discover patterns that benefit the public.

Three options:

| Option | How | Weakness |
|---|---|---|
| **Restrict access** | Only authorised researchers see individual locations | No open release |
| **Aggregate** | Release counts per area, possibly with differential privacy to hide individual contributions | Useless for many spatial analyses, e.g. **cluster detection** |
| **Modify** | Alter the points to impair re-identification | Introduces error in the patterns |

The third option is geographic masking.

## 4. Geographic Masking

**Geographic masking** is the process of altering the coordinates of point location data to limit the risk of re-identification upon release. It does **not** remove the risk; it makes re-identification far more difficult. Two families exist.

### 4.1 Transformations

Deterministic geometric operations applied to all points: **rotation**, **scaling**, **translation**, or a combination.

Drawback shown on the slides with two maps of Italy (GDP per capita and labour productivity): side by side they suggest a correlation; once one of them is rotated/flipped, the correlation is no longer visible. Transformations preserve *internal* distances but destroy the relation with the real territory, so overlays with other layers (roads, pumps, other datasets) break. A known transformation can also be inverted from a few anchor points (speculation).

### 4.2 Randomization ("jittering")

Add random noise to each precise location. Each point $(x, y)$ is moved by an angle $\theta$ and a distance $r$:

$$x' = x + r\cos\theta, \qquad y' = y + r\sin\theta, \qquad \theta \sim U[0, 2\pi)$$

The five classical methods differ only in how $r$ is drawn.

| Method | Distance $r$ | Shape of the support | Strength | Weakness |
|---|---|---|---|---|
| **Random direction, fixed radius** | $r = R$ constant | circumference | Exact, known displacement | Attacker knows every point is exactly $R$ away: true location lies on a circle |
| **Random direction, random radius** (random perturbation within a circle) | uniform on a **disk** of radius $R$ | disk | Simple | Points end up mostly far from the centre (see below); can also land almost on the origin |
| **Random direction, Gaussian radius** (Gaussian displacement) | $r \sim$ Gaussian | unbounded, concentrated near the origin | Small displacements most likely, preserves patterns | Some points barely move |
| **Donut masking** | uniform on a **ring** $R_{\min} \le r \le R_{\max}$ | annulus | Guarantees a **minimum displacement** | Hard cut-offs |
| **Bimodal Gaussian displacement** | Gaussian distance, outside an inner circle | annulus with soft edges | Minimum displacement of donut + concentration of Gaussian | More parameters |

### Why "uniform on a disk" pushes points outward

Equal-area regions are equally likely, but there is more area far from the centre. If the point is uniform on a disk of radius $R$:

$$P(r \le \rho) = \frac{\pi\rho^2}{\pi R^2} = \frac{\rho^2}{R^2}, \qquad f(r) = \frac{2r}{R^2}$$

so $P(r \le R/2) = 1/4$: three points out of four end up in the outer half of the radius. The slide's picture (orange centre, yellow and cyan rings) makes the same point: the outer rings together are twice as likely as the centre. The fix the slide hints at ("does it ring a bell?") is to use a distribution that favours the centre - the **Gaussian** radius.

Implementation trap: drawing $r \sim U[0,R]$ is *not* uniform on the disk (it over-samples the centre). Uniform on the disk requires $r = R\sqrt{U}$ with $U \sim U[0,1]$.

### Worked example - donut masking

Donut with $R_{\min} = 100$ m and $R_{\max} = 500$ m, uniform on the ring:

$$P(r \le 300) = \frac{300^2 - 100^2}{500^2 - 100^2} = \frac{80\,000}{240\,000} = \frac13$$

Every record moves at least 100 m (the guaranteed minimum), and two thirds of them move more than 300 m.

## 5. How Much to Displace

No precise guideline exists. **Rule of thumb: the displacement should be inversely proportional to the population density** of the area.

- Moving a person by 100 m in an area with density 1 inhabitant/km$^2$ is useless: there is nobody else in that km$^2$.
- Large displacements in densely inhabited areas can completely hide the patterns.

Back-of-the-envelope version (medium, assumes uniform density $\rho$): a displacement $d$ hides the person among about $k \approx \rho\,\pi d^2$ people, so

$$d \approx \sqrt{\frac{k}{\pi \rho}}$$

For $k = 20$: with $\rho = 2000$ people/km$^2$, $d \approx \sqrt{20/(2000\pi)}$ km $\approx 56$ m; with $\rho = 1$ person/km$^2$, $d \approx \sqrt{20/\pi}$ km $\approx 2.5$ km.

## 6. Spatial k-Anonymity

**Spatial k-anonymity** extends classical [[k-Anonymity]] to masked locations: if a point is spatially $k$-anonymous, the probability of re-identifying it is at most $1/k$. It depends on the amount of displacement and on the local population density.

The common question behind every variant: *how many subjects are equally or more likely than the true one to be hidden at the masked location?* The most common measure is **nth nearest neighbour (kNN) spatial k-anonymity**:

- draw around the masked point the region of locations that could have produced it with the same displacement;
- count the potential origins (addresses, households) inside;
- in the slide example 6 points could have been hidden in the same position as the real one: **spatial 6-anonymity** for that point.

The spatial k-anonymity of the whole release is the **minimum** over all points - one isolated rural record determines the guarantee of the dataset, exactly like the smallest q-block in tabular k-anonymity.

## 7. Metric Differential Privacy

Standard DP can be too strict. [[Differential Privacy Foundations]] already relaxes $\varepsilon$-DP into $(\varepsilon,\delta)$-DP (fail with probability $\delta$). Metric DP relaxes it along a different axis: distance.

### Plain DP on locations

Given a finite set $W$ and $\varepsilon > 0$, a mechanism $M: W \to W$ satisfies $\varepsilon$-privacy if for all $w_1, w_2, w \in W$:

$$P[M(w_1) = w] \le e^{\varepsilon}\, P[M(w_2) = w]$$

Regardless of the distance between $w_1$ and $w_2$, both must be obfuscable into the same third point $w$ with similar probability: any point must be mapped onto any other point almost uniformly. For geography this destroys utility - a house in Padua must be about as likely to be reported in Palermo as a house in Palermo.

### $\varepsilon d_W$-privacy

Given a finite set $W$, a metric $d_W: W \times W \to \mathbb{R}$ and $\varepsilon > 0$, $M: W \to W$ satisfies $\varepsilon d_W$-privacy if for all $w_1, w_2, w \in W$:

$$P[M(w_1) = w] \le e^{\varepsilon\, d_W(w_1, w_2)}\, P[M(w_2) = w]$$

- **Close points** ($d_W$ small): the bound is near $1$, so they are almost indistinguishable and likely obfuscated into the same point.
- **Distant points**: the bound grows, so it is acceptable to obfuscate them differently.

Like DP, mDP is a **definition**, not an algorithm; many algorithms satisfy it.

### Instance: exponential mechanism with distance as (negative) utility

Take the [[Differential Privacy Mechanisms]] exponential mechanism with utility $u(x, w) = -d_W(x, w)$:

$$P[M(x) = w] = \frac{e^{-\varepsilon d_W(x,w)/2}}{\sum_{w' \in W} e^{-\varepsilon d_W(x,w')/2}}$$

By the triangle inequality $\lvert d_W(x_1,w) - d_W(x_2,w)\rvert \le d_W(x_1,x_2)$, so the numerator ratio is at most $e^{\varepsilon d_W(x_1,x_2)/2}$ and the normaliser ratio contributes another factor at most $e^{\varepsilon d_W(x_1,x_2)/2}$: the mechanism is $\varepsilon d_W$-private (high). Its continuous planar version, adding noise with density $\propto e^{-\varepsilon\,\lVert z\rVert}$, is known as the planar Laplace mechanism of geo-indistinguishability (medium).

### Worked example

$\varepsilon = 0.5$ per km. Two homes 1 km apart: any output is at most $e^{0.5} \approx 1.65$ times more likely for one than the other - strong protection inside the neighbourhood. Two homes 10 km apart: bound $e^{5} \approx 148$ - the mechanism may tell different towns apart, which is the intended utility.

## 8. Exam Hooks

- What does John Snow's map reveal about its residents (two sensitive facts + one identifying fact)?
- Define geoproxy attack and reverse geocoding; cite the Katrina and Vienna (68%) cases.
- Three publishing needs and three publishing options; why aggregation/DP counts kill cluster detection.
- Transformations vs randomization; the rotated-map drawback.
- List and sketch the five jittering methods; which ones guarantee a minimum displacement (donut, bimodal).
- Why uniform-on-disk concentrates points far from the origin ($f(r) = 2r/R^2$, $P(r \le R/2) = 1/4$).
- Rule of thumb: displacement inversely proportional to population density.
- Spatial k-anonymity, re-identification probability $1/k$, kNN measure, minimum over points.
- Plain DP vs $\varepsilon d_W$-privacy: write both inequalities and explain what the distance factor buys.

## Related

- [[k-Anonymity]] - tabular k-anonymity and q-blocks, generalised here to spatial k-anonymity
- [[Differential Privacy Foundations]] - $\varepsilon$-DP and $(\varepsilon,\delta)$-DP, the definitions that metric DP relaxes
- [[Differential Privacy Mechanisms]] - exponential mechanism used to build an mDP location obfuscator
- [[Microdata Masking and Synthetic Data]] - perturbative masking of tabular microdata, the non-spatial counterpart of jittering
- [[Microdata Disclosure Risks and Sanitization]] - identity and attribute disclosure, the threats geomasking addresses

## Sources

- [[GEOMASKING.pdf]] - G. Faggioli, *Geomasking*, PPIA slides, 52 pages (AY 2026/2027; the first title slide still reads AY 2025/2026)
- O. Kounadi, T. J. Lampoltshammer, M. Leitner, T. Heistracher, "Accuracy and privacy aspects in free online reverse geocoding services", Cartography and Geographic Information Science 40(2):140-153, 2013 (cited by the slides)
