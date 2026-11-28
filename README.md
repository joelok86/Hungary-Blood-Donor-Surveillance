# Hungary-Blood-Donor-Surveillance
Independent epidemiological analysis of published Hungarian blood donor surveillance data using R
# West Nile Virus Surveillance in Hungary
Independent epidemiological analysis of published Hungarian blood donor surveillance data using R.
https://pubmed.ncbi.nlm.nih.gov/35395048/

## Project Overview

This project examines the geographical distribution of West Nile virus (WNV) seroprevalence among blood donors in Hungary and its association with cumulative reported WNV incidence across 20 Hungarian regions. (2004 - 2019)

## Objectives

- Estimate regional WNV IgG seroprevalence and 95% confidence intervals.
- Examine the association between cumulative WNV incidence (2004–2019) and seroprevalence in 2019.
- Visualize geographical patterns of WNV exposure and reported disease incidence.


## Methods

- Data cleaning and harmonization
- Descriptive epidemiological analysis
- Seroprevalence estimation
- Wilson 95% confidence intervals
- Simple linear regression
- Geospatial visualization using NUTS-3 regional boundaries

## Findings

- Regional WNV seroprevalence ranged from 0% to 10.7%.
- Cumulative WNV incidence was positively associated with regional seroprevalence (β = 0.473; 95% CI: 0.164–0.782; p = 0.0048).
- Cumulative incidence explained 36.5% of the observed regional variation in seroprevalence.

## Tools

- **Programming:** R
- **Data manipulation:** dplyr, tidyr, readxl
- **Data visualization:** ggplot2, patchwork
- **Spatial analysis:** sf
- **Statistical analysis:** binom, base R
- **Reproducible reporting:** R Markdown

## Limitations

The analysis is ecological and based on blood donor surveillance data, which may not represent the general population. Unequal regional sample sizes, potential spatial dependence and unmeasured confounding should be considered when interpreting the findings.


[View the analysis (PDF)](wnv_analysis.pdf)

