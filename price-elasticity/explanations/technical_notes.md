# Technical Notes: Kettlerock Price Elasticity Modeling Decisions

*Prepared for: Data Science Manager Review*

## The Question and Why Elasticity

The original question from Mara is essentially: are we priced right across our portfolio of SKUs? She also wanted to know how price changes impacted sales, substitutions, competition, and how events like promos and season impact sales as well. Price elasticity estimates how demand changes due to price movements, so this was the ideal choice for modeling this problem. The traditional price elasticity model uses the coefficient of independent variable price to determine it's effect on the dependent variable sales, and we can log both of these so it's interpreted as the percent change in price on the percent change on sales. We tested several types of elasticity models and landed on a Hierarchical Bayesian model due to the partial pooling for categories which helps SKUs with less data, and the uncertainty that helps with determining our confidence for each products price change.

## The Data

SKU x region x week
22 SKUs, 3 regions, 104 weeks, 8 categories

Data notes:

- Seasonal SKUs enter and leave the assortment throughout the year
- Amber has a declining price trend, THC has a rising one
- One flat-price SKU (almost no price variation)
- Our competitor Hawkstone comps only for IPA, Lager, Stout

We found only 2.5% of price variance is within a SKU x region, and the within-entity correlation of price with promo is -0.42. This makes the entire analysis more difficult since the variation we can estimate is smaller.

## Why the Naive Models Failed

The initial model was a pooled OLS model and it gave positive elasticity. It was saying that sales and price moved together, so as price would increase, sales would increase as well (or vice versa). This is due to our premium SKUs being priced higher and selling more. We added controls and category slopes for the next model but left out SKU effects, so IPA, Lager, Stout, and Wheat came out near zero or position, and Amber dropped to -7 since price and trend are nearly collinear with Amber. Just because the r-squared increased, the elasticity didn't improve.

## The Modeling Ladder

Each model fixes a specific problem from the model before it.

| Model | What it adds | Problem it addresses | What I expect to see |
|---|---|---|---|
| M1 Pooled OLS | Nothing, log-log baseline | None, it is the strawman | Wrong sign |
| M2 OLS + controls, by category | Season, promo, region, trend, category slopes | Omitted controls | Better, still biased |
| M3 Fixed effects, SKU x region | Entity intercepts | Between-SKU confounding | Sensible negatives |
| M4 2SLS, Hawkstone instrument | Instrumented price | Price responding to demand | Close to M3, wider CIs |
| M5 GAM, by category | Flexible price curve | Is elasticity constant? | Mostly straight lines |
| M6 Double ML, by category | ML nuisance models | Nonlinear confounding | Unstable where price tracks trend |
| M7 Hierarchical Bayes, by SKU | Partial pooling + uncertainty | Thin data per SKU | Agrees with M3, honest intervals |

We inititally tested pooled OLS to just get a baseline, which we knew was going to be wrong. We wanted to test several models and show the improvement as we improved the models. The ask for for SKU-level modeling, but there was too much noise at the SKU level and we were more confident in our category-level modeling. We switched back to SKU-level modeling for Hierarchical Bayesian model since we can used shared aspects of the SKUS within categories.

For M2 we added controls which fixed the sign, but the model still had issues. Then we moved to fixed effects, which we initially hypothesized to be the best model, since we knew there were discrepancies by region. This model performed well according to our expectations. The next model used our competitor Hawkstone as an instrument and used 2SLS as the model type. We knew that it was not going to be our official model, because we could only estimate a few categories here, but it performed similartly to fixed effects. Model 5 was GAM, which could estimate non-linear effects, and it picked up some non-linear effects and performed well. The next model was Double ML, since the price changes were not random, this could pick up that confounding aspect. It didn't perform as well. The final model was Hierarchical Bayesian, which helped with partial pooling and uncertainty. The model agreed with the fixed effects model but added some additional features, so we went with it.

## Identification: Where the Signal Comes From

> Fill in three short pieces:

