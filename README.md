# Mediterranean GBD Disease Burden Transition

Comparative analysis of the epidemiological transition in Tunisia and its Mediterranean neighbours, based on Global Burden of Disease (GBD) data, 1990–2023.

## Research question
Is Tunisia ,a middle-income Mediterranean country in North Africa, undergoing an epidemiological transition from infectious disease dominance towards chronic disease dominance?

This analysis examines Tunisia's disease burden over three decades and compares its trajectory to two reference groups:

  **Morocco and Egypt**: North African neighbours at a comparable stage of development
  **Italy**: a high-income European Mediterranean country that has already completed the transition

Comparing these trajectories makes it possible to locate each country along the transition and to form hypotheses about the drivers acting at different stages of economic development.

## Background: the metrics

**DALY (Disability-Adjusted Life Year)** is the burden metric used. One DALY equals one year of healthy life lost, and is the sum of:

  **YLL** (Years of Life Lost): premature mortality attributable to a disease
  **YLD** (Years Lived with Disability): years lived in reduced health

Because DALYs combine mortality and morbidity into a single figure, burden can be compared directly across causes and populations. All values in this analysis are expressed as a **percentage of total DALYs**, i.e. the *relative share* of the national burden attributable to each cause, not absolute counts.

Each estimate comes with an **upper and lower uncertainty bound**, which is used explicitly in the third figure.


## Data

| | |
|---|---|
| Source | Institute for Health Metrics and Evaluation (IHME), GBD Results Tool |
| Years | 1990–2023 |
| Countries | Tunisia, Morocco, Egypt, Italy |
| Sex / age | Both sexes, all ages |
| Measure | DALYs, metric: percent |
| Causes | Cardiovascular diseases; Diabetes and kidney diseases; Alzheimer's disease and other dementias; Respiratory infections and tuberculosis; Other infectious diseases |
| Shape | 680 rows × 18 columns |

The five causes were chosen to cover both sides of the transition: three chronic/non-communicable causes and two infectious ones.


## Repository structure

