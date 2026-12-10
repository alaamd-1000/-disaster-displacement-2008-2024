# Two kinds of inequality in disaster displacement

A household-level agent-based model of disaster displacement in the Philippines, 2008-2024.

Disaster displacement is reported as one number per event: how many people left. That number
mixes two different questions - who was exposed, and how long they stayed - and answers
neither. This project separates them.

## What it finds

- **The headline inequality is not about people.** The event-level Gini of displaced people is
  0.967, with the top 1% of events accounting for 67.9% of all displaced. A null model that
  resamples the same event sizes with no household vulnerability at all reproduces it (0.973).
  Event-level concentration describes the size distribution of disasters, not exposure.
- **Displacement is common but shallow.** In the baseline, 29.2% of Philippine households are
  displaced at least once over 17 years, but only 3.72% are displaced at any moment, and mean
  duration is 1.00 year. The burden is duration.
- **Informal support is infrastructure.** A kin network that hosts displaced relatives cuts the
  displaced stock from 3.72% to 1.49% and mean duration from 1.00 to 0.40 years. A moderate
  formal aid programme does the same work (1.54%, 0.42 years), and the two compound (0.75%,
  0.20 years).
- **Long-term displacement disappears with either mechanism.** The 1.1% of households still
  displaced at the end of the window falls to zero once kin hosting or aid is present.
- **Concentration is set by flow relative to population.** Running the same frozen model on five
  countries gives household Ginis from 0.829 (Philippines) to 0.988 (Indonesia), tracking
  cumulative displacement flow divided by population rather than hazard type or income.
- **Where people recover matters more than where they are hit.** Allowing return anywhere in the
  country instead of the origin region raises household Gini from 0.829 to 0.929.

## Files

- `abm_displacement.ipynb` - the model and every experiment in this paper, one cell per step.
- `paper.md` - the full write-up.
- `raw/events_cache.parquet` - the processed event panel (22,119 records, 2008-2024).

## Running it

Python 3 with Mesa 3.5.1, numpy 2.5.1 and pandas 2.3.3. Open the notebook in VS Code or
Jupyter and run the cells in order. The full scenario grid takes a few minutes on a laptop.

Random number generators are separate for capacity, region assignment, event shocks and
returns, and scenario comparisons use common random numbers. Results are reproducible from a
fixed seed.

## Status

Draft, December 2026. Figures are not yet generated. Comments welcome.