> - Fixed effects: what within-entity variation means, in your own words (your demeaning explanation works well here).
> - The instrument: why Hawkstone, the first-stage F (IPA 94, Lager 78, Stout 113), and the row-level vs category-week correlation distinction (r about 0.1 vs 0.6 to 0.9) and why the category-week one is the right check.
> - **Be upfront:** Hawkstone prices were generated to track Kettlerock's own prices, so relevance is strong by construction and exclusion is assumed, not demonstrated. In real data the argument is shared input costs (barley, aluminum, freight).
>
> Also a line on standard errors: HC3 for OLS, entity-clustered for the panel (66 clusters), robust for per-category 2SLS because there are only 6 to 15 clusters per category.

## Amber and THC: The Hard Cases

> Fill in: price is nearly a function of time for both, so after controlling trend there is almost no independent price variation. Show the evidence: the estimates swing across models (Amber -2.2 to -5.5, THC 0 to -11) and DML falls apart. State your decision: keep them in the fit, report them as low-confidence, recommend a controlled price test. Explain why dropping them for "bad results" would not be defensible, and what the defensible reason would be (identification failure, shown by cross-model instability).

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

> Fill in: where the models agree (M3 and M7 nearly identical on 6 of 8), where they disagree (Sour, Wheat, Lager across GAM/DML), and what you make of it. Remember: agreement between models is weak evidence, they share assumptions. Add the forest-plot figure here.

## Model-Specific Notes

> Fill in a short paragraph each, only the surprising parts:

> - **Fixed effects:** the original pooled slope (+0.43) was a specification problem, fixed by category slopes plus Amber/THC trends (Spec A vs week effects in Spec B agree). `is_promo` went to about 0 once price slopes were right, promos work through price in this data.
> - **2SLS:** the by-category version, not the pooled -1.45. First-stage F as a gate, not a result.
> - **GAM:** used as a linearity check. Mostly straight lines, the bumps with upward slopes are noise or SKU composition on the x-axis. No CI on the average elasticity.
> - **Double ML:** the `X` vs `W` bug (controls passed as heterogeneity features), the missing entity controls, and why it still fails on Amber/THC.

## The Hierarchical Bayes Model

> Fill in: the structure in plain terms.

> - SKU elasticities partially pooled to a category mean (non-centered), prior -1.5 with sd 0.5
> - SKU x region intercepts (same as M3), category-specific trends, season effects (sum-to-zero)
> - Centered log-price and trend for sampling
>
> Then the sampling story, it is a good one: first run had 12 divergences and max-treedepth hits (uncentered predictors, missing structure), second run had 1 divergence but R-hat 1.02 on `alpha` and `gamma_season` (non-identified offset between intercepts and season effects), fixed with `ZeroSumNormal`. Include the final diagnostics table (divergences, max R-hat, min ESS).
>
> Note the prior's pull: THC and Amber shrink toward -1.5. Say which numbers are partly prior.

## Validation

Five checks. Fill in each with what you did and what you found.

> - **Convergence:** R-hat, ESS, divergences, trace plots.
> - **Posterior predictive check:** does simulated log-units cover the observed data, overall and for Amber/THC specifically?
> - **Time-based holdout:** train on the first ~90 weeks, predict the last ~14. RMSE and interval coverage (does the 90% interval cover about 90%?) for M3 vs M7.
> - **Prior sensitivity:** rerun with a wider elasticity prior (sd 1.0) and a different mean. Which categories move? (Expect THC and Amber.)
> - **Cross-model triangulation:** the comparison table above, summarized as agreement rate.
>
> Optional capstone: open the ground-truth file only at the end and check parameter recovery. Decide whether to include it, since a real project would not have it.

## The Revenue Simulator

> Fill in: how it works and its assumptions.
>
> Core relationship: revenue change from a price change of `p` (as a decimal, 0.05 = +5%) with elasticity `e` is `(1 + p)^(1 + e) - 1`. Here `e` is the category elasticity, `1 + p` is the new price relative to the old one, and the exponent `1 + e` combines the price effect (+1) with the volume effect (`e`). When `e` is below -1 the exponent is negative, so raising price loses revenue.
>
> Say that it samples `e` from the posterior so every scenario has a range, not a point. State the limit: only trust moves inside the price range we have seen (roughly +/-10%), because within-SKU variation is small. Add 2 to 3 example scenarios and a chart.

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
4. Create a price recommendation revenue & profit simulator like I have in this notebook
5. Monitor actuals vs predictions for model drift per SKU
6. Refit the model quarterly using posterior distribution as next quarters prior; refit more frequently if model drifts