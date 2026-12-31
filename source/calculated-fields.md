# Original Tableau calculated fields

These expressions are extracted verbatim from the supplied workbook.

## Returned Flag

```tableau
IF NOT ISNULL([Order ID (Returns)]) THEN "Returned" ELSE "Not Returned" END
```

## # of Orders

```tableau
COUNTD([Order ID])
```

## Percentage of Returned Orders

```tableau
COUNTD([Order ID]) / SUM({ FIXED : COUNTD([Order ID]) }) * 100
```
