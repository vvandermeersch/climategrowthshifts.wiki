

## Model Overview

This model estimates tree growth as a function of the focal tree basal area and competition from neighbouring species. Competition is weighted by phylogenetic similarity between the focal tree and its neighbours. The model is implemented in Stan, and posterior distributions are obtained via Bayesian inference.

---

# Data Inputs

| Variable | Description |
|---|---|
| $N_{\text{obs}}$ | number of observations |
| $S$ | number of species |
| $y$ | ring width observations |
| $N_{\text{neighbors}}$ | total number of neighbors |
| $\mathrm{tree\_sp}$| species of focal tree |
| $\mathrm{tree\_N\_neighbs}$ | number of neighbors for each tree |
| $\text{tree\_start\_idxs}$ | starting indices of neighbors |
| $\text{tree\_end\_idxs}$ | ending indices of neighbors |
| $\text{neighbor\_BA}$ | basal area of neighbors |
| $\text{neighbor\_sp}$ | species of neighbors |
| $BA_0$ | baseline basal area for neighbors |
| $\Sigma$ | species trait covariance matrix |

---

# Parameter Definitions

| Parameter | Meaning |
|---|---|
| $\mu$ | base growth mean |
| $\text{base\_var}$ | base growth variance |
| $\alpha$ | effect of neighbor basal area |
| $\beta_1$ | slope of competition on growth |
| $\beta_2$ | factor of trait distance in phylogenetic term |
| $\text{traits}$ | latent species traits |
| $\kappa$ | effect of phylogenetic competition at no trait distance |

---

# Model Constants

| Constant | Meaning |
|---|---|
| $bf_0$ | reference basal area constant (2) |
| $BA_{\text{compet0}}$ | baseline competition constant (16) |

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
C_i = \beta (B_i - BA_{\text{compet0}})
$$

where the phylogenetically weighted basal area of neighbours is

$$
B_i = \sum_{t=1}^{N_i} b_{it} \cdot (corr_{it})^k
$$

---

# Expected Log Growth of Focal Tree $i$

$$
\mu_i = \log(y_0) + A_i - C_i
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
k \sim \text{Beta}(2, 2)
$$

$$
r \sim \text{Beta}(4, 2)
$$

$$
\beta \sim \text{Normal}\left(0, \frac{\log(1.1)}{2.57}\right)
$$

---

# Likelihood

For each focal tree $i$:

$$
\log(y_i) \sim \text{Normal}(\mu_i, \sigma)
$$

---

# Full Model

The log-likelihood function (target) is the sum of the likelihoods for each observation:

$$
\text{target} = \sum_{i=1}^{N_{\text{obs}}} \left[ \log \left( \mathcal{N}\left( y_i | \mu_{\text{tree\_sp}[i]} + \log(\text{totalcomp}_i), \text{base\_var}_{\text{tree\_sp}[i]} \right) \right) \right]
$$