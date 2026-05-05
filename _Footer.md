# Keppa Model for Tree Competition

## Model Overview

This model estimates tree growth as a function of the focal tree basal area and competition from neighbouring species. Competition is weighted by phylogenetic similarity between the focal tree and its neighbours. The model is implemented in Stan and posterior distributions are obtained via Bayesian inference.

---
## Data Inputs

| Variable | Description |
|---|---|
| $N_f$ | number of focal trees |
| $N_i$ | number of neighbouring species around focal tree $i$ |
| $b_{it}$ | basal area of neighbour species |
| $corr_{it}$ | correlation between focal tree and neighbour |
| $bf_i$ | basal area of focal tree |
| $y_i$ | observed tree growth |

---

## Parameter Definitions

| Parameter | Meaning |
|---|---|
| $\sigma$ | standard deviation of log growth |
| $y_0$ | baseline growth rate |
| $r$ | scaling factor controlling effect of focal tree basal area |
| $k$ | exponent controlling how strongly phylogenetic similarity affects competition |
| $\beta$ | strength of competition effect |

---
## Model Constants

| Constant | Meaning |
|---|---|
| $bf_0$ | reference basal area constant (2) |
| $BA_{compet0}$ | baseline competition constant (16) |

--- 

## Resource Availability

The available resources for focal tree $i$ are modeled as

$$
A_i = r \cdot (bf_i - bf_0)
$$

where $bf_i$ is the basal area of the focal tree.

---

## Competition Term

Competition from neighbouring species is calculated as

$$
C_i = \beta (B_i - BA_{compet0})
$$

where the phylogenetically weighted basal area of neighbours is

$$
B_i = \sum_{t=1}^{N_i} b_{it} \cdot (corr_{it})^k
$$

---

## Expected Log Growth of Focal Tree $i$

$$
\mu_i = \log(y_0) + A_i - C_i
$$

---

## Priors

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

## Likelihood

For each focal tree $i$:

$$
\log(y_i) \sim \text{Normal}(\mu_i, \sigma)
$$

# Avery's Model

## Model Overview

This model estimates tree growth as a function of the focal tree basal area and competition from neighbouring species. Competition is weighted by phylogenetic similarity between the focal tree and its neighbours. The model is implemented in Stan, and posterior distributions are obtained via Bayesian inference.

---
## Data Input

- $Nobs$: number of focal tree observations  
- $S$: number of species  
- $N_{neighbors}$: total number of neighbor records  

For each focal tree $i = 1,\dots,Nobs$:

- $y_i$: observed ring width  
- $tree\_{sp_i}$: species identity of focal tree  
- $tree\_{N\_{neighbs_i}}$: number of neighbors of tree $i$  
- neighbor records for tree $i$ are stored from index $a_i$ to $b_i$, where:

$$
a_i = tree\_{startidxs_i}
$$

$$
b_i = tree\_{endidxs_i}
$$

For each neighbor $j = 1,\dots,N_{neighbors}$:

- $neighbor\_{BA_j}$: basal area of neighbor  
- $neighbor\_{sp_j}$: species identity of neighbor  

Other inputs:

- $BA0$: baseline basal area  
- $\Sigma$: species trait covariance matrix

---

## Transformed Data

Relative neighbor basal area:

$$
neighbor\_{relBA_j}= \frac{neighbor\_{BA_j}}{BA0}
$$

Cholesky factor:

$$
L = chol(\Sigma)
$$

so that:

$$
\Sigma = LL^T
$$

---

## Parameters

For each species $s = 1,\dots,S$:

- $\mu_s$: baseline log-growth mean  
- $base\_{var_s}$: lognormal scale parameter  
- $traits_s$: latent species trait  

Global parameters:

- $\alpha > 0$: effect of neighbor basal area in BA term
- $\beta_1 > 0$: overall competition effect 
- $\beta_2$: factor of trait distance in phylo competition
- $\kappa$: effect of phylogenetic competition when the trait distance is 0

---

## Priors

$$
\alpha \sim Normal(0,\ 0.1)
$$

$$
\beta_1 \sim Normal(1,\ 1)
$$

$$
\beta_2 \sim Normal(1,\ 1)
$$

$$
\kappa \sim Normal(0.1,\ 0.1)
$$

For each species $s$:

$$
\mu_s \sim Normal(0.7,\ 0.3)
$$

$$
base\_{var_s} \sim Normal(0.5,\ 0.3), \quad base\_{var_s} > 0
$$

Latent traits:

$$
traits \sim MVN(0,\Sigma)
$$

---

## Competition Model

For focal tree $i$, let neighbor set be:

$$
j = a_i,\dots,b_i
$$

### Basal Area Competition

For each neighbor $j$:

$$
BAcomp_{ij} = neighbor\_{relBA_j}^{-\alpha}
$$

Combined basal area effect:

$$
BAprod_i = \prod_{j=a_i}^{b_i} BAcomp_{ij}
$$

---

### Phylogenetic Competition

Trait distance:

$$
d_{ij} = |traits_{neighbor\_{sp_j}} - traits_{tree\_{sp_i}}|
$$

Competition term:

$$
phylocomp_{ij} = 1 - \kappa e^{-\beta_2 d_{ij}}
$$

Combined phylogenetic effect:

$$
PhyloProd_i = \prod_{j=a_i}^{b_i} phylocomp_{ij}
$$

---

### Total Competition Multiplier

$$
totalcomp_i = \beta_1 \cdot BAprod_i \cdot PhyloProd_i
$$

---

## Likelihood

Ring width is modeled as lognormal:

$$
y_i \sim LogNormal
\left(
\mu_{tree\_{sp_i}} + \log(totalcomp_i),\ base\_{var_{tree\_{sp_i}}}
\right)
$$

Equivalent form:

$$
\log y_i \sim Normal
\left(
\mu_{tree\_{sp_i}} + \log(totalcomp_i),\ base\_{var_{tree\_{sp_i}}}
\right)
$$
