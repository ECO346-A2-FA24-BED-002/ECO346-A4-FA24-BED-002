# ECO346 Assignment 4: Foreign remittances by district

**Registration number:** FA24-BED-002
**Language:** Python
**Data:** PSLM 2019–20 (course repository)
**Code:** [`code/ECO346_A4_FA24-BED-002.ipynb`](code/ECO346_A4_FA24-BED-002.ipynb)

## Question 1: District shares and the join

Shares are weighted by `hhweight`. The 19 households with a missing remittance value are excluded from all shares. Household counts are all households in the file.

| Result | Value |
|---|---|
| PSLM districts | 126 |
| Map units receiving a value | 126 of 133 |
| Districts with fewer than 50 households | 7 |
| Districts with a share of exactly zero | 43 |

## Question 2: When quantiles break down

**2.1** Five-class quantile breaks: **0, 0, 0.77, 3.62, 9.57, 37.68** (%).

The first two breaks are both zero. This happens because 43 of 126 districts (34%) are exactly zero, more than the 20% that one quantile class should hold. Tied values cannot be split, so the classes are no longer equal: they contain 43, 8, 25, 25 and 25 districts.

**2.2**

![District classification maps](figures/q2_classification_maps.svg)

| Map | Break values (%) |
|---|---|
| Own classification | 0 (own class), 2, 5, 10, 20, 38 |
| Fisher–Jenks | 0, 2.75, 8.39, 15.84, 25.89, 37.68 |

**2.3** My classes separate districts with no sampled recipient from those with some. Fisher–Jenks puts all 43 zeros with positive shares up to 2.75% in one class. My rounded breaks are also easier to read and show more variation at the low end, where most districts lie. Fisher–Jenks minimizes within-class variation, but its breaks ignore the meaning of zero.

## Question 3: Province against district

**3.1**

| Province | Weighted share |
|---|---|
| Khyber Pakhtunkhwa | 12.7% |
| Punjab (including Islamabad) | 5.6% |
| Sindh | 0.3% |
| Balochistan | 0.4% |

**3.2**

![Province and district maps](figures/q3_province_vs_district.svg)

**3.3** The province map hides large differences within provinces. Khyber Pakhtunkhwa averages 12.7%, yet Hangu reaches 37.7% while Tank is only 2.4%. Punjab’s 5.6% badly understates Gujrat at 29.1%. Sindh and Balochistan also appear uniform, although their districts mix zero and positive sample shares.

## Question 4: Focus district

k = ((2 − 1) mod 126) + 1 = 2, so the focus district is **Bajur** (code 102).

| Measure | Value |
|---|---|
| Weighted share | 6.9% |
| Households in the file | 107 (7 receive foreign remittances) |
| Fisher–Jenks class (1 = lowest) | 2 |

**4.2** No. Zero means that no sampled household reported foreign remittances; unsampled households may receive them. Bajur is not zero: 7 of 107 sampled households do. Its 6.9% is still an estimate, with an approximate 95% interval of 3.3% to 14.0%, so its true class could be 2 or 3.

## Question 5: Critique and redesign

**Three weaknesses of the Fisher–Jenks map**

1. **Sampling uncertainty is hidden (most serious).** Precise and imprecise estimates get equally solid colors. Hatching flags small samples but does not show how uncertain they are.
2. **The classification hides zeros.** The lowest class mixes the 43 zero districts with districts up to 2.75%.
3. **Area distorts attention.** Large Balochistan districts dominate the map, while small urban districts such as those in Karachi are hard to see.

![Redesigned figure](figures/q5_redesign_dotplot.svg)

**What the redesign shows and gives up**

The dot plot shows every district’s estimate, sample size and approximate 95% interval against the Fisher–Jenks class bands. It reveals that 116 of 126 intervals cross at least one class boundary, so most map colors are less certain than they appear. It also shows that zero estimates differ greatly: Karachi West’s upper limit is about 1.5%, while Sherani’s is about 21%. The redesign gives up geography, so regional clusters and neighbouring districts are harder to see. It is also long. The intervals are approximate: they adjust for unequal weights but ignore survey clustering, so true uncertainty may be larger.
