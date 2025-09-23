Mike 
* Can we separate out predictive power of GPs versus climate predictors? (see also #48, #62 "How do species-level effects compare to stand-level effects? We would like to compare two possible extreme realities: one where all species at a site (and surrounding sites) are doing poorly or actually certain species are doing well across space?")
* And we can separate out the two GPs? (see also [#23](https://github.com/vvandermeersch/climategrowthshifts/issues/23))
* Variation not captured by climate variables [see this issue](https://github.com/vvandermeersch/climategrowthshifts/issues/40)
* How to make predictions with GPs? We're thinking of +drought -moisture +GDD. Should we do it on new fake stands? Or use the same stands? etc.
* Relatedly, how should we feel about extrapolating our linear climate models? (Err, Lizzie is adding this the day after a meeting with Ben and Victor and I think I have not captured exactly what we wanted....)
* How to speed up since 1900s model (#60, chain parallelization)?
* HMM for seeds plus GP of tree rings, mais non? Pourquoi pas? Do we need a resource link (latent variable related to tree ring growth and/or growth since last transition for that tree)?
* HMM for seed masting: What transitions should we expect from a heuristic model: $seeds_{t} \sim seeds_{t-1}$
* Add a third GP (for allometry ... so our original length scale)
* Let's think about drought legacy effects ([like here, but better?](https://github.com/vvandermeersch/climategrowthshifts/issues/41))

Ben
* Can we solve the divergence problem now?
* Let's model drought legacies! ([see here](https://github.com/vvandermeersch/climategrowthshifts/issues/41))
* Variation not captured by climate variables [see this issue](https://github.com/vvandermeersch/climategrowthshifts/issues/40)
