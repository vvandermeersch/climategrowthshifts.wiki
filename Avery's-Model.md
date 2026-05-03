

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
| $\mathrm{tree\_{N\_neighbs}}$ | number of neighbors for each tree |
| $\mathrm{tree\_{start\_idxs}}$ | starting indices of neighbors |
| $\mathrm{tree\_{end\_idxs}}$ | ending indices of neighbors |
| $\mathrm{neighbor\_BA}$ | basal area of neighbors |
| $\mathrm{neighbor\_sp}$ | species of neighbors |
| $BA_0$ | baseline basal area for neighbors |
| $\Sigma$ | species trait covariance matrix |

---

# Transformed Data

$$
L = \text{chol}(\Sigma)
$$

$$
\mathrm{neighbor\_relBA} = \frac{\mathrm{neighbor\_BA}}{BA_0}
$$
---

# Parameter Definitions

| Parameter | Meaning |
|---|---|
| $\mu$ | base growth mean |
| $\mathrm{base\_var}$ | base growth variance |
| $\alpha$ | effect of neighbor basal area |
| $\beta_1$ | slope of competition on growth |
| $\beta_2$ | factor of trait distance in phylogenetic term |
| $\text{traits}$ | latent species traits |
| $\kappa$ | effect of phylogenetic competition at no trait distance |

---
# Priors
$$
\alpha \sim \text{Normal}\left(0, 0.1\right)
$$

$$
\beta_1 \sim \text{Normal}\left(1,1\right)
$$

$$
\beta_2 \sim \text{Normal}\left(1,1\right)
$$

$$
\kappa \sim \text{Normal}\left(0.1,0.1\right)
$$