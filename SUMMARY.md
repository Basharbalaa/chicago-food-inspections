# Predicting Which Chicago Restaurant Inspections Will Fail
**One-page summary** | Bashar Bala

## The question
Chicago has more restaurants than inspectors can visit often. If past data can show which inspections are most likely to end in a fail, the riskiest ones can be visited first. I tested whether that is possible, using the City of Chicago's public inspection records (about 318,000 inspections, 2010 to 2026).

## What I did
- **Cleaned the data.** I kept restaurants and the three real results (Pass, Pass w/ Conditions, Fail). Visits where no real inspection happened were removed.
- **Tested it like real life.** The models learned from 2014 to 2022 and were tested on 2023 to 2025, which they had never seen.
- **Used each restaurant's past.** For every inspection, I looked only at that restaurant's earlier inspections: how often it failed, how many inspections it had, and how long since the last one. I checked on real restaurants that no information from the future got in.
- **Compared two models.** Logistic regression and a random forest.
- **Looked at areas.** Fail rates by ZIP code, with a check that the differences are not just caused by the type of inspection.

## What I found
- **About 74% of inspections pass.** A model that says "pass" for everyone is right 74% of the time and learns nothing, so I used better measures.
- **A restaurant's own record is the best clue.** Using only the risk category, inspection type and month, the models were barely better than guessing. Adding the restaurant's history gave the biggest improvement.
- **The riskiest 10% really are riskier.** In the test years, the 2,500 or so inspections the model rated riskiest failed **43%** of the time, against **26%** overall. That is about 430 more fails found than picking at random.
- **The two models performed about the same.**
- **Area matters.** Fail rates ranged from about 14% to 35% across 58 ZIP codes. The lowest were downtown and near the airports. The gap stays when only routine inspections are compared.
- **Patterns change over time.** License inspections failed 37% of the time in the training years and 25% in the test years. A time-based test showed this. A random split would have hidden it.

## What it means
The model is a way to decide where to look first, not a way to tell that a restaurant will fail. Even in the riskiest group, more than half of the inspections pass. It would be most useful as one input for planning inspection visits, and it would need to be checked and updated regularly, because patterns shift.

## Limits
- The models are only moderately accurate.
- Restaurants that closed leave the data, so the models mostly learn from survivors.
- I counted "Pass w/ Conditions" as not failed. That is a choice, and I did not test the other one.
- The map shows where inspections fail, not why.
- The newest months of 2026 look incomplete, so I left them out.

## Tools
Python (pandas, scikit-learn, matplotlib) in Google Colab. Full code, notebooks and a longer report are in this repo.

*I worked through this project step by step with Claude as a guide.*
