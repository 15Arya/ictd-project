# Finding Places That Burn Less

A data-powered positive deviance study of crop residue burning in Punjab.

**Authors:** Soham Malvadkar and Aryan Rana, IIT Delhi
**Supervisor:** Prof. Aaditeshwar Seth

**Full report:** [main.pdf](main.pdf)
**Code:** [SohamMal/punjab-crb-dppd](https://github.com/SohamMal/punjab-crb-dppd)

## The question

Every autumn, many farmers in Punjab burn paddy straw to clear their fields for wheat, which adds to air pollution in North India. We ask:

> Which places already burn much less than places like them, and what are they doing differently?

Places that do much better than similar places are called **positive deviants**. We look for them among Punjab's 97 tehsils (sub-districts), using only public data.

## How it works

1. **Group similar tehsils.** We use conditions a tehsil cannot change: rice share, rainfall, agro-ecological zone, groundwater stress and soil. This gives three groups: Central, South-west and Foothills.
2. **Measure burning.** A two-step detector on Sentinel-2 satellite images finds possible burns, then a random forest separates burnt fields from ploughed ones.
3. **Find the positive deviants.** We compare each tehsil only with its own group, then test each result for noise, cloud gaps, rice area and other data problems.
4. **Look for reasons.** We compare eight possible drivers, such as straw buyers, farm labour and livestock.

## Main results

- **Better detector:** ploughed fields wrongly called burnt fell from 81% to 18%, while 90% of burns were still caught.
- **Agrees with another satellite:** our tehsil ranking matches VIIRS fire counts well (Spearman 0.78–0.87 for 2019–2023).
- **Abohar is the clearest positive deviant:** it burns 34% of its paddy area, against a South-west median of 73%.
- **A cluster around the Doaba region** burns about half the Central median of 62%.

| Tehsil | Group | Share burnt (2020–24 mean) | Result |
|---|---|---|---|
| Abohar | South-west | 34% | Strict |
| Dinanagar | Central | 21% | Validated |
| Phagwara | Central | 30% | Validated |
| Adampur | Central | 30% | Validated |
| Jalandhar-I | Central | 31% | Validated |
| Talwandi Sabo | South-west | 50% | Validated |
| Gurdaspur | Central | 29% | With caveat |
| Banga | Central | 34% | With caveat |

**Possible reasons:** Abohar has a local straw buyer (a biomass power plant), plenty of farm labour and livestock, and an early second crop. The Doaba result looks like a trait of the whole region.

## Limitations

- There was no fieldwork, so the reasons are leads to check, not proven causes.
- The detector misses about half of partly burnt fields.
- The 2024 season is uncertain, and the Foothills tehsils were not ranked.
