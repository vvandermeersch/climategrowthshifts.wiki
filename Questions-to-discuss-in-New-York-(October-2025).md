## Notes before the meeting with Mike 
* Can we separate out predictive power of GPs versus climate predictors? (see also #48, #62 "How do species-level effects compare to stand-level effects? We would like to compare two possible extreme realities: one where all species at a site (and surrounding sites) are doing poorly or actually certain species are doing well across space?")
* And we can separate out the two GPs? (see also [#23](https://github.com/vvandermeersch/climategrowthshifts/issues/23))
* (If we could separate them ...) Could we estimate how different a single species' response is in different locations? 
* Variation not captured by climate variables [see this issue](https://github.com/vvandermeersch/climategrowthshifts/issues/40)
* How to make predictions with GPs? We're thinking of +drought -moisture +GDD. Should we do it on new fake stands? Or use the same stands? etc.
* (Temporal vs spatial climate signal in the model): The model captures climate responses due to year to year variation within individuals only? Or does it capture responses due to year to year variation within individuals and also across space? I think this would be a good launching point to discuss how our model may handle the type of climate filtering issues discussed by [St George and Ault 2014](https://www.sciencedirect.com/science/article/pii/S0277379114000146), which relates to Rob Guy's query about whether we just see the biggest climate effects from trees that exist in certain places?
* Relatedly, how should we feel about extrapolating our linear climate models? (Err, Lizzie is adding this the day after a meeting with Ben and Victor and I think I have not captured exactly what we wanted....)
* How to speed up since 1900s model (#60, chain parallelization)?
* Add a third GP (for allometry ... so our original length scale)
* Let's think about drought legacy effects ([like here, but better?](https://github.com/vvandermeersch/climategrowthshifts/issues/41))
* Can we look at effects in different decades and say anything? (Such as: responses in 2000-2025 were much greater than in 1980-2000)
* How to identify which climatic predictor is the main driver of climate-growth trends for each species/site?
* What to do with gamma and kappa
* 2-dimensional (space and phylogeny) GP for competition model?

Lizzie moved some [HMM questions](https://github.com/temporalecologylab/seedsarentreal/wiki/Questions-to-discuss-in-October-2025)

## Notes from meeting with Mike (14 October 2025)

* Hierarchical GP for each stand (each stand is a draw from rho and gamma), and each stand is scaled by a species-specific $\kappa$
* GP for each species 

## Notes before the meeting with Ben 
* Is there an interesting VPD x SM angle?
* Can we solve the divergence problem now?
* Let's model drought legacies! ([see here](https://github.com/vvandermeersch/climategrowthshifts/issues/41))
* Variation not captured by climate variables [see this issue](https://github.com/vvandermeersch/climategrowthshifts/issues/40)
