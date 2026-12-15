# Predicting Chicago Restaurant Inspection Failures
 
Can past inspection data help decide which restaurant inspections are most likely to end in a fail, so the riskiest ones can be visited first? This project tests that question with the City of Chicago's public food inspection records.
 
## Data
City of Chicago Food Inspections (data.cityofchicago.org, dataset 4ijn-s7e5). About 318,000 inspections from 2010 to November 2026. The data file is not in this repo because it is large. You can download it from the City of Chicago website.
 
## Main results
About 74% of the test inspections pass, so always guessing "pass" is right 74% of the time. ROC AUC shows how well a model ranks risky inspections above safe ones (0.5 is guessing). The last column is the fail rate among the 10% of inspections the model rates riskiest.
 
| Model | ROC AUC | Fail rate in the riskiest 10% |
|---|---|---|
| Overall test fail rate | | 26% |
| Logistic regression, no history | 0.556 | 27% |
| Random forest, no history | 0.557 | 29% |
| Logistic regression, with history | 0.600 | 43% |
| Random forest, with history | 0.606 | 43% |
 
- The models were tested on 2023 to 2025 inspections. They learned only from earlier years.
- A restaurant's own history (its past fail rate, number of earlier inspections, days since the last one) gave the biggest improvement.
- The riskiest 10% of inspections failed 43% of the time, against 26% overall.
- Fail rates differ a lot by area, from about 14% to 35% across 58 ZIP codes.
- Patterns change over time: license inspections failed 37% of the time in the training years and 25% in the test years.
 
## Where to find things
- **SUMMARY.md**: a one-page summary in plain words.
- **REPORT.md**: the full report, with every decision, the reasons for it, and the limits.
- **Notebooks, in order:** 01 first look at the data, 02 cleaning and the target, 03 time split and first models, 04 history features and the final test, 05 map by ZIP code.
- **fail_rate_by_zip.png**: the map of fail rates by ZIP code.
 
## Limits
- The models are only moderately accurate. Even in the riskiest group, more than half of the inspections pass.
- The map shows where inspections fail, not why.
- Restaurants that closed disappear from the data.
- Counting "Pass w/ Conditions" as not failed is a choice.
 
## How to run it
The notebooks were written for Google Colab. Put the downloaded data file in a Google Drive folder called `chicago-inspections` and run the notebooks in order.
 
I worked through this project step by step with Claude as a guide.
 
