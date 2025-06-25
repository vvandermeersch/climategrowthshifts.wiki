## Questions with answers: 
Just a list of few questions we might want to discuss about while in Seattle:
- At what point should we be worried about the short-term scale being pushed to at/under 1 year? 
* **Answer**: As long as the $\rho$ and $\gamma$ (scale and intensity) are not strongly correlated and $\gamma$ not pushing towards 0 (which would mean you're heading towards white noise.
- If we want to add an allometric (size-related) mechanistic relationship, what would be the best way to implement it? (we mentioned two different possibilities in Banff) _ANSWER: Find the notes on this! But seems like an extra component we may not need right now because the long-term is likely doing this for us._
- How do we want to implement different species response to climate? ($\kappa$, $\beta_\text{sm}$...)
- How do we want to model different sites? Should we include their geographical distances (but knowing that sometimes that is less relevant, for example two sites close together but far apart on an elevation gradient could be pretty different .... we could make a metric of how far apart they are in climate space but that seems hard to make and harder to interpret). _ANSWER: This would be a nightmare. If we want some of this general information, the way you should do it is to check whether different stands have the same functional behaviour. _
- Is there any way to tell how much the model is getting its climate responses (e.g., $\beta_\text{GDD}$) from growth responses across space, versus within a single tree? _ANSWER: We discussed this the first day, it seemed like no direct way, but that the model should integrate over these and definitely get some of the inter-annual variation. _
- If we want to add a correlation matrix for plant species that spans angiosperms and gymnosperms, how could we do this robustly? _ANSWER: Just add them as two separate phylogenetic groups (two separate matrices, instead of one). _
- What would be the modeling strategy to test for/implement climate legacy patterns? (if we believe they matter?) 
- How to find changes over time in recent year? _Mike suggested looking at the retrodictive checks ... _
- Can we decompose long (species) and short (stand) terms? Victor thinks the answer is yes, once we divide out the core lengths. 

Discuss:
* Core lengths!
* How do we interpret the short (stand) and long (species) term $\rho$?
* How to add species phylogeny to the short (stand) and long (species) components?
* VPD and soil moisture interaction -- how would we model it?
* Think about climate legacy? 

To do
* Put lower bound of 1 on $\rho$ for short-term; put an upper bound on $\rho$ of the longest data we have. 
* Plot the visualization of the exp. quadratic instead of the posterior of the terms! This would be very nice! And show the decay better. 