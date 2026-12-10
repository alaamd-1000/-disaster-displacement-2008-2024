# Two kinds of inequality in disaster displacement: who is exposed and how long they stay

### A household-level agent-based model for the Philippines, 2008-2024

Draft. Alaa Mahmoud, December 2026.

---

## Abstract

Disaster displacement is recorded as a flow of people per event, but who inside the affected population moves, and for how long, is never observed. Using 22,119 country-hazard-year records from 2008 to 2024 covering 211 countries, we first show that the headline inequality of these flows (Gini 0.967, top 1% share 0.679) is reproduced by a null model that resamples observed event sizes with no variation in household vulnerability at all: the statistic describes the size distribution of disasters, not exposure. We then specify a household-level agent-based model in which event sizes are taken from the data and households differ in absorptive capacity, regional hazard exposure and kin support. Applied to the Philippines, with 732 recorded events and 71.2 million displacements, the model implies that 29% of households were displaced at least once, and that household-level concentration is governed by the ratio of displacement flow to population rather than by hazard type or income. Recovery capacity, not the hazard, sets how long displacement lasts: a kin network that hosts displaced relatives cuts the displaced stock by 60% and eliminates long-term displacement, and is quantitatively equivalent to a moderate formal aid programme, with the two compounding. Because these mechanisms change duration without changing who bears the burden, policies that target exposure and policies that target recovery are not interchangeable.

## Contributions

1. A methodological result: the widely reported concentration of disaster displacement is a property of event-size distributions, demonstrated with a null model that contains no household vulnerability. Statistics computed at event level cannot identify who is at risk.

2. A household-level model that separates who is displaced from how long they stay, run on a real 17-year event sequence rather than synthetic hazards, and stress-tested across five countries with different hazard mixes and income levels.

3. A quantitative equivalence between informal kin support and formal aid: kin hosting alone matches a moderate aid programme, and the two compound, so informal support is a first-order part of the recovery system rather than a residual.

## 1. Introduction

Disaster displacement is reported as a single number per event: how many people left. That number is the product of two different processes, and it separates them not at all. Some households are in the path of the hazard and some are not; some return within weeks and some never return. A flood that displaces 400,000 people and a flood that displaces 4,000 produce the same kind of record, and both are consistent with radically different distributions of who moved and for how long.

This matters because the two processes call for different policies. Reducing exposure is a matter of land use, early warning, hazard-proofing and evacuation planning. Reducing the duration of displacement is a matter of shelter, cash, rental support, host-family arrangements and the speed of reconstruction. The first determines who is hit; the second determines how long a hit lasts. Evidence that measures only the flow of people per event cannot tell a government which of the two it is buying.

The literature has developed along two largely separate lines. One maps exposure and vulnerability at the level of places: which districts, cities or countries are likely to be affected, given their hazard profile, population density and coping capacity. That work is rich in spatial detail and typically cross-sectional; it says where risk is concentrated but not how long displacement lasts once it begins. The other studies recovery and return in depth, usually as single-case fieldwork or survey panels, and shows that duration depends on assets, social networks, tenure and the pace of reconstruction. That work is rich in mechanism but small in scale, and it rarely connects back to the event sequence that produced the displacement in the first place.

Between the two sits a question neither answers: given the actual sequence of disasters a country experiences over seventeen years, what fraction of households is displaced at any moment, how long does a displacement last, and which mechanism - exposure, capacity or support - governs the difference?

We answer it in three steps. First, we take the most widely reported descriptive fact about disaster displacement, that it is extremely concentrated, with a small share of events accounting for most of the displaced, and ask what that fact can support. It supports very little. A null model that resamples observed event sizes while holding household vulnerability perfectly constant reproduces the same concentration. The headline statistic therefore describes the size distribution of disasters, not the distribution of exposure among households, and event-level inequality is not evidence about who is at risk.

