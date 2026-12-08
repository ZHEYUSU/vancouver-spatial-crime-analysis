# Vancouver Graffiti and Commercial Break-ins

An ECON 326 group project at the University of British Columbia exploring the spatial association between graffiti and commercial break-ins in Vancouver. My primary contributions focused on data preparation, spatial matching, regression modelling, and visualization. This repository presents my independently revised and extended version of the original course project.

## Workflow

1. Download the original crime and graffiti data from the sources below. Save them as `crimedata_csv_AllNeighbourhoods_AllYears.csv` and `graffiti.xlsx` in the project folder.
2. Run `data_cleaning.Rmd` in RStudio to generate the cleaned datasets. Required packages: `readxl`, `writexl`, and `tidyverse`.
3. Run `Vancouver Graffiti Breakins.rmd` for spatial matching, regression analysis, visualization, and model diagnostics. Required packages: readxl, tidyverse, sf, knitr, broom, sandwich, lmtest, and modelsummary.

The cleaned files are included, so you can skip steps 1–2 to use them directly. Current source downloads may differ from the original snapshots.

## Cleaned Data

- `crime_clean.csv` — Commercial break-in records.
- `graffiti_clean.xlsx` — Graffiti counts and coordinates.

## Spatial Data Construction

```mermaid
flowchart LR
    A["Commercial break-in records"] --> B["Aggregate to block-year level"]
    B --> C["Construct representative block location"]
    C --> D["Create 150 m buffer"]
    D --> E["Spatially match graffiti observations"]
    E --> F["Sum nearby graffiti counts"]
    F --> G["Block-year analysis dataset"]
```

Commercial break-ins are aggregated to the block-year level for 2018-2024. A representative location is constructed for each block, and graffiti counts within a 150-metre buffer are summed to measure nearby graffiti exposure. Because the available graffiti data represent a single snapshot, the same graffiti measure is used across years for a given block.

## Empirical Strategy

```mermaid
flowchart TD
    A["Level-level OLS"] --> B["Log-log OLS"]
    B --> C["Add Neighbourhood FE"]
    C --> D["Add Year FE"]
    D --> E["Main specification"]
    E --> F["Day-Night interaction"]
    E --> G["Logistic regression"]
    F --> H["Time-of-day heterogeneity"]
    G --> I["Probability of any break-in"]
    E --> J["Specification checks"]
    J --> K["Robust and clustered SE"]
```

The first four specifications progressively build the main OLS specification. The Day–Night interaction examines heterogeneity by time of day, while the logistic model studies the probability that any commercial break-in occurs. Regression diagnostics, a simplified White's test, and Cook's distance are used to assess the main specification. Ordinary, heteroskedasticity-robust, and neighbourhood-clustered standard errors are compared to evaluate the robustness of the main finding.

## Key Findings

- Constructed a balanced panel of 20,643 block-year observations across 2,949 blocks from 2018 to 2024.
- Found a positive association between nearby graffiti and commercial break-ins after controlling for neighbourhood and year fixed effects.
- Identified a stronger estimated association at night than during the day.
- The main coefficient remains statistically significant after adjusting for heteroskedasticity and potential within-neighbourhood error correlation.

## Limitations

The graffiti data represent a single snapshot, and the sample is restricted to blocks with at least one recorded commercial break-in during the study period. The findings reflect spatial associations rather than causal effects.

## Data Sources

[VPD GeoDASH](https://geodash.vpd.ca/opendata/) | [City of Vancouver Graffiti](https://opendata.vancouver.ca/explore/dataset/graffiti/information/)
