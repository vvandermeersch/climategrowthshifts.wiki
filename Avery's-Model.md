

## Model Overview

This model estimates tree growth as a function of the focal tree basal area and competition from neighbouring species. Competition is weighted by phylogenetic similarity between the focal tree and its neighbours. The model is implemented in Stan, and posterior distributions are obtained via Bayesian inference.

---

# Model Specification

## Data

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

- $\alpha > 0$: effect of neighbor basal area  
- $\beta_1 > 0$: overall competition coefficient  
- $\beta_2$: trait-distance decay parameter  
- $\kappa$: maximum phylogenetic competition strength  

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

## Observation Model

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

---

## Interpretation

- Larger neighboring basal area decreases growth through $\alpha$  
- Similar trait values create stronger competition through $\kappa$ and $\beta_2$  
- Species differ in baseline growth and latent ecological traits