Second, we build a household-level agent-based model in which event sizes come from the observed record and households differ in absorptive capacity, regional hazard exposure and access to kin who can host them. The model separates the flow of displacement from the stock of households currently displaced, and so yields durations rather than totals. It runs on the real event sequence rather than synthetic hazards, and is stress-tested across countries with different hazard mixes and income levels.

Third, we use the model to compare mechanisms on a common scale. A kin network that hosts displaced relatives reduces the displaced stock by about 60% and removes long-term displacement entirely, and this is quantitatively equivalent to a moderate formal aid programme; the two compound rather than substitute.

The claim is deliberately narrow. We do not claim to observe household behaviour in the Philippines or anywhere else. The model is a formal statement of what the available aggregate data imply under explicit assumptions about capacity, support and recovery, and its value lies in making those assumptions visible and testable rather than in estimating parameters nobody has measured. What we do claim is that exposure and duration are separable, that the data most commonly used to argue about exposure cannot bear that weight, and that informal support is a first-order component of the recovery system rather than a residual.

## 2. Data

The empirical base is an event panel assembled from publicly reported disaster displacement records for 2008-2024: 22,119 country-hazard-year records covering 211 countries. Each record carries the country, the year, the hazard type, the number of people displaced, the national population, a hazard intensity score, a coping capacity score, and a flag marking mega-events. Only records with a positive displacement count are retained.

Two properties of the panel shape everything that follows.

The first is the weight of the tail. The median event displaces 120 people; the 90th percentile displaces 9,500; the 99th percentile displaces 420,000; the largest single record displaces 15.2 million. Measured against national population the same gradient holds: the median event displaces 0.0002% of the population, the 99th percentile 0.82%, and the largest event 51%. Any statistic computed over this panel is dominated by a few hundred records, and any model that treats events as comparable will be wrong about the total.

The second is censoring in the other direction. Because only events with positive displacement are recorded, the panel cannot supply hazard frequency. It tells us how large events are, not how often they occur, and it is silent on the events that produced no displacement at all. We therefore take event sizes as observed and treat occurrence as a separate modelling choice, made explicit below rather than buried in a probability distribution.

The panel is used at two levels. Globally it supports the descriptive statistics and the null model in Section 3.1. Nationally it supplies the actual event sequence for the countries we simulate: the Philippines, with 732 recorded events and 71.2 million displacements over the period, is the primary case, and four further countries with different hazard mixes and income levels test whether the results depend on the case.

## 3. Methods

### 3.1 What concentration can and cannot show

The most widely repeated descriptive fact about disaster displacement is that it is extremely concentrated. In our panel the Gini coefficient of displaced people per event is 0.967, and the largest 1% of events account for 67.9% of all displaced people. This is usually read as evidence that exposure is unequal: that a small set of places and populations bear almost all of the burden.

That reading requires a test, and the test is simple. We construct a null model in which no household is more vulnerable than any other. Event sizes are drawn by resampling, with replacement, from the observed size distribution and assigned to the same number of event slots. Households are homogeneous: same capacity, same exposure, same probability of being displaced conditional on being in an affected area. The only thing the null model preserves is the distribution of event sizes.

Under that null the Gini coefficient is 0.973 and the top 1% share is 73.7%, against 0.967 and 67.9% in the data. The observed concentration is not merely reproduced; it is very slightly exceeded by a model in which vulnerability does not vary at all.

The conclusion is narrow and should be stated carefully. It does not show that exposure is equal. It shows that event-level concentration statistics are determined by the size distribution of disasters and carry no information about the distribution of exposure among households. A Gini computed over events cannot distinguish a world of equal risk from a world of unequal risk. Claims about who is at risk require a unit of analysis below the event, which is why the rest of the paper builds one.

### 3.2 A household-level model

The model represents a national population as a set of households, each located in a region, each with an absorptive capacity, and each embedded in a kin network that can host displaced relatives.

**Households.** Each household carries a capacity draw, fixed for the whole simulation, that governs both whether it is displaced by a given event and how quickly it returns. Capacity is heterogeneous across households and correlated within regions, so some places are systematically more fragile than others.

