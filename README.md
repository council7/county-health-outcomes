# Closing America's Health Gap: what drives county health outcomes

An analysis of more than 3,000 U.S. counties that asks why life expectancy
ranges from about 54 to 94 years across the country, and where a health
company should invest to close the gap. Built in JMP and Excel and presented
as a board-of-directors strategy deck.

**Author:** Christian-Mical Council · Self-led individual project for ITAO 552 Predictive
Analytics, NC State University · November 2026

![Summary slide](images/summary.png)

## The questions

The analysis is framed as advice to a health company (GetBetterHealth.com)
deciding where to invest:

1. What drives differences in life expectancy and in poor physical and mental
   health days?
2. Are there places with better or worse outcomes?
3. What is related to those differences?
4. Does access to health care matter?
5. Which investments would make the biggest difference?

## Data

2025 County Health Rankings data (County Health Rankings & Roadmaps,
University of Wisconsin Population Health Institute) for 3,059 counties. I
cleaned the data, narrowed more than 80 variables to 12 drivers with JMP
predictor screening, and checked for multicollinearity (all VIF below 4).
See [`data/README.md`](data/README.md).

## Methods

| Model (JMP) | Purpose | Fit |
|---|---|---|
| Multiple regression (×3) | Drivers of life expectancy, poor physical days and poor mental days; investment gains | Validation R²: life expectancy 0.75, physical 0.80, mental 0.51 |
| Bootstrap forest (100 trees) | Check the driver ranking with a second method | Life expectancy validation R² 0.73 |
| Decision tree (5 splits) | Plain-English rules for which counties live longer | R² 0.60 |
| K-means clustering (k = 5, scaled) | Group counties into profiles | 2,785 counties clustered |

Models were trained on 2,023 counties and validated on 665 held-out counties.

## Findings

- **Four drivers explain most of the gap.** Teen births, median household
  income, adult smoking and diabetes rank as the top four drivers in both the
  regression and the random forest.

  ![Drivers](images/drivers.png)

- **Outcomes cluster in place.** The "Distressed" profile (587 counties,
  19.8 million people) lives 7.9 years less than the "Thriving" profile, and
  82% of Distressed counties are in the South.

  ![County profiles map](images/county-map.png)

- **Access to care matters less than behaviors and income.** Insurance and
  provider supply together carry about 5.5% of the random forest's predictive
  power, compared with 48% for teen births alone. After controlling for
  behaviors and income, they add no measurable life-expectancy gain.

  ![Access to care](images/access.png)

- **Where to invest.** Converting regression coefficients into gains (moving
  each county's worst-quarter drivers to the national median) gives about
  +1.7 years of life expectancy per county, led by youth and family programs,
  smoking and diabetes prevention, and economic development.

  ![Investment framework](images/investment-framework.png)

## Recommendations

1. Focus first on the 587 Distressed counties with youth and family programs,
   smoking and diabetes prevention, and economic development.
2. Treat smoking and diabetes prevention as a national priority; it reaches the
   110 million people in the "Middle America" profile.
3. Keep health-care access targeted: telehealth pilots for the 76 counties
   that are short of providers, and insurance enrollment as a support measure.

## Limitations

- These are associations, not proof of cause.
- County averages are not weighted by population.
- 367 counties were not clustered because of missing data.
- Counties reporting zero providers were excluded from the provider ratios.
- Some signs are counterintuitive (for example, excessive drinking is
  positively associated with life expectancy because it tracks affluence), and
  the deck discusses these rather than hiding them.

## Files

| Path | Contents |
|---|---|
| `deck/County_Health_Outcomes_Board_Deck.pdf` | The 14-slide board deck, including methods, appendices and the AI-use disclosure |
| `model-output/jmp_model_output.pdf` | Unedited JMP output (regression, forest, tree, clustering, screening) |
| `model-output/investment_gain_sheet.xlsx` | Excel sheet behind the investment-gain estimates |
| `data/` | Cleaned dataset and source notes |
| `images/` | Slides used in this README |

## How AI was used

I cleaned the data, chose the variables, built and ran every model in JMP,
set up the investment-gain calculations in Excel, interpreted the results and
wrote the recommendations. Claude (Anthropic) helped redesign the visuals,
restructure and format the slides, compute minor supporting figures from my
data (percentiles, combined totals, population shares) and edit slide wording.
All statistical findings come from my JMP models and Excel output. The full
disclosure is the last slide of the deck.

## Credits

- Data: County Health Rankings & Roadmaps, University of Wisconsin Population
  Health Institute, 2025 release (countyhealthrankings.org).
- Course: ITAO 552 Predictive Analytics, Poole College of Management, NC State
  University.

## License

All rights reserved. This repository is public for viewing and evaluation
only; see [LICENSE](LICENSE).
