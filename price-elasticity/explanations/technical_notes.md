# Technical Notes: Kettlerock Price Elasticity Modeling Decisions

*Prepared for: Data Science Manager Review*

## The Question and Why Elasticity

The original question from Mara is essentially: are we priced right across our portfolio of SKUs? She also wanted to know how price changes impacted sales, substitutions, competition, and how events like promos and season impact sales as well. Price elasticity estimates how demand changes due to price movements, so this was the ideal choice for modeling this problem. The traditional price elasticity model uses the coefficient of independent variable price to determine it's effect on the dependent variable sales, and we can log both of these so it's interpreted as the percent change in price on the percent change on sales. We tested several types of elasticity models and landed on a Hierarchical Bayesian model due to the partial pooling for categories which helps SKUs with less data, and the uncertainty that helps with determining our confidence for each products price change.

## The Data

SKU x region x week
22 SKUs, 3 regions, 104 weeks, 8 categories

Data notes:

- Seasonal SKUs enter and leave the assortment throughout the year
- Amber has a declining price trend, THC has a rising price trend
- The Kettlerock Lager 6-pack has almost no price variation
- Our competitor Hawkstone comps only for IPA, Lager, Stout

We found only 97.5% of price variance is due to differences in SKU and region. So only 2.5% of price variation is just due to the price of SKUs changing, and the within-entity correlation of price with promo is -0.42. This makes the entire analysis more difficult since the variation we can estimate outside of these three factors is smaller.

## Our initial naive model and why it failed

The initial model was a pooled OLS model and it gave a positive elasticity, saying that sales and price moved together, so as price increases, sales increases as well (or vice versa). This is due to our premium SKUs being priced higher and selling more, a common thing. We added controls and category slopes for the next model but left out SKU effects, so IPA, Lager, Stout, and Wheat came out near zero or position, and Amber dropped to -7 since price and trend are nearly collinear with Amber. Just because the r-squared increased, the elasticity didn't improve. We then found that 97.5% of our price variation amongst SKUs was due to the regions and price differences between SKUs, so our 3rd model was fixed effects using SKU x Region entities to model the final 2.5% of price variation. This model passed the sniff test of negative elasticities and reasonable confidence intervals. At this point we felt we had something good and reliable, but wanted to keep searching in case there was something better out there.

## The Modeling Ladder

Each model fixes a specific problem from the model before it.

| Model | What it adds | Problem it addresses | What I expect to see |
|---|---|---|---|
| M1 Pooled OLS | Nothing, log-log baseline | None, it's our baseline | Positive Elasticity |
| M2 OLS + controls, by category | Season, promo, region, trend, category slopes | Omitted controls | Mostly negative slopes, maybe some positive and still off |
| M3 Fixed effects, SKU x region | Entity intercepts | Between-SKU/Region confounding | Sensible negative elasticities |
| M4 2SLS, Hawkstone instrument | Instrumented price | Price responding to demand | Close to M3, perhaps wider CIs, but only for a few categories |
| M5 GAM, by category | Flexible price curve | Is elasticity constant? | Mostly straight lines for our use case |
| M6 Double ML, by category | ML nuisance models | Nonlinear confounding | Unstable where price tracks trend, which we know it does in several of our categories. |
| M7 Hierarchical Bayes, by SKU | Partial pooling + uncertainty | Thin data per SKU | Agrees with M3, honest intervals |

We inititally tested pooled OLS to just get a baseline, which we knew was going to be wrong. We wanted to test several models and show the improvement as we improved the models. The ask for for SKU-level modeling, but there was too much noise at the SKU level and we were more confident in our category-level modeling. We switched back to SKU-level modeling for Hierarchical Bayesian model since we can used shared aspects of the SKUS within categories.

For M2 we added controls which fixed the sign, but the model still had issues. Then we moved to fixed effects, which we initially hypothesized to be the best model, since we knew there were discrepancies by SKU and region. This model performed well according to our expectations. The next model used our competitor Hawkstone as an instrument and used 2SLS as the model type. Despite sharing input costs like barley, aluminum, and freight with Hawkstone, we knew that it was not going to be our official model, because we could only estimate a few categories here, but it performed similartly to fixed effects. Model 5 was GAM, which could estimate non-linear effects, and it picked up some non-linear effects and performed well, but most of what we have are straight lines. The next model was Double ML, since the price changes were not random, this could pick up that confounding aspect. It didn't perform as well due to price trending with time. The final model was Hierarchical Bayesian, which helped with partial pooling and uncertainty. The model agreed with the fixed effects model but added some additional features like uncertainty and SKU-level estimates, so we went with it.

## The Amber and THC Issues

Amber and THC are moving in opposite directions and demand is not responding to price, it's responding to time. If you control for trend, there is basically no movement in demand from price fluctuations. If we look at the models, the estimates move wildly. THC saw estimates as high as 0 and as low as -11. We kept them in the model and reported low confidence. These two categories especially need a controlled price test to determine where the price should sit. The declining popularity of Amber and inclining popularity of THC play an important role here and the model cannot precisely find a price. We cannot just drop them from the model because of bad results, we keep them in and explain that they have an identification failure since the instability across models is apparent.

## Results Across Models

Elasticities by category. M1 pooled: +0.072. M7 values are from the first clean run, update after the season-effect fix.