**Events.** Events are taken from the observed national sequence rather than generated: the model replays the 732 recorded Philippine events in their actual order, each with its recorded size, hazard type and year. An event strikes a set of regions with weights given by each region's hazard exposure. Within an affected region, a household is displaced with a probability that rises with the event's intensity and falls with the household's capacity.

**Displacement and return.** Displacement is a state, not a count. A displaced household leaves its home and enters the displaced stock; it returns when a return process fires, at a rate that depends on its own capacity and on the support available to it. Two support mechanisms are modelled explicitly. Formal aid raises the return rate for every displaced household in the affected area. Kin support works differently: a displaced household with a tie to an unaffected household in the same region may be hosted, which takes it out of the displaced stock for as long as it is hosted and shortens the total duration of its displacement.

**Estimation.** The stock of displaced households, not the total ever displaced, is the quantity we report. Mean duration is computed as the stock divided by the annual flow of new displacements. That estimator is unbiased; averaging duration only over households that have already returned is not, because households still displaced at the end of the window are excluded by construction.

**Simulation discipline.** Three choices matter and are stated rather than left implicit. First, scale: at 2,000 households the median event displaces less than one household and the aggregate is driven by rounding, so the model runs at 500,000 households. Second, random number discipline: heavy tails plus a single shared generator produce apparent effects that are artefacts of which draw happened to be large, so capacity, region assignment, event shocks and returns each get their own generator, and scenario comparisons use common random numbers. Third, calibration: parameters are set so that the baseline with no kin network and no aid reproduces the observed aggregate displaced stock, and are then held fixed across every scenario, so the scenarios compare mechanisms under one calibration rather than each being its own estimate.

## 4. Results

### 4.1 A small stock that lasts a long time

Under the baseline - no kin hosting, no aid - 3.72% of Philippine households are displaced at any moment, and 29.2% are displaced at least once across the seventeen years. Mean duration is 1.00 year, and 1.1% of households are still displaced at the end of the window.

Displacement is therefore common but shallow: nearly a third of households experience it, yet the stock at any moment is small. The burden is not in the frequency of the event but in how long it lasts, which is precisely the quantity that event-level data cannot measure.

The contrast with the descriptive statistics is the point of the whole exercise. Event-level Gini is 0.967; household-level Gini in the same population is 0.829. The two numbers describe different objects, and only the second is about people.

### 4.2 Kin support and aid substitute for each other on duration, and compound

| network | aid | stock % | mean stay (years) | trapped % | Gini |
|---------|-----|---------|-------------------|-----------|------|
| none    | 0.0 | 3.72    | 1.00              | 1.1       | 0.829 |
| none    | 0.5 | 1.54    | 0.42              | 0.0       | 0.841 |
| none    | 1.0 | 0.77    | 0.21              | 0.0       | 0.843 |
| kin     | 0.0 | 1.49    | 0.40              | 0.0       | 0.841 |
| kin     | 0.5 | 0.75    | 0.20              | 0.0       | 0.843 |
| kin     | 1.0 | 0.38    | 0.10              | 0.0       | 0.844 |

Three things in that table.

First, a kin network alone is almost exactly equivalent to a moderate formal aid programme: a displaced stock of 1.49% against 1.54%, and a mean duration of 0.40 years against 0.42. The informal mechanism is not a weaker version of the formal one. At this scale it does the same work.

Second, the two mechanisms compound. Together they give 0.75% and 0.20 years, well below either alone. The combination is sub-multiplicative - multiplying the two separate effects would predict 0.61% - so the mechanisms overlap rather than add cleanly, but they clearly reinforce.

Third, long-term displacement disappears as soon as either mechanism is present. The 1.1% of households still displaced at the end of the window falls to zero with kin hosting alone. This is the sharpest policy-relevant result in the paper: the persistent, chronic tail of displacement is not produced by the hazard but by the absence of any recovery mechanism.

