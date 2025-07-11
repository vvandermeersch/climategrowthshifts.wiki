### 11 July 2025 (Victor's incomplete notes, Lizzie not here)
Regarding 2002 bump: 
- US drought monitor
- maybe 2m is too deep for soil moisture, try shallower? but 2m should better capture winter precipitation (which is what matters for trees in Western NA)
- another possibility: simply look at seasonal precipitation variables? Even if it should be less related to tree growth (what directly matters is soil moisture), I should **look at patterns in other predictors (without even fitting a model)**
- remember that WLDAS soil moisture is really just a model
- seems like it's a large-scale pattern according to stand GPs, usually we believe it's drought on such scale but **could be really interesting to find another large-scale pattern** (e.g. big frost event!)

Regarding $\beta_\text{VPD}$, Angio and Gymno:
- could be the explanation I wrote in issue [#42](https://github.com/vvandermeersch/climategrowthshifts/issues/42) (Gymno close stomate before, so stop to grow before Angio)
- but could also be that we're sampling Gymno and Angio on different sites, Gymno more dry sites? **Make maps of distribution, and maybe look at sites where both occurs**?

Regarding interactions VPDxSM:
- VPD kind of already includes a soil moisture effect (so kind of already includes the interaction?)... Moisture in the air is related to moisture in the soil, and colder air is related to higher soil moisture... That's why VPD is interesting, because it's to some extent integrative
- but still make sense to include SM **and** VPD, since SM should reflect the water recharge (do we say this in English?) from winter (especially up to 2m...)

Regarding legacies:
- IMHO legaciesfrom a physiological point of view should not be positive (positive effect is related to less competition, so it's more a community-level thing that a ecophysiological legacy, e.g. damage) $\rightarrow$ Ben agrees, and adds that ITRDB typically samples more isolated trees, so competition should matter less
- in the literature, a lot of discussion about cold vs. hot droughts $\rightarrow$ today droughts are happening in a much warmer world, and it would be **super interesting** to see what it implies for legacies

Regarding GSL:
- maybe **try first with higher elevation site**, where we know that snowpack melt has a very strong signal?

### 23 May 2025 (Lizzie's incomplete notes)
* Bristle cone pine (_Pinus longaeva_) data — check how the model fairs on these data (where species is more sensitive to growth …) 
* Check east vs west sites for soils moisture (make plots of model predictions for growth ~ moisture across sites, comparing east and west (west is much wetter) 
* Make plots of model predictions for growth ~ GDD across sites, organized by elevation. 
* Maybe there is a signal of soil moisture being too high? (Though Victor shows it does not show up in full model plots as missing.) 
* Try VPD instead of soil moisture? (Lizzie likes this idea)
* Ben made lots of suggestions on how to model soil moisture (what parts of WLDAS to use etc.) where I did not take notes but Victor did. 
* Part of challenge is the sites that we're starting with....
* Discussing whether to move before 1980 with different data ... Ben suggested there is other data and maybe worth going back since these spatial precisions (e.g., 800 m) may be `false precision' and leading us astray, BUT for now he thinks 40 years of tree growth and these data is good. 

### 9 April 2025 notes
* [Notes for this are in issue 9](https://github.com/vvandermeersch/climategrowthshifts/issues/9)