| Category | M2 OLS | M3 FE (Spec A) | M4 2SLS | M5 GAM | M6 DML | M7 HB |
|---|---|---|---|---|---|---|
| Amber | -7.06 | -2.75 | n/a | -2.31 | -5.46 (CI spans 0) | -2.18 |
| IPA | +0.07 | -1.67 | -1.52 | -1.51 | -1.13 | -1.69 |
| Lager | +0.28 | -1.76 | -2.27 | -1.25 | -1.72 | -1.65 |
| Mixed | -1.03 | -1.61 | n/a | -1.53 | -2.31 | -1.56 |
| Sour | -1.59 | -0.71 | n/a | -1.81 | -1.44 | -0.83 |
| Stout | +0.00 | -1.08 | -1.66 | -1.05 | -0.74 | -1.13 |
| THC | -0.28 | -0.14 | n/a | +0.00 | -10.98 | -0.75 |
| Wheat | +1.29 | -1.76 | n/a | -2.47 | -0.38 (CI spans 0) | -1.83 |

Fixed Effects (M3) and Hierarchical Bayes (M7) are nearly identical on 6 of 8 categories. They disagree on Sour and Wheat, and Lager across GAM/DML. Agreement between models is weak evidence since they share assumptions. See forest-plot figure below:

![alt text](image.png)

## Model-Specific Notes

- **Fixed effects:** the original pooled slope (+0.43) was a specification problem, fixed by category slopes plus Amber/THC trends (Spec A vs week effects in Spec B agree). `is_promo` went to about 0 once price slopes were right, promos work through price in this data.
- **2SLS:** the by-category version, not the pooled -1.45. First-stage F as a gate, not a result.
- **GAM:** used as a linearity check. Mostly straight lines, the bumps with upward slopes are noise or SKU composition on the x-axis. No CI on the average elasticity.
- **Double ML:** the `X` vs `W` bug (controls passed as heterogeneity features), the missing entity controls, and why it still fails on Amber/THC.

## The Hierarchical Bayes Model

- SKU elasticities partially pooled to a category mean (non-centered), prior -1.5 with sd 0.5
- SKU x region intercepts (same as M3), category-specific trends, season effects (sum-to-zero)
- Centered log-price and trend for sampling

Then the sampling story, it is a good one: first run had 12 divergences and max-treedepth hits (uncentered predictors, missing structure), second run had 1 divergence but R-hat 1.02 on `alpha` and `gamma_season` (non-identified offset between intercepts and season effects), fixed with `ZeroSumNormal`. Include the final diagnostics table (divergences, max R-hat, min ESS). Note the prior's pull: THC and Amber shrink toward -1.5. Say which numbers are partly prior.

## Validation

Five checks:

- **Convergence:** R-hat, ESS, divergences, trace plots.
- **Posterior predictive check:** does simulated log-units cover the observed data, overall and for Amber/THC specifically?
- **Time-based holdout:** train on the first ~90 weeks, predict the last ~14. RMSE and interval coverage (does the 90% interval cover about 90%?) for M3 vs M7.
- **Prior sensitivity:** rerun with a wider elasticity prior (sd 1.0) and a different mean. Which categories move? (Expect THC and Amber.)
- **Cross-model triangulation:** the comparison table above, summarized as agreement rate.

## The Revenue Simulator

Revenue change from a price change of `p` (as a decimal, 0.05 = +5%) with elasticity `e` is `(1 + p)^(1 + e) - 1`. Here `e` is the category elasticity, `1 + p` is the new price relative to the old one, and the exponent `1 + e` combines the price effect (+1) with the volume effect (`e`). When `e` is below -1 the exponent is negative, so raising price loses revenue.

It samples `e` from the posterior so every scenario has a range, not a point. State the limit: only trust moves inside the price range we have seen (roughly +/-10%), because within-SKU variation is small. Add 2 to 3 example scenarios and a chart.

## Category-level Modeling Choice

I modeled category-level everywhere except the hierarchical bayes model to keep one comparable table. This choice hid SKU-level variation outside the bayesian model, but kept the consistency so I could compare models.

## Known Limitations

- Limited EDA shown (since data was pre-processed before notebook)
- Very little within-SKU price variation (2.5%)
- We got lucky with the instrument - could be trickier next time
- Amber and THC not reliably identified
- Competitor Hawkstone only covers 3 categories
- GAM and DML have no confidence interval
- The flat-priced SKU has no SKU-level estimate of it's own

## If I Had More Time

- Add SKU-specific trends in the hierarchical bayes model
- Draft a controlled pricing test design for Amber and THC
- Add time-aware cross-fitting scheme for DML
- Add cross-price elasticities
- Add a Hill style flexible price response inside the Bayesian model
- Build a dashboard for the simulator

## Path to Production

To get this into production moving forward, here are my advised next steps:

1. Build a data pipeline for these features (weekly sales, competitor prices, etc.) and monitor them using a dashboard for changes to ensure consistency
2. Productionalize the model and score daily
3. Use dashboard to track price recommendations and fluctuations to ensure we are not listening to noise
4. Create a price recommendation revenue and profit simulator like I have in this notebook
5. Monitor actuals vs predictions for model drift per SKU
6. Refit the model quarterly using posterior distribution as next quarters prior; refit more frequently if model drifts