Across the whole grid, household Gini moves only between 0.829 and 0.844. These mechanisms change how long people are displaced, not who bears the burden.

### 4.3 The pattern is not Philippine

| Country       | events | ever displaced % | stock % | Gini  |
|---------------|--------|------------------|---------|-------|
| Philippines   | 732    | 29.2             | 3.72    | 0.829 |
| Indonesia     | 2,570  | 1.9              | 0.11    | 0.988 |
| India         | 770    | 2.5              | 0.29    | 0.983 |
| Colombia      | 942    | 6.7              | 0.23    | 0.946 |
| United States | 1,394  | 5.1              | 0.49    | 0.960 |

The same frozen model, run on each country's own event sequence, produces radically different levels of household concentration. Indonesia has three and a half times the Philippines' number of events and the highest concentration in the set, because each of its events is small relative to its population: the tail is drawn repeatedly but each draw reaches few people. The Philippines accumulates 71.2 million displacements against a population of 113 million, so the load reaches a large share of households and concentration falls.

The determinant is the ratio of cumulative displacement flow to population, not hazard type and not income level. The Philippines is the outlier in the other direction from what the event statistics would suggest: the highest total burden in the set and the lowest concentration.

### 4.4 Where people recover matters more than where they are hit

The final test concerns space. In the baseline, returning households return to their own region. If instead households may return anywhere in the country, household Gini rises from 0.829 to 0.929, with the same event sequence and the same capacity distribution.

The intuitive expectation is that the geography of the hazard generates concentration: events cluster, so displacement clusters. The model says the opposite. With recovery confined to the origin region, displacement is spread across households because each event's burden stays where it landed and dissipates through return. Concentration appears when recovery is unrestricted, because households that can leave do leave and the ones that cannot accumulate.

Geography enters the system through the recovery process, not through the hazard. This is the result that most needs an empirical test, because it is the one a policy could act on and the one our data cannot directly confirm.

## 5. Discussion

The paper separates two things that are usually reported as one. Who is exposed is a property of where households sit relative to hazards, and it is fixed by land use, warning systems and evacuation capacity. How long a displacement lasts is a property of what a household has to return to, and it is fixed by shelter, cash, tenancy, reconstruction and the willingness of relatives to host. The first cannot be inferred from the second, and neither can be inferred from the event record.

Three implications follow.

First, the descriptive statistic that organises much of the public discussion of disaster displacement carries no information about the distribution of risk among people. A Gini computed over events is a statement about the size distribution of disasters. Using it to argue that a particular population bears an unequal burden is a category error, and one that a null model exposes in a few lines of code. We would suggest that event-level concentration statistics be reported as descriptions of the hazard record and not as evidence about vulnerability.

Second, informal support is infrastructure. A kin network that hosts displaced relatives performs the same function, at the same magnitude, as a moderate formal aid programme. Treating host families as a stopgap, or designing assistance on the assumption that households are atomised, misreads the system that is actually doing the work. Programmes that support hosting - space, rent, food, compensation for hosts - are not soft alternatives to cash transfers; on these numbers they are cash transfers.

Third, the geography of recovery is a lever. Concentration in the model is generated not by where hazards strike but by who is able to leave and return. Interventions that widen the set of places a household can return to, or that hold households in place until their origin is habitable, move the concentration statistic in opposite directions. That is a policy choice, and it is invisible in data that record only how many people left.

## 6. Limitations

The model is calibrated, not estimated. No parameter is identified from household microdata, because none exists at the required scale. Parameters are set so that the baseline reproduces the observed aggregate displaced stock and are then held fixed; the scenarios are comparisons under one calibration, not independent estimates. Absolute levels should be read as implications of that calibration rather than as measurements.

There is no out-of-sample validation. The model reproduces the aggregate to which it was calibrated, and the five-country exercise is a consistency check across different event sequences, not a test against an independent outcome. A genuine validation would require household panel data on displacement duration, which we do not have.

