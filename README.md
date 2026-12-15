# Head Impact Conditions in Child Cyclists: MADYMO models

MADYMO models of helmeted child cyclists, aged 6 and 12 years, in vehicle collisions and falls. These are the baseline simulations from the study below, which simulated 1,782 vehicle collisions and falls to describe the head impact conditions of child cyclists.

## Citation

If you use these models, please cite:

> Dawber W, Low L, Ioannides A, Ghajari M. Head Impact Conditions in Child Cyclists During Falls and Vehicle Collisions. *[Journal]*, [year]. [DOI]

## Contents

| | |
|---|---|
| `decks/` | Four baseline simulations (vehicle collision and fall, 6 and 12 year old riders), the helmet for each age and three vehicles |
| `model_details.xlsx` | The files, baseline settings, human body models, helmet, bicycles and vehicles |
| `simulation_factors.xlsx` | The factors varied in the study, their levels, and the deck values used in every simulation |

## Requirements

- Simcenter MADYMO R2021.1 or later, with a licence for the MADYMO human body models.
- The human body models are not included, because they are licensed by Siemens. The 6 year old is the MADYMO 6 year old pedestrian model; the 12 year old is the MADYMO scalable pedestrian model scaled to a 12 year old by the properties explained in the journal manuscript. The names and scaling targets are in `model_details.xlsx`. Place both files in `decks/` under the names given there.

## Use

Run each simulation from inside the `decks/` folder, for example:

```
madymo -3d vehicle_collision_12y.xml
```

The vehicle collision decks use the Volkswagen Crafter. To use another vehicle, change the vehicle include in the deck and set the simulation end time given for that vehicle in `model_details.xlsx`.

To reproduce any other simulation from the study, set the values listed for it in `simulation_factors.xlsx`.

## Origin

The models were developed in the HEAD Lab, Dyson School of Design Engineering, Imperial College London, with funding from The Road Safety Trust. The 12 year old vehicle collision was reconstructed from a real collision taken from the Road Accident In Depth Studies (RAIDS) database. The foundations of these simulations and the Audi A6 and Nissan Qashqai models were originally developed by Low et al. (2025) and adapted for this study. References are listed in `model_details.xlsx`.

## Licence

These models are licensed under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See `LICENSE`.