```
data/        GBD export (CSV) + IHME citation
figures/     generated plots (PNG)
scripts/     eda-gbd.ipynb
```
**data/*: not included, see below (#reproducing the analysis)

## Method

1. **Exploratory data analysis**: load the CSV and verify shape, column names, dtypes, missing values, and the exact category strings in `cause_name` and `location_name` (needed for reliable filtering).
2. **Within-country trend** : filter to Tunisia and plot all five causes over time.
3. **Cross-country comparison** : filter to cardiovascular disease and to respiratory infections separately, and plot all four countries side by side.
4. **Uncertainty check** : restrict to Tunisia and Italy at eight snapshot years (1990, 1995, 2000, 2005, 2010, 2015, 2019, 2023) and compare the estimates together with their uncertainty intervals, to test whether the observed shift survives the uncertainty in the estimates.

Built with `pandas`, `seaborn`, and `matplotlib`.

## Results

### Figure 1: Disease burden shift in Tunisia, 1990–2023

![Disease burden shift in Tunisia](figures/Disease_Burden_Shift_Tunisia.png)

Alzheimer's disease and other dementias stay below 3% throughout, a small but slowly rising share of the national burden (from about 0.7% in 1990 to 1.9% in 2023).

Respiratory infections and tuberculosis start as the largest of the 5 causes at roughly 10% in 1990 and decline steadily to around 4% by 2019. A sharp spike appears in 2020 and peaks at approximately 34% in 2021 before returning to about 4% in 2023, almost certainly the COVID-19 pandemic, which primarily affects the respiratory system.

Cardiovascular disease rises gradually from roughly 9% in 1990 to 13% in 2023, and diabetes and kidney diseases follow a similar upward pattern. This combination, infectious burden falling, chronic burden rising, is the signature of the epidemiological transition.

One detail worth noting: both chronic causes show a brief dip in 2020 and 2021. This does not necessarily mean that fewer people had heart disease or diabetes. The values are shares of total DALYs, so when COVID-19 pushed respiratory infections up to about a third of the burden in 2021, the other shares had to go down. Problems with disease reporting may also have played a part, but this data cannot show that.

### Figure 2: Four Mediterranean countries compared

![Disease burden across four Mediterranean countries](figures/Disease_burden_across_4_mediterranean_countries.png)

**Cardiovascular disease.** In 1990 Italy carried the higher share (~22%) followed by Morocco (~19%) and Egypt (~18%), while Tunisia was much lower (9%). Over the following three decades Italy's share declined to around 16%, consistent with its post-transition status and decades of prevention and management infrastructure. The North African countries moved in the opposite direction, rising throughout the period. The divergence fits transition theory: these countries are mid-transition, with chronic burden still climbing as populations age and urbanise and as infectious burden recedes.

**Respiratory infections and tuberculosis.** The three North African countries decline, while Italy stays low at about 1–1.5%. The North African countries begin far higher (roughly 9–15%) than Italy (1.2%) and fall to approximately 3–5.5%, clear evidence of progress through the transition. The 2020–21 spike appears in all four countries and is mostly COVID-19 itself, which GBD counts as a respiratory infection. It does not change the long-term decline seen in North Africa before the pandemic.

### Figure 3: Tunisia vs Italy with uncertainty intervals

![Disease burden transition overview](figures/Disease_burden_transition_overview.png)

Restricting to Tunisia and Italy at eight snapshot years and showing the GBD uncertainty bounds suggests that the direction of the shift is not an artefact of estimate uncertainty: Italy's cardiovascular share falls and Tunisia's rises, although Tunisia's 1990 and 2023 ranges overlap slightly, so this rise is less certain. Tunisia's respiratory burden falls, while Italy's stays low and then rises to about 3% in 2023, with the gap between them narrowing.

## Interpretation

Tunisia shows the expected transition pattern over 1990–2023: infectious burden down, chronic burden up. Its cardiovascular share is the lowest of the four countries, and its trajectory points towards the profile Italy already has, but Italy's own decline in cardiovascular burden shows that the rising phase is not permanent, and that the eventual plateau depends on prevention and health-system capacity rather than on time alone.

The practical implication is that Tunisia's health system faces a **double burden** during the transition: chronic disease demand is rising while infectious disease has not disappeared, and the pandemic showed how quickly infectious burden can return.

## Limitations

* The analysis uses **relative** burden (percentage of total DALYs). A rising share can reflect either an increase in chronic disease or a fall in other causes. Absolute rates would be needed to separate the two.
* Only five cause groups, so this is nowhere near the full GBD hierarchy.
* Everything here is descriptive. No trend testing, no modelling, no formal comparison between countries.
* The 2020–21 values are strongly affected by COVID-19 and shouldn't be read as clean estimates.

## Possible next steps

* Rerun with absolute DALY rates per 100,000 alongside the percentage shares
* Add HALE (Healthy Life Expectancy) as a second outcome
* Fit trend models instead of reading trends off the plots by eye
* Widen the country set beyond these four

## Reproducing the analysis
### Getting the data
The data is not included in this repository.
1. Open the IHME GBD Results Tool: https://vizhub.healthdata.org/gbd-results/
2. Select: DALYs, Percent, both sexes, all ages, 1990–2023,
   the four countries and the five causes listed under "Data".
3. Download the CSV and save it as `data/gbd-data.csv`.

```bash
git clone https://github.com/Sarra4299/mediterranean-gbd-transition.git
cd mediterranean-gbd-transition
pip install pandas seaborn matplotlib jupyter
jupyter notebook
```

Run the notebook in `scripts/`. Figures are written to `figures/`.



## Author

**Sarra** — M.Sc. student, Saarland University.
Independent project exploring epidemiological transition patterns in Mediterranean populations.

Data source: Institute for Health Metrics and Evaluation, Global Burden of Disease Study. Used for non-commercial academic purposes.
