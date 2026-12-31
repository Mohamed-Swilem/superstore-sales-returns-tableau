# Superstore Sales & Returns Analysis

![Superstore Sales & Returns Analysis - project cover](images/project-cover.svg)

**Tableau · Supporting**

A packaged Tableau workbook with six worksheets for KPIs, sales by category, subcategory, month and region, and returned-order share.

[Back to portfolio](https://github.com/Mohamed-Swilem/data-analytics-portfolio) · [Open source artifact](artifacts/Sales%20Task.twbx)

## Analytical question

How do sales and returned-order share differ across product and regional segments?

## What the supplied files show

- The packaged workbook contains the Sample - Superstore.xls data file.
- Six worksheets were identified in the workbook XML, including sales breakdowns and a returned-order percentage view.
- The extracted Tableau source contains the original calculated-field expressions for review.
## How to inspect

1. Download and open the `.twbx` in a compatible Tableau Desktop environment.
2. Review the six worksheets; the packaged sample workbook is included inside the `.twbx`.
3. Inspect [the extracted Tableau source](source/workbook.twb) and [calculated fields](source/calculated-fields.md).

## Interpretation & limitations

- No assembled dashboard element or full-resolution static report export was found in the supplied workbook. This project is presented as a worksheet analysis.
- No numeric performance result is claimed without a rendered Tableau view or data recomputation.
- Sample Superstore is a sample dataset; results are not business outcomes for a real employer.

## Next improvements

- [ ] Assemble the worksheets into a dashboard with consistent cross-filtering.
- [ ] Export a full dashboard image and publish a view when available.
- [ ] Define returned-order percentage at distinct order grain.

## Provenance

The artifact was supplied by Mohamed Swilam. Documentation and report inventories were prepared from that artifact; original source attribution is incomplete unless explicitly identified above. Source files are preserved without modification. Static exports capture one filter state and are not independent recomputations.

## Project structure

![Project structure](images/project-structure.svg)

Source structure extracted from the packaged Tableau workbook.

## Original worksheet previews

The following small cached previews were embedded in the original Tableau workbook. They are not newly rendered results.

### %Returned & not Returned Order

![%Returned &amp; not Returned Order](images/worksheet-01.png)

### KPIS

![KPIS](images/worksheet-02.png)

### Sales by Category

![Sales by Category](images/worksheet-03.png)

### Sales by Month

![Sales by Month](images/worksheet-04.png)

### Sales by Region

![Sales by Region](images/worksheet-05.png)

### Sales by Sub Category

![Sales by Sub Category](images/worksheet-06.png)
