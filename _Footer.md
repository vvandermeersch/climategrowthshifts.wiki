# Bayesian Competition Model

## Model Overview

This model estimates tree growth as a function of the focal tree basal area and competition from neighbouring species. Competition is weighted by phylogenetic similarity between the focal tree and its neighbours. The model is implemented in Stan and posterior distributions are obtained via Bayesian inference.

---

# Likelihood

For each focal tree $i$:

$$
\log(y_i) \sim \text{Normal}(\mu_i, \sigma)
$$

where the expected log-growth is

$$
\mu_i = \log(y_0) + A_i - C_i
$$

---

# Resource Availability

The available resources for focal tree $i$ are modeled as

$$
A_i = r \cdot (bf_i - bf_0)
$$

where $bf_i$ is the basal area of the focal tree.

---

# Competition Term

Competition from neighbouring species is calculated as

$$
C_i = \beta (B_i - BA_{compet0})
$$

where the phylogenetically weighted basal area of neighbours is

$$
B_i = \sum_{t=1}^{N_i} b_{it} \cdot (corr_{it})^k
$$

---

# Priors

The model uses the following prior distributions:

$$
\sigma \sim \text{Normal}\left(0, \frac{0.095}{2.57}\right)
$$

$$
y_0 \sim \text{Normal}\left(0, \frac{10}{2.57}\right)
$$

$$
k \sim \text{Beta}(2,2)
$$

$$
r \sim \text{Beta}(4,2)
$$

$$
\beta \sim \text{Normal}\left(0,\frac{\log(1.1)}{2.57}\right)
$$

---

# Parameter Definitions

| Parameter | Meaning |
|---|---|
| $y_i$ | observed annual growth of focal tree $i$ (mm) |
| $\mu_i$ | expected log growth of focal tree $i$ |
| $\sigma$ | standard deviation of log growth |
| $y_0$ | baseline growth rate |
| $bf_i$ | basal area of focal tree $i$ |
| $bf_0$ | reference basal area constant (2) |
| $r$ | scaling factor controlling effect of focal tree basal area |
| $b_{it}$ | basal area of neighbouring species $t$ around focal tree $i$ |
| $corr_{it}$ | phylogenetic correlation between focal tree $i$ and neighbour $t$ |
| $k$ | exponent controlling how strongly phylogenetic similarity affects competition |
| $B_i$ | phylogenetically weighted neighbour basal area |
| $\beta$ | strength of competition effect |
| $BA_{compet0}$ | baseline competition constant (16) |
| $N_i$ | number of neighbouring species around focal tree $i$ |

---

# Data Inputs

| Variable | Description |
|---|---|
| $N_f$ | number of focal trees |
| $N_i$ | number of neighbouring species around focal tree $i$ |
| $b_{it}$ | basal area of neighbour species |
| $corr_{it}$ | correlation between focal tree and neighbour |
| $bf_i$ | basal area of focal tree |
| $y_i$ | observed tree growth |