# Olist E-Commerce Analytics (Power BI)

A two-page Power BI report on 99,441 Brazilian marketplace orders (Sep 2016 to Aug 2018),
built to answer one question: the business is growing, so why does almost nobody come back?

![Executive overview](images/01-overview.png)
![Delivery performance](images/02-delivery.png)

> **The model was traced and tuned: 172 ms to 28 ms, 94% less memory, identical results.**
> Full write-up with trace evidence and before/after code:
> **[docs/performance-optimisation.md](docs/performance-optimisation.md)**

---

## The question

Olist is a Brazilian marketplace connecting small sellers to customers. Revenue grows
steadily across the period. Repeat purchase does not. This report traces why.

## Data

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)
- **Licence:** CC BY-NC-SA 4.0, credit Olist
- **Period:** September 2016 to August 2018
- **Volume:** 99,441 orders, 112,650 order lines, 96,096 unique customers, 3,095 sellers

Raw CSVs are not committed. See [`data/README.md`](data/README.md).

## Data model

![Model diagram](images/03-model.png)

Star schema, two fact tables and five dimensions.

| Table | Grain | Rows |
|---|---|---|
| FactOrders | One row per order | 99,441 |
| FactOrderItems | One row per order line | 112,650 |
| DimCustomer | One row per unique customer | 96,096 |
| DimProduct | One row per product | 32,951 |
| DimSeller | One row per seller | 3,095 |
| DimDate | Generated, marked as date table | 1,096 |

**Why two fact tables.** Order items sit at line-item grain. Delivery dates and review
scores sit at order grain. Flattened into one table, the average review score and average
delivery days are both wrong, weighted by the number of items in each order. Keeping them
separate and joining both to shared dimensions preserves the correct grain.

All relationships are single direction, dimension to fact. No bidirectional filtering.

## Measures

16 measures in a `_Measures` table, grouped into Revenue, Delivery and Customer folders.

| Measure | Answers |
|---|---|
| Total Revenue | Item revenue, excluding freight |
| Total Orders | Distinct orders |
| Average Order Value | Revenue per order |
| Items Sold | Order line count |
| Total Freight / Freight % of Revenue | Shipping cost burden |
| Revenue YoY % / Revenue MoM % | Growth |
| Avg Delivery Days | Purchase to delivery, delivered orders only |
| Late Orders / On-Time Delivery % | Against the estimated delivery date |
| Avg Review Score | Order-level satisfaction |
| Avg Review (On Time) / Avg Review (Late) | The satisfaction gap |
| Revenue at Risk | Revenue attached to late orders |
| Repeat Customer % | Period-aware repeat rate |
| Repeat Customer % (Lifetime) | Fast lifetime version, ignores date filters by design |

---

## Findings

**1. Late delivery costs two full stars.**

| | Orders | Avg review |
|---|---|---|
| Delivered on time | 89,941 | **4.29** |
| Delivered late | 6,535 | **2.27** |

Not a dip. A collapse.

**2. It carries real money.**

R$985,954 of revenue sits in late orders. That is 7.3% of the R$13.59M top line.

**3. Only 3.1% of customers ever order twice.**

This is the finding that reframes the other two. Late delivery is not just a service cost,
it is destroying the cheapest growth channel the marketplace has.

**The cause is distance, not carriers.**

| State | Avg delivery days | On-time % | Avg review | Freight as % of revenue |
|---|---|---|---|---|
| Sao Paulo | 8.7 | 95.5% | 4.17 | 13.8% |
| Minas Gerais | 11.9 | 95.4% | 4.14 | 17.1% |
| Rio de Janeiro | 15.2 | 87.9% | 3.88 | 16.8% |
| Bahia | 19.3 | 87.8% | 3.86 | 19.6% |

Delivery time, review score and freight burden all degrade with distance from Sao Paulo,
which alone accounts for 38.3% of revenue. Rio de Janeiro is the outlier worth separate
investigation: geographically close to Sao Paulo, but performing like a distant state.

**What I would check next.** The dataset has no carrier cost per state, so the case for
regional fulfilment in the northeast is directional, not costed.

---

## Performance optimisation

Full detail, including the raw VertiPaq traces and every before/after snippet, is in
**[docs/performance-optimisation.md](docs/performance-optimisation.md)**.

| Stage | Duration | CPU | Peak memory | Callbacks |
|---|---|---|---|---|
| Original model | 172 ms | 141 ms | 18.6 MB | 2 |
| After moving calculations to refresh time | 95 ms | 94 ms | 8.8 MB | 1 |
| After precomputing customer order counts | **28 ms** | **16 ms** | **1.06 MB** | **0** |

**6.1x faster, 94% less memory, identical outputs.**

Three problems were found by reading the storage engine traces rather than guessing:

1. **A `CallbackDataID` on a row-level `DATEDIFF`.** The storage engine was calling the
   formula engine row by row for 96,476 orders. Moved to a column computed at refresh.
2. **A degenerate customer dimension.** Built on `customer_id`, which Olist regenerates per
   order, so it sat at the same grain as the fact table. Rebuilt on `customer_unique_id`.
3. **A per-customer iteration** in the repeat-rate measure. Precomputed at refresh.

One callback was left in deliberately. `Repeat Customer %` has to respond to date filters,
and that genuinely requires per-customer evaluation. The fast lifetime variant sits beside
it for headline use. The trade-off is documented in both the model and the linked write-up.

---

## Data quality traps handled

Three defects in the source that silently produce wrong numbers:

1. **Reviews duplicate per order.** Merged naively, orders duplicate and both order count
   and revenue inflate. Fixed by grouping reviews to order grain before the join.

2. **`customer_id` is not a customer.** Olist regenerates it with every order.
   `customer_unique_id` is the real person. Using the wrong one returns a repeat rate of
   effectively zero.

3. **DAX treats BLANK as equal to 0.** The filter `Is Late = 0` was also matching the 2,965
   undelivered orders, giving an on-time review average of 4.21 instead of 4.29. Caught by
   validating against an independently calculated control figure rather than trusting the
   measure.

### One reporting note

September and October 2018 contain 16 and 4 orders respectively, stragglers rather than
real months. They are filtered out of the revenue trend line only, so the chart does not
show a false collapse. Headline totals still include every order.

---

## Running it

**Just want to look at it?** `Project E Commerce Public DataSet Kaggle.pdf` is a full
export of both pages. No Power BI needed.

**Want to open the model?**

1. Clone the repo
2. Download the Kaggle dataset into `data/` (see [`data/README.md`](data/README.md))
3. Open `Project E Commerce Public DataSet Kaggle.pbix` in Power BI Desktop
4. If prompted, Home then Transform data then Data source settings, and repoint each query
   to your `data/` folder
5. Refresh

## Not implemented

- Calculation group for time intelligence
- Field parameters on the scatter axis
- Row-level security by seller state
- Aggregation tables, not needed at this volume
- Incremental refresh, not applicable to a CSV import
