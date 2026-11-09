# Submission Template: Module 4 Lab 1: pandas on a Real Dataset

Name: Alma Dollenete    Date: 11/8/2026

Fill this in as you work. Sections marked PREDICT must be written before you run the step.

---

## 0. Your unique values

These make your submission yours. Fill them in from your own account and your own run.

- **The number of distinct data quality problems you found:**
> 2
- **Your decision and stated cost for the missing unit_price values:**
> Drop 21 missing unit_price rows. The average unit cost is `$189.523591` * average quantity `$5.088000` =  `$964.277` for an average order cost then add the average shipping cost `$12.179560` and * 21 potentially dropped rows = stated cost: `$20,505.99`
- **The one problem you found that is not in the troubleshooting table:**
> It's missing 21 rows, there is a negative minumum shipping_cost, which is impossible in real life.

## 1. Predictions

Write the prediction BEFORE running. Then run, record the actual, and explain the gap. A wrong prediction reasoned honestly earns full credit.

### Step 1: Before you print anything else, predict: how many distinct data quality problems do you think are in this file? Write a number and, if you can, name one problem you expect to find based on the dtypes alone.

**My prediction (written before running):**
> based on the dtypes alone i expect there to be 3 problems. The order_date dtype is a string.

**What actually happened:**
> the order_date has dashes so it's a string object. There are 21 missing unit_price values and an impossible negative shipping_cost minimum of `$-22.56`.

**Why the difference, or why I was right:**
> I was wrong about  the order_date being a problem because it has dashes it the csv file so it's a string. Based on the dtype alone I would not be able to see an issue with the shipping_cost or unit_price.

### Step 5: Before you decide how to handle the missing unit_price values, predict: will dropping those rows change the mean of any other column by more than one percent?

**My prediction (written before running):**
> Dropping those rows wouldn't change the mean of any other column by more than one percent, because 21/500 rows would be 4.2%, so the overall averages shouldn't be effective assuming those 21 rows are normal orders.

**What actually happened:**
> There are exactly 21 missing unit_price values, alongside 13 impossible negative shipping_cost values. As I predicted, dropping those 21 missing rows only changed the mean of the quantity column by 0.17% and the shipping_cost column by 0.24%.

**Why the difference, or why I was right:**
> I was right because the 21 rows only make up 4.2% of the dataset which wouldnt skew the average sustaintially, so by dropping them, it didn't change the mean by much therefore the 21 orders were normal not expensive orders.

## 2. Break it on purpose

Paste the exact error text. Not a description of it.

### Break 1: Compute the mean of shipping_cost before removing the negative values, then after.

**Exact error or behavior I observed:**

```
mean before removing negative shipping cost: 12.179559999999999
mean after removing negative values: 12.817782340862424
```

**What this tells me about how it works:**
> This shows that the impossible negative shipping costs slightly made the average less. 

### Break 2: Fill the missing unit_price values with zero instead of your chosen approach, then recompute average order value by category.

**Exact error or behavior I observed:**

```
category
Apparel        159.276800
Electronics    167.435960
Grocery        196.501042
Home           187.868738
Toys           196.699804
Name: unit_price, dtype: float64
New average: 181.5636
```

**What this tells me about how it works:**
> this tells me that filling in missing values with 0 makes the average unit prices a lower. Before it was `$189.523591`, and after filling in the missing values it's `$181.5636`. It decreased by `$7.96`.

### Break 3: Convert the order_date column to datetime with pd.to_datetime and errors='raise'.

**Exact error or behavior I observed:**

```
order_id                     str
order_date        datetime64[us]
category                     str
region                       str
quantity                   int64
unit_price               float64
shipping_cost            float64
payment_method               str
dtype: object
```

**What this tells me about how it works:**

> this tells me .to_datetime() converts to microseconds 

## 3. Results

**Your column by column profile notes**

> order_date: originally loaded as a string, then I converted to datetime64 microseconds, used errors='raise' if it cannot parse, and verified 500 dates were converted.

> shipping_cost: had negative values (with a minimum of -22.56) that brought down the average.

> unit_price: had 21 missing values and some negative values. Filling these with zeros makes the unit_price average decrease by `$7.96`.

> category, region, payment_method: categorical data used for grouping aggregations.


