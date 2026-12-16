# Cyanobacterial Photobioreactor Simulator

An illustrative, interactive simulator of a flat-panel photobioreactor growing
*Synechocystis* sp. PCC 6803, a model freshwater cyanobacterium. It is a single
self-contained `index.html` with inline CSS and JavaScript and no dependencies.
Open the file in a browser, or use the GitHub Pages site.

**Educational model only.** This simulator is for learning how the variables
interact. It is not a design tool and must not be used to size or operate a
real reactor.

**Live site:** [neilbeckwith.github.io/cyanobacterial-bioreactor](https://neilbeckwith.github.io/cyanobacterial-bioreactor/)

**Quiz:** [Take the quiz](https://neilbeckwith.github.io/cyanobacterial-bioreactor/quiz.html),
a 10-question companion drawn from the simulator's own numbers, with
explanations and sources.

## What you can move

Sliders for incident light intensity (µmol photons m⁻² s⁻¹), CO₂ supply as
dissolved inorganic carbon, temperature, nitrogen, phosphorus, iron, pH,
dilution rate, and reactor depth (light path). The vessel drawing, the output
tiles, and the productivity-against-light curve all respond live, and every
variable and output has a tap-to-open explanation written with the current
numbers.

## Outputs

Specific growth rate, biomass concentration, biomass productivity, CO₂
fixation (per litre and per square metre of lit surface), O₂ evolution, a
washout warning when dilution outruns growth, and a limiting-factor readout
naming the variable currently throttling the culture.

## Model

Limitation is multiplicative: each variable contributes a factor between 0 and
1 and the factors multiply.

- Light response with saturation and photoinhibition in the form of Platt,
  Gallegos, and Harrison (1980), integrated layer by layer through the culture.
- Beer–Lambert self-shading through the biomass along the light path.
- Monod saturation (Monod, 1949) for dissolved inorganic carbon, nitrogen,
  phosphorus, and iron.
- Asymmetric Gaussian optimum curves for temperature (optimum 35 °C) and pH
  (optimum 8.0, illustrative).
- Chemostat steady state: biomass settles where culture-average growth equals
  dilution plus a small maintenance loss, or the culture washes out.

Parameter anchors: maximum growth rate 3.0 d⁻¹, near the 0.135 h⁻¹ measured
for this strain by Zavřel et al. (2015), who also reported saturating light at
220–360 µmol photons m⁻² s⁻¹ and an optimal temperature of 35 °C. Biomass
carbon content is 50% of dry weight, so 1 g of dry biomass fixes about 1.83 g
of CO₂ (Chisti, 2007). The photosynthetic quotient is 1.4 mol O₂ per mol CO₂,
the value for growth on nitrate (Laws, 1991). Half-saturation constants for
nitrogen, phosphorus, and iron, the attenuation coefficient, the maintenance
loss, the pH optimum, and the biomass cap are illustrative assumptions and are
labelled as such in the app. Nutrient sliders are the concentrations the cells
experience, held there by the feed; nutrient drawdown is not modelled.

## Sources

Chisti, Y. (2007). Biodiesel from microalgae. *Biotechnology Advances, 25*(3),
294–306. https://doi.org/10.1016/j.biotechadv.2007.02.001

Laws, E. A. (1991). Photosynthetic quotients, new production and net community
production in the open ocean. *Deep-Sea Research Part A: Oceanographic Research
Papers, 38*(1), 143–167. https://doi.org/10.1016/0198-0149(91)90059-O

Monod, J. (1949). The growth of bacterial cultures. *Annual Review of
Microbiology, 3*, 371–394. https://doi.org/10.1146/annurev.mi.03.100149.002103

Platt, T., Gallegos, C. L., & Harrison, W. G. (1980). Photoinhibition of
photosynthesis in natural assemblages of marine phytoplankton. *Journal of
Marine Research, 38*(4), 687–701.

Zavřel, T., Sinetova, M. A., Búzová, D., Literáková, P., & Červený, J. (2015).
Characterization of a model cyanobacterium *Synechocystis* sp. PCC 6803
autotrophic growth in a flat-panel photobioreactor. *Engineering in Life
Sciences*. https://doi.org/10.1002/elsc.201300165

Zavřel, T., Faizi, M., Loureiro, C., Poschmann, G., Stühler, K., Sinetova, M.,
Zorina, A., Steuer, R., & Červený, J. (2019). Quantitative insights into the
cyanobacterial cell economy. *eLife, 8*, e42508.
https://doi.org/10.7554/eLife.42508
