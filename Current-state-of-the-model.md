
***

#### 1. Baseline growth

| Short description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Global intercept | `mu_alpha` | Constant | Global | `mu_alpha ~ normal(0, log(10)/2.32);` |
| Stand intercepts | `alpha_stand` | Constant | Stand | `sigma_alpha_stand ~ normal(0, log(10)/2.32);` <br> `alpha_stand ~ normal(mu_alpha, sigma_alpha_stand);` | 

***

#### 2. GP component for short-term trajectories (canopy dynamics, microenvironment etc.)

| Short description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Length scale | `rho_short` | Constant | Global (was _Species_ before) | `rho_short ~ lognormal(log(2.5), 0.3);` |
| Marginal variation | `log_gamma_short` | Constant | Global (was _Species_ before) | `log_gamma_short ~ normal(log(0.22), 0.58);`  |

***

#### 3. GP component for long-term trajectories (allometry, etc.)

| Short description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Length scale | `log_delta_rho` | Constant | Species | `mu_log_delta_rho ~ normal(log(30), 0.5);` <br> `sigma_log_delta_rho ~ normal(0, 0.5);` <br> `log_delta_rho ~ normal(mu_log_delta_rho, sigma_log_delta_rho);`  <br> `rho_long = rho_short + exp(log_delta_rho);` |
| Marginal variation | `log_gamma_long` | Constant | Species | `mu_log_gamma_long ~ normal(log(0.42), 0.58);` <br> `sigma_log_gamma_long ~ normal(0, 0.5);` <br> `log_gamma_long ~ normal(mu_log_gamma_long, sigma_log_gamma_long);`   |

***

The two GPs are not marginalized (because of missing rings).
Each tree gets its own functional behavior, with a non-centered parametrization, i.e. something like:

```
f_tilde_ind ~ normal(0, 1);
array[N_species] matrix[N_all_years, N_all_years] L_cov_ind;
  {
    for(sp in 1:N_species){
      matrix[N_all_years, N_all_years] cov_ind
      = gp_exp_quad_cov(all_years, gamma_short, rho_short)
      + gp_exp_quad_cov(all_years, gamma_long[sp], rho_long[sp])
      + diag_matrix(rep_vector(1e-8, N_all_years));
      
      L_cov_ind[sp] = cholesky_decompose(cov_ind);
    }
  }
f_ind = L_cov_ind[sp] * f_tilde_ind;
```

| Short description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Individual functional behavior | `f_ind` | GP | Tree | `f_ind ~ multi_normal_cholesky(0, L_cov_ind[sp]);` |

***

#### 4. Climate regression

| Short description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| GDD slope | `beta_gdd` | Constant | Species | `mu_beta_gdd ~ normal(0, log(1.3) / 2.57);` <br> `sigma_beta_gdd ~ normal(0, log(1.3) / 2.57);` <br> `beta_gdd ~ normal(mu_beta_gdd, sigma_beta_gdd);` |
| Winter prec. slope | `beta_pre` | Constant | Species | `mu_beta_pre ~ normal(0, log(1.3) / 2.57);` <br> `sigma_beta_pre ~ normal(0, log(1.3) / 2.57);` <br> `beta_pre ~ normal(mu_beta_pre, sigma_beta_pre);` |
| VPD slope | `beta_vpd` | Constant | Species | `mu_beta_vpd ~ normal(0, log(1.3) / 2.57);` <br> `sigma_beta_vpd ~ normal(0, log(1.3) / 2.57);` <br> `beta_vpd ~ normal(mu_beta_vpd, sigma_beta_vpd);` |
| Climate regression | ... | Linear combination | Species x Stand | `beta_gdd[sp] * (gdd_obs - gdd0) + beta_pre[sp] * (pre_obs - pre0) + beta_vpd[sp] * (vpd_obs - vpd0)` |