**Your three decision blocks with stated costs**

> Fix 1: Shipping Costs
> WHAT: rows had impossible negative shipping costs.
> DID: deleted the rows by filtering shipping_cost >= 0.
> COSTS: loosing data, but we prevent impossible negative numbers from lowering the shipping average.

> Fix 2: Unit Prices
> WHAT: 21 rows had missing unit prices, and some had unlrealistic negative prices.
> DID: deleted the rows filtering unit_price >= 0.
> COSTS: loosing data, about 4% of the dataset, but filling the missing prices with `$0` decreased the average order values for each categories.

**Your three grouped aggregation answers**

> shipping cost: the average shipping cost was `$12.18` due to the negative values. After filtering those negative values out, the average increased to $12.82.

> quantity: before dropping the rows with missing the average quantity was 5.08. After dropping 21 missing unit_price rows, the average quantity had a slight change to 5.079. Deleting the missing price rows was a safe choice because it did not significantly change the dataset.

> unit price: (The cost of zero-filling): When testing what would happen if we filled the 21 missing unit prices with 0, causing the average unit price to decrease by `$7.96` from `$189.52` to `$181.56`. This decreased the average order values for our grouped categories telling me that a filling those with zeros was the wrong choice.

## 4. Reflection

Your own words. No AI assistance. Graders check these against the outputs in your notebook.

### 1. Report your Step 1 prediction for the number of problems and the number you actually found. If you found one the troubleshooting table does not mention, describe it, because that one is worth the most.

> I predicted that 3 problems would occur, specifically expecting the string format of order_date to be an issue. However, order_date converted without an issue. I found missing unit_price values and negative shipping_cost values. The problem I found that likely wasn't in the troubleshooting table was negative unit_price values.

### 2. Report your Step 5 prediction about whether dropping rows shifts other columns, and what actually happened with your own numbers. Say what that tells you about whether the missingness is random.

> I predicted that dropping the 21 missing rows (4.2% of the data) wouldn't effect other averages much. My prediction was correct, as dropping them only changed the average quantity by 0.17% (from 5.088 to 5.079). This tells me the missingness is random. The missing prices weren't expensive orders nor cheap orders, they appeared to be distributed evenly, so dropping them didn't skew the dataset.

### 3. Pick your most consequential cleaning decision and argue the opposite case. Make the strongest argument you can for the choice you rejected, then say whether writing it changed your mind.

> my most consequential decision was dropping the 21 rows with missing unit prices.
opposite argument: I should have kept those 21 rows and filled the missing prices with the category average. Deleting those 21 rows lost data about customer regions, shipping costs, and item quantities. Useful geographical and shipping data might be needed elsewhere or in the future, was deleted because just the price was missing.
This did not change my mind, because keeping them and filling prices with zeros alters revenue. A slightly smaller dataset of true facts over a larger dataset with wrong values is much better and safer.

### 4. Your second break it exercise filled prices with zero. Describe concretely how a model trained on that version could look fine in testing and produce a specific wrong business outcome in production.

> If a model was trained on the dataset where missing prices were filled with zeros, it would learn unsual patterns like items aren't sold but quantity and revenue decreases. If this model was used for pricing, it could misprice expensive electronics or apparel, costing the company thousands in lost inventory. If yhis model was used for financial forecasting, it would under-predict this business' expected quarterly revenue because its baseline includes 21 free transactions.

### 5. Someone will train a model on your cleaned file without reading your notebook. Write the three sentence note you would put at the top of the file so they do not misuse it.

> This dataset has been filtered and is missing 34 original transaction rows. Rows with missing or negative unit prices and negative shipping costs have been deleted. This file is useful for calculating accurate average order values and typical customer behavior, but not for calculating total gross revenue nor total volume.

## 5. AI use disclosure

Required by the course AI Use Policy. Write none if you used no AI.

- **Tool used:** None
- **What I asked for:** 

> 

- **What I used from it:** 

> 

- **How I verified it:** 

> 


## 6. Checklist

- [x] Predictions written before running
- [x] Actual results recorded, including the ones I got wrong
- [x] Exact error text captured for every break it item
- [x] Notebook runs top to bottom with outputs visible
- [x] PDF exported after the full run
- [x] Reflection written by me
- [x] Files uploaded individually, no archive
