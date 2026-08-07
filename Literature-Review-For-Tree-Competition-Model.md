This is the lit review page for the tree competition paper. 

# [The forestecology R package for fitting and assessing neighborhood models of the effect of interspecific competition on the growth of trees](https://onlinelibrary.wiley.com/doi/full/10.1002/ece3.8129)
## Main Goal:
Provides methods for fitting and assessing "neighborhood models" to measure the effect of interspecific competition on tree growth. Addresses the lack of a statistical method for the easy application of this model. 

## Model and Statistical Approach: 
Bayesian linear regression model:

$$
y_{ij} = \beta_{0,j} + \beta_{\mathrm{dbh},j}\cdot \mathrm{dbh}_{ij} + \sum_{k=1}^{K}\lambda_{jk}\cdot x_{ijk}^{\mathrm{comp}} + \epsilon_{ij}
$$

## How it differs from the $\kappa$ model
- In modeling species-specific effects on tree growth, the forestecology R package fixed a set of competition species identities that will enter the model as predictors. It then fits the model and uses the following permutation test.
For each focal species j,

$$
\begin{aligned}
H_0 &: \lambda_{jk} = \lambda_j
\quad \text{for all } k = 1,\ldots,K \\
\text{vs.}\quad \\
H_A &: \text{at least one } \lambda_{jk} \text{ is different}
\end{aligned}
$$

to find out whether it is necessary to make the coefficient of this predictor differ across species. In the κ model, species-specific parameters such as $\beta$, $\gamma$, and $y_0$ are specified based on ecological assumptions, while variation in competitive effects among competitor species is structured through phylogenetic similarity rather than estimated as unrestricted species-pair coefficients. 

- In model assessment, forestecology emphasizes out-of-sample predictive performance, using RMSE under spatial cross-validation to account for spatial autocorrelation. By comparison, the current $\kappa$ model analysis emphasizes posterior inference, parameter identifiability, posterior reasonableness, and posterior predictive/retrodictive checks.

- Bayesian computation: forestecology uses a conjugate Bayesian linear regression with closed-form posterior distributions (normal/inverse Gamma conjugacy), whereas the nonlinear structure of the $\kappa$ model requires posterior approximation using HMC/MCMC.
