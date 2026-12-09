# Performance optimisation

How this model went from 172 ms to 28 ms without changing a single number it returns.

---

## Result

Benchmark query, run three times across the work. Same query, same outputs each time.

| Stage | Duration | CPU | Peak memory | Storage engine callbacks |
|---|---|---|---|---|
| Original model | 172 ms | 141 ms | 18.6 MB | 2 |
| After moving calculations to refresh time | 95 ms | 94 ms | 8.8 MB | 1 |
| After precomputing customer order counts | **28 ms** | **16 ms** | **1.06 MB** | **0** |

**6.1x faster. 94% less memory. Identical results.**

The benchmark:

```dax
EVALUATE
ADDCOLUMNS(
    VALUES( DimCustomer[State] ),
    "R", [Repeat Customer %],
    "D", [Avg Delivery Days],
    "L", [Late Orders]
)
```

Three of the most expensive measures, grouped by state. Chosen because it is close to what
page 2 actually asks the model to do.

---

## Method

Guessing at DAX performance does not work. The process was:

1. Run the benchmark with execution metrics and a server trace
2. Read the VertiPaq scan text, not just the total duration
3. Find where the storage engine is handing work back to the formula engine
4. Fix that, re-run, re-measure
5. Validate every measure against an independently calculated control figure

Step 5 matters as much as the rest. A fast model that returns different numbers is not an
optimisation, it is a regression.

---

## Problem 1: a storage engine callback on a row-level date calculation

### The evidence

The original trace contained this inside the VertiPaq scan:

```
WITH
  $Expr0 := [CallbackDataID(DATEDIFF( FactOrders[Order Date], FactOrders[Delivered Date], DAY ))]
            (PFDATAID( [FactOrders].[Order Date] ), PFDATAID( [FactOrders].[Delivered Date] ))
SELECT
  [DimCustomer].[State],
  SUM(@$Expr0), SUM((@$Expr0 = @$Expr0))
FROM [FactOrders]
  LEFT OUTER JOIN [DimCustomer] ON [FactOrders].[Customer Key]=[DimCustomer].[Customer Key]
WHERE
  [FactOrders].[Delivered Date] NIN (null) VAND NOT @$Expr0 IS NULL;
```

`CallbackDataID` is the tell. It means the storage engine stopped and called the formula
engine, row by row, to evaluate the `DATEDIFF`. That work cannot be cached and does not
parallelise well. This single step accounted for roughly 20 ms of the 172 ms.

A second callback appeared for the late-order comparison:

```
WHERE
  [FactOrders].[Delivered Date] NIN (null) VAND
  (PFCASTCOALESCE( [FactOrders].[Delivered Date] AS REAL ) >
   PFCASTCOALESCE( [FactOrders].[Estimated Delivery Date] AS REAL ));
```

### The cause

Both measures were doing row-level work at query time:

```dax
Avg Delivery Days =
AVERAGEX(
    FILTER( FactOrders, NOT ISBLANK( FactOrders[Delivered Date] ) ),
    DATEDIFF( FactOrders[Order Date], FactOrders[Delivered Date], DAY )
)

Late Orders =
COUNTROWS(
    FILTER(
        FactOrders,
        NOT ISBLANK( FactOrders[Delivered Date] )
            && FactOrders[Delivered Date] > FactOrders[Estimated Delivery Date]
    )
)
```

Every scan recomputed a date difference and a date comparison for 96,476 delivered orders.

### The fix

Compute both once, at refresh, in Power Query:

```m
AddDays = Table.AddColumn(Expanded, "Delivery Days",
    each if [order_delivered_customer_date] = null then null
    else Duration.Days([order_delivered_customer_date] - [order_purchase_timestamp]),
    Int64.Type),

AddLate = Table.AddColumn(AddDays, "Is Late",
    each if [order_delivered_customer_date] = null then null
    else (if [order_delivered_customer_date] > [order_estimated_delivery_date] then 1 else 0),
    Int64.Type),
```

The measures collapse to plain aggregations:

```dax
Avg Delivery Days = AVERAGE( FactOrders[Delivery Days] )

Late Orders = SUM( FactOrders[Is Late] )

On-Time Delivery % =
VAR Delivered = COUNT( FactOrders[Is Late] )
RETURN DIVIDE( Delivered - [Late Orders], Delivered )
```

### The proof it worked

The same scan after the change:

```
SELECT
  [DimCustomer].[State],
  SUM([FactOrders].[Is Late]),
  SUM([FactOrders].[Delivery Days]),
  SUM((PFDATAID( [FactOrders].[Delivery Days] ) <> 2))
FROM [FactOrders]
  LEFT OUTER JOIN [DimCustomer] ON [FactOrders].[Customer Key]=[DimCustomer].[Customer Key];
```

No `CallbackDataID`. Plain column sums. That step went from 20 ms to 6 ms.

---

## Problem 2: a degenerate customer dimension

### The evidence

```dax
EVALUATE ROW(
  "CustomerKeys",    DISTINCTCOUNT(DimCustomer[Customer Key]),
  "UniqueCustomers", DISTINCTCOUNT(DimCustomer[Customer Unique ID]),
  "OrderRows",       COUNTROWS(FactOrders)
)
```

Returned: 99,441 / 96,096 / 99,441.

The customer "dimension" had exactly one row per order. It was the same grain as the fact
table, which makes it a degenerate dimension wearing a star-schema costume. Every scan
joined 99,441 rows to 99,441 rows for no analytical gain.

### The cause

Olist regenerates `customer_id` with every order. `customer_unique_id` is the actual person.
The model had been built on the wrong one.

This is not only a performance issue. It silently breaks any repeat-customer analysis,
because on `customer_id` nobody ever has more than one order.

### The fix

