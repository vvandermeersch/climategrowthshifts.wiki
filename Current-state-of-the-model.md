### Baseline growth

| Description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Global intercept | `mu_alpha` | Constant | Global | `mu_alpha ~ normal(0, log(10)/2.32);` |
| Stand intercepts | `alpha_stand` | Constant | Stand | `sigma_alpha_stand ~ normal(0, log(10)/2.32);` <br> `alpha_stand ~ normal(mu_alpha, sigma_alpha_stand);` | 

### GP component for short-term trajectories (canopy dynamics, microenvironment etc.)

| Description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Length scale | `rho_short` | Constant | Global (was _Species_ before) | `rho_short ~ lognormal(log(2.5), 0.3);` |
| Marginal variation | `log_gamma_short` | Constant | Species | `mu_log_gamma_short ~ normal(log(0.22), 0.58);` <br> `sigma_log_gamma_short ~ normal(0, 0.5);` <br> `log_gamma_short ~ normal(mu_log_gamma_short, sigma_log_gamma_short);`  |


### GP component for long-term trajectories (allometry, etc.)

| Description | Name | Mathematical form | Domain | Stan spec. |
| :---: | :---: | :---: | :---: | :--- | 
| Length scale | `log_delta_rho` | Constant | Species | `mu_log_delta_rho ~ normal(log(30), 0.5);` <br> `sigma_log_delta_rho ~ normal(0, 0.5);` <br> `log_delta_rho ~ normal(mu_log_delta_rho, sigma_log_delta_rho);`  <br> `rho_long = rho_short + exp(log_delta_rho);` |
| Marginal variation | `log_gamma_long` | Constant | Species | `mu_log_gamma_long ~ normal(log(0.42), 0.58);` <br> `sigma_log_gamma_long ~ normal(0, 0.5);` <br> `log_gamma_long ~ normal(mu_log_gamma_long, sigma_log_gamma_long);`   |

The two GPs are not marginalized (because of missing rings).
Each tree gets its own functional behavior, with a non-centered parametrization, i.e. something like:

```
f_tilde_ind ~ normal(0, 1);
array[N_species] matrix[N_all_years, N_all_years] L_cov_ind;
  {
    for(sp in 1:N_species){
      matrix[N_all_years, N_all_years] cov_ind
      = gp_exp_quad_cov(all_years, gamma_short[sp], rho_short)
      + gp_exp_quad_cov(all_years, gamma_long[sp], rho_long[sp])
      + diag_matrix(rep_vector(1e-8, N_all_years));
      
      L_cov_ind[sp] = cholesky_decompose(cov_ind);
    }
  }
f_ind = L_cov_ind[sp] * f_tilde_ind;
```