The kin network is stylised. Hosting capacity is bounded, ties are fixed, there is no reciprocity, no dissolution of ties and no remittance channel; support operates only through hosting. Real kin support includes cash, food, labour and information, all of which are absent here, so the estimated equivalence with aid is a lower bound on what informal support does.

Aid is modelled as a uniform increase in the return rate for displaced households in the affected area. It is not targeted, not timed to the recovery cycle, and not subject to the delivery failures that dominate real programmes.

Regions are synthetic: forty units with unequal population and hazard exposure, not Philippine administrative units. Hazard exposure weights are derived from the event record itself, so exposure and hazard are not independently identified.

The event panel is censored to positive events, so hazard frequency is taken from the record rather than modelled. Displacement is binary at the household level, with no partial displacement, no onward or secondary displacement, no mortality, no asset loss and no income dynamics. Person-level displacement counts are converted to households using a fixed household size, and the results inherit that conversion's uncertainty.

Finally, the direction of the spatial result in Section 4.4 is sensitive to how return is specified, and we report it as a hypothesis the model generates rather than as a finding the data confirm.

## 7. Conclusion

Disaster displacement has two inequalities: one in who is exposed and one in how long they stay. Event-level data can speak to neither, and the statistic most often used to speak to the first is a description of the second's absence. A household-level model built on the real event record shows that duration, not exposure, is where the recoverable variation lies, that informal support is quantitatively equivalent to formal aid, and that the two reinforce each other. The chronic tail of long-term displacement is not a property of hazards. It is a property of the absence of anything to return to.

## Data and code availability

The model is implemented in Python with Mesa, numpy and pandas, in the notebook `abm_displacement.ipynb`. All event data are drawn from publicly reported disaster displacement records; the processed panel is cached locally as a parquet file. Random number generators are separate per mechanism and scenario comparisons use common random numbers, so results are reproducible from a fixed seed. Run time for the full scenario grid is a few minutes on a laptop.

## References and sources

1. Internal Displacement Monitoring Centre. Global Report on Internal Displacement 2026. https://www.internal-displacement.org/global-report/grid2026/
2. Internal Displacement Monitoring Centre. Global Internal Displacement Database. https://www.internal-displacement.org/database/
3. Exploring interactions between socioeconomic context and natural hazards on human population displacement. Nature Communications, 2023. https://www.nature.com/articles/s41467-023-43809-8
4. Societal determinants of flood-induced displacement. PNAS, 2024. https://doi.org/10.1073/pnas.2206188120
5. Household Displacement and Return in Disasters: A Review. Natural Hazards Review, 2023. https://ascelibrary.org/doi/10.1061/NHREFO.NHENG-1930
6. RecovUS: An Agent-Based Model of Post-Disaster Household Recovery. Journal of Artificial Societies and Social Simulation, 2020. https://www.jasss.org/23/4/13.html
7. Agent-Based Modeling of Behavioral Housing Recovery Following Disasters. Computer-Aided Civil and Infrastructure Engineering, 2012. https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8667.2012.00787.x
8. Agent-based modelling of post-disaster recovery with remote sensing data. International Journal of Disaster Risk Reduction, 2021. https://doi.org/10.1016/j.ijdrr.2021.102285
9. Climate Change and Migration: New Insights from a Dynamic Model of Out-Migration and Return Migration. American Journal of Sociology, 2020. https://www.journals.uchicago.edu/doi/10.1086/709463
10. Agent-based simulation of socio-technical interactions during community disaster recovery. International Journal of Disaster Risk Reduction, 2026. https://doi.org/10.1016/j.ijdrr.2026.106174



    
## Figures

![Kin support and formal aid, by scenario](fig1_kin_aid.jpg)

Figure 1. Displaced stock and mean duration of displacement by aid level, with and without a kin network. Philippines, 500,000 households, 2008-2024.

![Household concentration across five countries](fig2_countries.jpg)

Figure 2. Household-level Gini against the share of households ever displaced. Five countries, same frozen model.
