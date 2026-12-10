# Disaster displacement, 2008-2024: where the mass sits

An analysis of 22,119 recorded disaster displacement events across 211 countries and territories, built in a single Jupyter notebook. It asks four questions: is displacement concentrated in a few events or spread across many; does the pattern differ by hazard type; what explains how large an event is; and what the record shows about time, capacity and very large events.

This repository holds two analyses of the same event panel.

•⁠  ⁠⁠ mega_events.ipynb ⁠ is the descriptive analysis, summarised in the findings below.
•⁠  ⁠⁠ abm_displacement.ipynb ⁠ is a household-level agent-based model of displacement and return, written up in ⁠ paper.md ⁠. Its main result: the event-level concentration reported below (Gini 0.967) is reproduced by a null model in which no household is more vulnerable than any other (0.973), so that statistic describes the size distribution of disasters rather than exposure. A kin network that hosts displaced relatives cuts the displaced stock by 60% and removes long-term displacement, matching a moderate aid programme.

## Data

| Source | File | Content |
| --- | --- | --- |
| IDMC Global Internal Displacement Database | idmc_gidd_disasters.xlsx | Disaster displacements by country, year and hazard type |
| World Bank Worldwide Governance Indicators | wb_yearly_2008_2024.csv | Governance indicators used to build the capacity index |
| World Bank population | wb_SP.POP.TOTL.csv | Total population by country and year |
| INFORM Risk 2026 | INFORM_Risk_Mid_2026_v073.xlsx | Hazard and exposure score by country |

The four input files are not included in this repository. Place them in a local raw/ directory with the filenames above before running the notebook.

## Repository contents

•⁠  ⁠⁠ mega_events.ipynb ⁠: the descriptive analysis, in numbered sections, one question per section
•⁠  ⁠⁠ abm_displacement.ipynb ⁠: the household-level agent-based model of displacement and return
•⁠  ⁠⁠ paper.md ⁠: the paper built on the model
•⁠  ⁠Seven figures, exported from the notebook outputs and embedded below

## Findings

### 1. Displacement is concentrated in a very small number of events

The median event displaced 120 people while the mean was 20,280. The largest 1% of events, 222 of 22,119, carry 68.0% of all displaced people. The ten largest events alone carry 17.2% and the largest hundred carry 52.0%. The Gini coefficient is 0.967.

![Cumulative displacement share by number of largest events](lorenz.png)

### 2. The concentration is not a flood story, it holds inside every major hazard type

Floods are 47.3% of events and 47.6% of displacement, storms 26.4% of events and 39.5% of displacement; together they account for 87% of all displacement. Inside each type, the largest 1% of that type's own events still carries between 39.7% (wildfire) and 76.7% (extreme temperature) of the type's total. Mass movement is the exception in volume rather than in shape: 10.2% of events but 0.4% of displacement.

![Share of each hazard type's total held by its largest 1% of events](top1_by_hazard.png)

### 3. The size of an event follows the size of the country, not its hazard

An OLS model on log displacement with hazard type fixed effects (n = 13,914, R2 = 0.174) gives a capacity coefficient of -0.216, so one standard deviation more capacity means about 19% less displacement; a population coefficient of +0.238, so one standard deviation more population means about 27% more; a hazard score coefficient of -0.074; and a year coefficient of -0.089. All four are significant. Mega events have a median population of 206 million against 49 million for the rest, a median hazard score of 8.2 against 6.8, and a median capacity of 3.48 against 4.43.

![OLS coefficients with 95% confidence intervals](ols_coef.png)

![Mega events against the rest](mega_vs_rest.png)

### 4. Weaker capacity means a higher rate per person, but the gap is a step, not a slope

Median displacement per 100,000 of population is 0.66 in the lowest capacity quartile and 0.10 to 0.15 in the other three. The difference across quartiles is significant (Kruskal-Wallis p about 8e-98) and the overall association is negative but weak (Spearman -0.164, p about 1e-84). The relationship is real and it is not a gradient: almost all of it is the bottom quartile separating from the rest.

![Displacement rate by capacity quartile](rate_by_capacity.png)

### 5. There is no trend in volume; the change is in reporting

Total displacement per year shows no trend over the period (slope +0.0061 log10 per year, p = 0.41, R2 = 0.05). What did change is the count of recorded events, rising about 26% a year (+0.0992 log10 per year, p = 1.9e-09, R2 = 0.92), and the median event size, falling about 31% a year (-0.1607 log10 per year, p = 1.3e-06, R2 = 0.80). In 2008 there were 184 recorded events with a median of 6,950 displaced; in 2024 there were 4,955 with a median of 54. The two movements cancel, which is why the total looks flat.

### 6. No country is silent, but high hazard does not mean high displacement

All 211 countries record some displacement; none records zero. Among the high-hazard quarter (hazard score of 6.6 or more) the displacement rate still spans about 35 times, from Egypt at 26.7 per 100,000 over the whole period to Israel at 931. Ukraine is at 66.5, Lebanon at 140.5 and the Philippines at 465.8.

![Hazard score against displacement rate, by country](hazard_vs_rate.png)

### 7. Countries with many events also have more big ones, but population decides which event becomes a mega event

Event count and mega-event share move together (Spearman 0.507, p about 3e-15), but far from deterministically: Indonesia records the most events of any country, 2,570, and only 3 of them are mega, while the Philippines records 732 with 41 mega and India 770 with 32. A gradient-boosted classifier on hazard score, capacity, population and year, cross-validated by country (AUC 0.787), shows with SHAP that log population dominates, year comes second with recent years pushing the probability down, and hazard and capacity contribute little. On 40 held-out countries the model reaches AUC 0.874; at a 0.5 threshold it catches 15 of 26 mega events against 111 false positives, which is expected when the positive class is 1% of the data.

![SHAP summary for the mega-event classifier](shap.png)

## How to run

1.⁠ ⁠Use Python with Jupyter installed.
2.⁠ ⁠Install the dependencies:

python -m pip install numpy pandas polars duckdb pyarrow openpyxl matplotlib seaborn plotly scipy statsmodels scikit-learn xgboost shap imbalanced-learn jupyter

3.⁠ ⁠Put the four source files in raw/ with the filenames listed above.
4.⁠ ⁠Open mega_events.ipynb and run it from top to bottom. It reads only from raw/ and downloads nothing.

## Limitations

•⁠  ⁠INFORM Risk 2026 values are applied to every year, so the model cannot capture changing exposure over time.
•⁠  ⁠The capacity index is built from governance indicators, not from disaster-response capability.
•⁠  ⁠Mega events are defined as the largest 1% by displacement, so findings about that group partly reflect the definition.
•⁠  ⁠Reporting practice changes sharply over the period. The notebook measures that change but does not correct for it.
•⁠  ⁠The regressions and the classifier describe associations in the available records. They do not establish causal effects.
