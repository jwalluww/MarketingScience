# Pricing Analysis: Findings & Pricing Recommendation
**To:** Mara Morales, VP Commercial Strategy, Kettlerock Brewing Co.
**From:** Data Science
**Re:** Pricing Analysis

---

Hi Mara, please read through the findings below and send over your thoughts.

We have pricing recommendations, insights into our past year of pricing changes, and answers to your pricing questions. In addition, we have next steps with your input and approval. To start, here is a summary of questions from your previous email with some quick inline responses.

**TLDR;**

- **Are we priced right across our portfolio?** The answer to this depends on our margin for each product, so we are recommending testing some slight changes to several categories. Specific recommendations listed in next section.
- **What happens to sales volume when we change the price of SKUs?** Sales volume will likely decrease if you increase the price of a SKU, but profit may increase depending on the margin. The recommendations section below has details on which margins call for a price increase test.
- **What happened to Irongate IPA 6-pack last spring when we raised the price $1.50?** There was a $0.62 price drop promo for the 4th of July followed by a $1.26 price increase the next week. After this increase, Irongate IPA weekly units sold dropped by 17%, weekly revenue dropped by 11%, Lager did not appear to pick up the slack (in the Twin Cities market at least).
- **Are customers switching to another product or going to competitors when prices change?** We do not have insight into competitor sales, and did not see sales increase on one product given the price change from another.
- **How does demand vary by season and promotions?** Some SKUs are seasonal, like the Pumpkin Ale which from looking at the raw data excels in the fall; promotions are only useful for their price drop, the excitement of a promotion does not increase sales beyond the price drop.
- **Which products are sensitive to price changes and how sensitive are they?** Our most sensitive product category is Amber, followed by Wheat, IPA, Lager, and Mixed. Stout is somewhat sensitive. Sour & THC are not as price sensitive. Dropping the price by 5% on Lager for example, could increase unit sales by 9% and revenue by 3%, but profit may take a hit at low levels of margin.

**Recommendations**

I am recommending price changes across the entire portfolio of SKUs after the price changes are initially tested. The pricing model I built shows us how prices associates with demand, but to make a causal claim, we need a pricing experiment. The first wave of tests will start with Stout, Sour, and THC.

The initial price changes vary based on the margin, so here are the recommendations for each category of SKUs and we can decide once the margin is figured out. These break-even margins are on the conservative end of the break-even margin range.

- Lager: If margin < 50%, test 5% increase, otherwise hold steady
- Mixed: If margin < 50%, test 5% increase, otherwise hold steady
- IPA: If margin < 53%, test 5% increase, otherwise hold steady
- Stout: If margin < 67%, test 5% increase, otherwise hold steady
- Wheat: If margin < 45%, test 5% increase, otherwise hold steady
- THC: If margin < 65%, test 5% increase, otherwise hold steady
- Sour: If margin < 74%, test 5% increase, otherwise hold steady
- Amber: If margin < 36%, test 5% increase, if > 73%, test 5% price drop, otherwise hold steady

**Analysis Details**

We analyzed two years of weekly sales across 22 of our products in all 3 distribution regions. We modeled elasticity, which is the percent change in units for each 1% change in price. Since price impacts profit differently based on margin numbers, here's a quick chart for each category to show you what these numbers look like:

**Category Analysis**

| Category | How price-sensitive | If we raise price 5%: units | If we raise price 5%: revenue | If we raise price 5%: profit @40% | Confidence |
|---|---|---|---|---|---|
| IPA | Moderately Price Sensitive | -7.9% | -3.3% | +3.7% | Solid |
| Lager | Moderately Price Sensitive | -7.7% | -3.0% | +3.9% | Solid |
| Stout | Somewhat Price Sensitive | -5.3% | -0.6% | +6.5% | Solid |
| Wheat | Moderately Price Sensitive | -8.7% | -4.1% | +2.7% | Solid |
| Mixed | Moderately Price Sensitive | -7.4% | -2.8% | +4.2% | Solid |
| Sour | Less Price Sensitive | -3.9% | +0.9% | +8.1% | Low |
| Amber | Very Price Sensitive | -10.0% | -5.5% | +1.3% | Low |
| THC | Less Price Sensitive | -3.5% | +1.3% | +8.6% | Low |

We stuck with small changes for two reasons, first to keep things manageable and incremental as we are shifting prices, and also because we only observed small price changes in our model. With a 5% price increase, units and revenue are decreasing for most categories on the board. Profit, on the other hand, may actually increase depending on what our margin is for each product. We should base our decision on the profit margin for each item, which we set at 40% as an example. 

If we raise prices, we sell fewer, but each one we do sell is worth more. We have to think about the social implications of this as well, fewer people trying our beer, some upset customers, that's why we test this in one market over a period of time. We should add new customer count & repeat rates as test metrics and run our experiment for a longer period of time to get the full impact. The implication here is that profit boosts may be overstated, which is why we should start by testing only those products that show a larger profit boost from a price increase: THC, Stout, & Sour.

**Promotions**

As far as pricing promotions are concerned, we split them into two parts: the price cut and the promotion itself. In our data, the promoted SKUs sold better solely due to the price cut, and not the excitement of the promotion. Let's continue to run promotions and geo-test a promotion with a price-cut vs a promotion with no price cut to verify whether this finding is true. Price cuts for promotions will also eat away at profit when margins are low, just like price cuts.

**Amber & THC Anomalies**

Over the past year we have been decreasing the price for Amber beer and the demand has continued to fall. The opposite has been true for THC, where we have seen increased demand throughout the year possibly due to its popularity, which has coincided with us increasing the price. The pricing model I built has a hard time distinguishing price from trend, so we will need to run pricing tests specifically for these two before making any more permanent pricing adjustments. Amber may be moving to the point of diminishing profit, so we can also test pulling it from the shelves if the price gets too low, but we'll need margin & substitution data before we determine whether to test that.

**Measurement Details**

The next recommended step is to run controlled pricing tests for price changes in individual markets for Stout, Sour, and THC products, given the larger opportunities in profit gain and the lack of information from THC and Sour. Once we have the results, we can make the change, but understand that pricing changes will vary in markets as well as seasons, multiple tests may be needed to fully understand impacts. Also, account for social impacts of increasing the price of products, fewer new customers, less word of mouth, with the idea that we are making more for each beer. One way of looking at this is that we want a large increase in profit if we are going to risk it. THC, Sour, and Stout have the largest profit impacts with price increases, so these are good categories to start testing. There also may be substitutions, where we see the price increase of one product impact the demand of another, but we do not have this currently measured beyond the Irongate event. If the customer subs internally with another type of beer, the revenue loss will be dampened, if they go to competitors, the revenue loss will be larger than expected. We can continue to rerun the model each quarter to account for these price changes and see if new recommendations pop up.

**Next Steps**
1. Input actual margin into pricing formulas to determine which products will benefit from price increase.
2. Run pricing test for THC, Sour, and Stout in a single market.

Questions for you before taking next steps:
1. What is the margin for each product/category?
2. In which regions are we comfortable testing price changes to Stout?

Thanks,
Justin
---