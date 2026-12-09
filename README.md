# Gym member churn prediction and the NextMoment retention programme

> Group project for QBUS6600 Data Analytics for Business Capstone, University of Sydney, 2026 (4 members).
> **My contribution:** I designed the NextMoment retention programme. This covered the risk tiers and offers, the cost-benefit and break-even analysis, the sensitivity checks and the randomised pilot design (notebook Section 13, report Section 4).

## The problem

The client is a premium health and fitness club operator with tens of thousands of members. Each month it loses almost as many members as it signs up. Management wanted to cut monthly attrition by half a percentage point, which would be worth more than $1 million a year.

The project asked two questions:
- Which members are likely to cancel in the next 90 days?
- How much is it worth spending to keep them?

## Approach

1. **Features.** We built 43 predictors from two years of each member's history before the cutoff date: attendance, bookings, purchases, tenure, household activity and postcode demographics.
2. **Models.** We compared seven candidates: logistic regression, random forest, three XGBoost variants, LightGBM and CatBoost, plus two stacking ensembles.
3. **Evaluation.** Members of the same household were always kept in the same fold. The split was 70/15/15 and stratified by household. Thresholds were chosen from out-of-fold predictions, and F1 was the selection metric.
4. **Retention programme.** We turned the model scores into risk tiers, costed an offer for each tier and estimated the net benefit against random targeting.

## Results

The selected random forest flags fewer than 1 in 5 members but finds 55% of the members who later cancel. On the held-out internal test set it scored F1 0.306 and ROC AUC 0.78.

![Churn rate by risk score band](figures/churn_by_risk_band.png)

Tenure, household activity and attendance recency were the strongest predictors.

![Feature importance](figures/feature_importance.png)

## NextMoment retention programme

| Tier | Risk score | Share of members | 90-day churn | Action |
| --- | --- | --- | --- | --- |
| 1 | 0.70 and above | 2% | 39% | Coach phone call plus a free personal training session or experience pass |
| 2 | 0.47 to 0.70 | 16% | 19% | Personalised activity suggestion plus a café voucher |
| Other | Below 0.47 | 82% | 4% | Business as usual |

Two extra offers apply to both tiers. Members whose household activity has dropped get a family class pass. Members approaching contract renewal get a month-9 progress review.

- **Targeting value:** the programme reaches about 3x as many would-be churners as contacting the same number of members at random (roughly 1,000 vs 350 per quarter).
- **Economics:** at a 10% save rate, the estimated net benefit is roughly $38,000 per quarter after about $59,000 in programme costs. Break-even is a 6.1% save rate, compared with 18.0% for random targeting.
- **Sensitivity:** the result depends most on how long retained members stay. With 3 extra months the programme loses money; with 9 extra months the net benefit more than doubles.
- **Pilot design:** a household-randomised 50/50 pilot over about 7 months. That gives 80% power to detect a 10% relative drop in churn (about 5,600 members per group).

![NextMoment net benefit by save rate](figures/nextmoment_net_benefit.png)

## Repository contents

```
notebooks/churn_model_and_nextmoment.ipynb   full modelling and programme notebook (charts kept, data outputs removed)
figures/                                     key charts used above
```

## Data

The member data was supplied by the client for coursework and **is not included**. Data outputs were removed from the notebook. Only aggregate charts remain. The client is not named, and the business inputs in the retention section are illustrative round figures. The notebook expects the original files in `data/`, so it will not run without them.

## Tools

Python, pandas, scikit-learn, XGBoost, LightGBM, CatBoost, Matplotlib
