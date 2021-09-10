Potential workflow for building a hake cannibalism CEATTLE model
I'd suggest the following steps for building the model in Rceattle:
Single species (start here)
1. Use the the write_excel(BS2017SS) excel file as a basis to bridge to the new model.
2. Update the control for the specifications of population model
3. Update the fleet_control for the specifications of observation model (surveys/fisheries). This includes parameterizations for catchability/selectivity. 
4. Update data on srv_biom, fsh_biom, comp_data
5. If comp_data are length based, update the age_transition matrix (time-invariant currently)
6. If ageing error is present update age_error sheet (time-invariant currently)
6. Update life history bits (wt, pmature, sex_ratio, M1_base sheets for weight(kg), maturity-at-age, proportion female at age, natural/residual mortality at age [can also estimate], respectively)
7. Fit in R and compare to the SS model

Multi-species
This may depend on how the bioenergetics and diet data end up looking like!
8. Update the bioenergetic parameterization on the bioenergetics_control and Pyrs (foraging days) sheets
9. Update bottom/sea-surface temperature on env_data sheet

NOTE: Mn_LatAge and aLW do not need to be updated unless fitting alternative suitability functions. UobsAge is not currently used.
10. Update diet data. Proportion of prey-at-age by weight in the stomach of a predator at-age on the UobsWtAge sheet
11. Fit in R and celebrate