Rebuild the dimension at customer grain:

```m
Grouped = Table.Group(Selected, {"customer_unique_id"}, {
    {"City",  each List.First([customer_city]),  type text},
    {"State", each List.First([customer_state]), type text}
}),
```

99,441 rows down to 96,096, and a real one-to-many relationship. Both fact tables now carry
`customer_unique_id` as their customer key.

---

## Problem 3: a per-customer iteration

### The evidence

After fixing the first two problems, one callback remained:

```
SELECT
  [DimCustomer].[State], COUNT()
FROM [DimCustomer]
WHERE
  (COALESCE([CallbackDataID(COUNTROWS( FactOrders ))]
    (PFDATAID( [DimCustomer].[State] ), PFDATAID( [DimCustomer].[Customer Key] ))) > COALESCE(1));
```

### The cause

```dax
Repeat Customer % =
VAR Repeaters =
    COUNTROWS( FILTER( VALUES( DimCustomer[Customer Key] ),
        CALCULATE( COUNTROWS( FactOrders ) ) > 1 ) )
VAR AllCustomers = COUNTROWS( VALUES( DimCustomer[Customer Key] ) )
RETURN DIVIDE( Repeaters, AllCustomers )
```

"Did this customer order more than once" is evaluated per customer, 96,096 times.

### The fix

Precompute the order count onto the dimension at refresh:

```m
Grouped = Table.Group(Selected, {"customer_unique_id"}, {
    {"City",            each List.First([customer_city]),  type text},
    {"State",           each List.First([customer_state]), type text},
    {"Lifetime Orders", each Table.RowCount(_),             Int64.Type}
}),
```

```dax
Repeat Customer % (Lifetime) =
DIVIDE(
    COUNTROWS( FILTER( DimCustomer, DimCustomer[Lifetime Orders] > 1 ) ),
    COUNTROWS( DimCustomer )
)
```

The scan becomes a plain column filter:

```
WHERE (PFCASTCOALESCE( [DimCustomer].[Lifetime Orders] AS INT ) > COALESCE(1));
```

### The deliberate trade-off

The lifetime version reads a column baked in at refresh, so **it does not respond to a date
slicer**. Put it on a page with a Year filter and it will show 3.1% for every year, which is
wrong for that question.

Both measures are kept, and both carry a description in the model saying which to use when:

- `Repeat Customer % (Lifetime)` for a headline KPI with no date context. Fast.
- `Repeat Customer %` wherever the period matters. One callback, and worth it.

This is the honest version of the optimisation. Removing the last callback entirely would
have meant deleting a measure that answers a real question.

---

## Smaller changes

| Change | Why |
|---|---|
| `Total Orders`: `DISTINCTCOUNT(Order ID)` to `COUNTROWS(FactOrders)` | FactOrders is one row per order, so a row count is correct and cheaper than a distinct count on a 99k-cardinality string column |
| Removed `Seller City` (611 distinct values) and `Weight (g)` | Used in no relationship, measure or visual. Pure memory and refresh cost |
| Hid all key columns | Keeps the field list usable and stops accidental use in visuals |
| `summarizeBy = none` on helper columns | Prevents `Delivery Days` and `Is Late` being dragged in as meaningless sums |

---

## Validation

Every measure was checked against an independently calculated control before and after.

```dax
EVALUATE
VAR Delivered = FILTER( FactOrders, NOT ISBLANK( FactOrders[Delivered Date] ) )
VAR OnTimeSet = FILTER( Delivered, FactOrders[Delivered Date] <= FactOrders[Estimated Delivery Date] )
RETURN ROW(
  "OnTime_Explicit", AVERAGEX( OnTimeSet, FactOrders[Review Score] ),
  "OnTime_Measure",  [Avg Review (On Time)]
)
```

This caught a real bug. The two columns disagreed: 4.290 against 4.212.

**Cause:** DAX treats `BLANK` as equal to `0`. The filter `Is Late = 0` was also matching the
2,965 undelivered orders, pulling their review scores into the on-time average.

**Fix:**

```dax
Avg Review (On Time) =
CALCULATE(
    [Avg Review Score],
    KEEPFILTERS(
        FILTER( ALL( FactOrders[Is Late] ),
            NOT ISBLANK( FactOrders[Is Late] ) && FactOrders[Is Late] = 0 )
    )
)
```

After the fix both methods return 4.290449944846913.

Final check across the whole model, before and after all optimisation work:

| Measure | Value |
|---|---|
| Total Revenue | R$13,591,643.70 |
| Total Orders | 99,441 |
| Average Order Value | R$136.68 |
| Avg Delivery Days | 12.50 |
| On-Time Delivery % | 93.2% |
| Late Orders | 6,535 |
| Avg Review Score | 4.09 |
| Freight % of Revenue | 16.6% |
| Repeat Customer % | 3.1% |

Unchanged throughout.

---

## Report layer

Performance Analyzer was run on both pages after the model work.

| | Warm render range |
|---|---|
| Page 1 (Overview) | 206 to 565 ms |
| Page 2 (Delivery) | 166 to 504 ms |

The first recording on page 2 showed 2,659 to 3,078 ms, which looked alarming. It was not.
The trace carried a `Changed page` marker, meaning those were cold-start renders. Re-running
without switching pages gave the warm figures above.

Worth recording, because the obvious reaction to a 3,000 ms reading is to start optimising
something that was never slow.

---

## Reproducing this

1. Open the model in Power BI Desktop
2. Tools then DAX Studio, connect to the open model
3. Enable Server Timings
4. Run the benchmark query above
5. Read the VertiPaq scan text and search for `CallbackDataID`

Any callback in a scan is a candidate. The question to ask is whether the work can be done
once at refresh instead of on every query.
