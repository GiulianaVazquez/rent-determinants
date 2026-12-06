# Determinants of Rent Across Neighborhoods in Major U.S. Cities

How are household income, education, and employment related to rent in major U.S. cities?

I analyzed American Community Survey microdata (IPUMS USA) for Chicago, New York City, and San Francisco from 2019 to 2023, processing 522K renter households and filtering to 106K valid records.

## Key findings

- Income, education, and employment were all positively associated with rent (p<0.001), and results held across all 6 models
- A college degree was linked to ~21% higher rent
- Effects were strongest in New York City and San Francisco and smaller in Chicago

## Method

- 6 regression models with PUMA and year fixed effects
- Robustness checks using log income and a $300K income cap
- Built in R (dplyr, fixest, ggplot2)

## Files

- `rental_market_analysis.Rmd`: full analysis code
- `rental_cleaned_data.csv`: cleaned dataset
- `rent_determinants_paper.pdf`: full paper
- `rent_determinants_presentation.pdf`: final presentation
