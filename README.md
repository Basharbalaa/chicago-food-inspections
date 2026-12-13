# chicago-food-inspections
Predicting restaurant food-safety inspection outcomes in Chicago
# Predicting Which Chicago Restaurant Inspections Will Fail
 
**Author:** Bashar Bala
**Data:** City of Chicago Food Inspections (dataset 4ijn-s7e5), downloaded November 2026
 
## 1. The question
 
Chicago has more restaurants than inspectors can visit often. If past data can show which inspections are most likely to end in a fail, the riskiest ones could be visited first. This project asks: **can we predict whether a restaurant inspection will end in a fail, using only what is known before the inspection happens?**
 
## 2. The data
 
The full file has 318,244 inspections, from January 2010 to November 2026. My first download was cut off by a server error and contained only 102,898 rows, with an error message saved in the last rows. I found this by looking at the end of the file, downloaded the data again, and checked that no month was missing.
 
## 3. Cleaning, and why
 
- **Restaurants only** (215,955 inspections). Schools, groceries and daycares are inspected under different conditions.
- **Only three real results: Pass, Pass w/ Conditions and Fail** (185,545 inspections). Results like "No Entry" and "Out of Business" mean no real inspection happened, so they say nothing about the kitchen.
- **Target:** Failed = 1 for a Fail, and 0 for a Pass or Pass w/ Conditions. Around 2018 the share of Pass w/ Conditions jumped from about 10% to over 40% of inspections, while plain Pass fell by about the same amount. Fail stayed near 19%. I do not know why the labels shifted. Because Fail kept the same share, I used it as the target. This is a choice, and some conditions may be serious.
- **Follow-up visits were removed as things to predict.** Re-inspections happen because of an earlier visit, and only 7% to 11% of them fail, against 22% to 34% for other types. If they were included, about 1 in 5 inspections would be easy "pass" cases, and the scores would look better than they are. I kept them as history, because "failed, then passed the re-inspection" says something about a restaurant. My first filter missed some follow-up types written in a different case (like "Re-inspection"). I found this from the model weights, fixed it, and the scores barely changed.
- **2026 was left out of the test.** From July to October 2026, there are about 14% to 38% fewer inspections than in the same months of 2025, so the newest months may be incomplete.
 
## 4. Method
 
- **Time-based split.** The models learned from past inspections and were tested on 2023 to 2025 (25,322 inspections). A random split would let the model see inspections from the same period it is tested on. The time split is also how the model would be used in real life.
- **Baseline.** About 74% of test inspections pass, so a model that always says "pass" is right 74% of the time and learns nothing. I used two other measures. ROC AUC shows how well the model ranks failed inspections above passed ones (0.5 is guessing, 1.0 is perfect). The second is the fail rate among the 10% of inspections the model rates riskiest.
- **Models.** Logistic regression, which is simple and easy to explain, and a random forest, which can find combinations of features.
- **Features, first version:** the risk category, the type of inspection, and the month.
- **Features, second version:** each restaurant's earlier record: its past fail rate, how many inspections it had before, and days since its last one. Each inspection only uses earlier inspections of the same restaurant. I checked one real restaurant row by row to make sure nothing from the future leaked in.
- **Training years.** I compared starting years on a practice exam inside the training data (learn from 2010 to 2020, check on 2021 to 2022), never on the test years. Starting in 2014 scored a little better, so the final models learned from 2014 to 2022.
 
## 5. Results
 
| Model | ROC AUC | Fail rate in the riskiest 10% |
|---|---|---|
| Overall fail rate in the test years | | 26.2% |
| Logistic regression, no history | 0.556 | 26.9% |
| Random forest, no history | 0.557 | 28.7% |
| Logistic regression, with history, all years | 0.586 | 36.1% |
| Random forest, with history, all years | 0.596 | 38.3% |
| Logistic regression, with history, from 2014 | 0.600 | 43.2% |
| Random forest, with history, from 2014 | 0.606 | 43.2% |
 
- The models using only risk, inspection type and month were barely better than guessing.
- A restaurant's own history gave the biggest improvement. The most used feature was its past fail rate.
- In the final models, the riskiest 10% of inspections (about 2,500) failed 43% of the time, against 26% overall. That is roughly 430 more fails than picking at random.
- The two models performed about the same. The differences are small.
 
## 6. Differences by area
 
I calculated the fail rate for each ZIP code that had at least 100 inspections (58 ZIP codes, normal inspections from 2014 to 2025).
 
- Overall fail rates ranged from about 14% to 35%.
- Complaint and license inspections fail more often, and some areas get more of them. To check this, I used routine inspections only. The gap stayed: about 12% to 33%. So the area difference is not just caused by inspection mix, though in four of the highest ZIP codes, more than half the inspections were not routine ones, which adds a few points to their rates.
- The lowest rates were in downtown ZIP codes and in two ZIP codes that appear to cover the airports. I have not confirmed this.
- The map shows where inspections fail. It does not explain why.
 
## 7. What changes over time
 
`License` inspections failed 37% of the time in the training years and 25% in the test years. A random split would have hidden this. Patterns in this data change, so a model like this would need to be checked and updated regularly.
 
## 8. Limits
 
- The models are only moderately accurate. Even in the riskiest group, more than half of the inspections pass.
- Restaurants that closed disappear from the data, so the models mostly learn from restaurants that survived.
- Counting Pass w/ Conditions as "not failed" is a choice. I did not test the other choice.
- I treated "Tag Removal" and "Recent Inspection" as follow-up visits because their fail rates look like re-inspections. That is a judgement.
- The models use only what is in this dataset. They do not know the real condition of a kitchen.
 
## 9. What I would do next
 
- Test the other way of counting Pass w/ Conditions.
- Add a shaded map of ZIP code boundaries.
- Check whether the findings still hold when 2026 is complete.
 
## Files
 
Notebooks 01 to 05 in this repo, in order: first look, cleaning, time split and first models, history features, area map. The data file is not included because it is large.
 
I worked through this project step by step with Claude as a guide.
 
